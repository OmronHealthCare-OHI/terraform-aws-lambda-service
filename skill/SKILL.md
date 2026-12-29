---
name: omron-lambda-service
description: Deploys one AWS Lambda function in Terraform the way the OMRON Connect pipeline expects it, from a zip in S3. It creates the function with a new version for each deploy, a live alias to invoke and to roll back with, an execution role that can only write logs until you add permissions, and a log group with a retention. Use it when a service for OMRON Connect needs a Lambda function, when adding a trigger or permissions to one, or when reviewing such code. It needs a context from omron/label/null. It does not create triggers, API gateways or alarms, and has no settings for a VPC, layers, container images, a dead-letter queue or tracing.
---

# Using the OMRON Lambda service module

One module block is one Lambda function, with everything it needs to run: an
alias called `live`, an execution role and a log group. The zip comes from your
build. What calls the function, such as an API or a schedule, is yours to add.

## Minimal example

```hcl
module "label" {
  source  = "registry.connectstudios.com/omron/label/null"
  version = "~> 1.1"

  namespace   = "vlt"
  region      = "us" # the logical region, not the AWS region
  stage       = "dev"
  aws_region  = "us-west-2" # only a tag
  application = "mobile"
  owner       = "mobile-circle"
}

module "export" {
  source  = "registry.connectstudios.com/omron/lambda-service/aws"
  version = "~> 1.1"

  service_name = "export" # the function is vlt-us-dev-mobile-export
  context      = module.label.context

  # The exact zip that the build made. The bucket needs versioning.
  artifact_bucket  = var.artifact_bucket
  artifact_key     = var.artifact_key
  artifact_version = var.artifact_version

  handler       = "index.handler" # <file>.<function> in the zip
  runtime       = "nodejs22.x"
  architectures = ["arm64"]

  # What the pipeline's deploy role demands of a role that it creates. The path
  # has the repository's name.
  permissions_boundary_arn = var.permissions_boundary_arn
  exec_role_path           = "/services/my-repository/"
}
```

- `terraform init` needs a login to the registry:
  [on your own machine or in GitHub Actions](https://github.com/OmronHealthCare-OHI/terraform-credentials-registry#readme).
- If the repository runs Checkov, pin an exact version instead of the range above.
  With a range, Checkov skips the module without saying so.
- Needs Terraform 1.9 or later and version 5.0 or later of the AWS provider.

## Inputs

Required: `service_name`, `context`, `artifact_bucket`, `artifact_key` and
`artifact_version`. When a pipeline deploys, `permissions_boundary_arn` as well.

| Input | Default | Good to know |
|---|---|---|
| `service_name` | | Lowercase letters, digits and hyphens. Only the service's own name: the rest comes from `context` |
| `context` | | From `omron/label/null`, with a `region`, and a `stage` or `attributes`. Its delimiter must be `-` |
| `artifact_bucket` | | The bucket's name, not its ARN |
| `artifact_version` | | The S3 object's version ID, not a release number |
| `handler` | `handler.lambdaHandler` | Must match the zip: `<file>.<exported function>`. If `index.mjs` exports `handler`, that is `index.handler` |
| `runtime` | `nodejs22.x` | |
| `architectures` | `["x86_64"]` | Exactly one. `["arm64"]` is cheaper |
| `memory_size` | `256` | 128 to 2048 MB |
| `timeout` | `10` | 1 to 300 seconds |
| `reserved_concurrent_executions` | `-1` | -1 (no reservation), or 1 to 100. 0 is refused |
| `environment_variables` | `{}` | Not for secrets: they are readable in the Lambda console and in Terraform's state |
| `extra_policy_json` | `""` | The function's own permissions, see below |
| `permissions_boundary_arn` | `""` | Required when a pipeline deploys |
| `exec_role_path` | `/` | See the mistakes below. Changing it replaces the role |
| `log_retention_days` | `30` | Only values that CloudWatch Logs accepts |
| `kms_key_arn` | `""` | A key's ARN, not an alias. For the logs and the environment variables |
| `extra_tags` | `{}` | On top of the label's tags |

## Call the alias, not the function

Always use the `live` alias. A rollback only moves the alias, so a caller that
uses `function_arn` doesn't roll back with it.

| Caller | Use |
|---|---|
| API Gateway integration (`uri`, or `integration_uri` for an HTTP API) | `live_alias_invoke_arn` |
| EventBridge rule or schedule, SNS, S3, event source mapping, IAM policy | `live_alias_arn` |

`live_alias_invoke_arn` is **only** for API Gateway. Elsewhere it isn't a valid
target. The alias is made after the function's own permissions, so a trigger that uses
one of these doesn't have to wait for those. An S3 trigger does have to wait for its
`aws_lambda_permission`, with `depends_on`: S3 checks that permission when you create
the `aws_s3_bucket_notification`.

### A schedule or an API

The caller also needs permission on the **alias**. Without `qualifier` the
permission is for the function, and calls to the alias are refused:

```hcl
resource "aws_cloudwatch_event_rule" "nightly" {
  name                = "${module.export.function_name}-nightly"
  schedule_expression = "cron(0 2 * * ? *)"
  tags                = module.export.tags
}

resource "aws_cloudwatch_event_target" "nightly" {
  rule = aws_cloudwatch_event_rule.nightly.name
  arn  = module.export.live_alias_arn
}

resource "aws_lambda_permission" "nightly" {
  statement_id  = "nightly"
  action        = "lambda:InvokeFunction"
  function_name = module.export.function_name
  qualifier     = module.export.alias_name
  principal     = "events.amazonaws.com"
  source_arn    = aws_cloudwatch_event_rule.nightly.arn
}
```

For API Gateway, the `principal` is `apigateway.amazonaws.com`, and the
`source_arn` is the API's `execution_arn` with the stage, method and path, such as
`"${aws_apigatewayv2_api.this.execution_arn}/*/GET/status"`.

EventBridge Scheduler doesn't use such a permission. There, the schedule's own role
needs `lambda:InvokeFunction` on `live_alias_arn`.

### A queue

Here Lambda reads the queue with the **function's** role, so no
`aws_lambda_permission`, but permissions in `extra_policy_json`:

```hcl
data "aws_iam_policy_document" "read_uploads" {
  statement {
    sid       = "ReadUploads"
    actions   = ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"]
    resources = [aws_sqs_queue.uploads.arn]
  }
}

resource "aws_lambda_event_source_mapping" "uploads" {
  event_source_arn = aws_sqs_queue.uploads.arn
  function_name    = module.export.live_alias_arn
}

module "export" {
  # …
  extra_policy_json = data.aws_iam_policy_document.read_uploads.json
}
```

Without that last line, creating the mapping fails. `extra_policy_json` takes one
document, so if the function needs more permissions, add them as statements to the
same one.

Give the queue a `visibility_timeout_seconds` of at least six times the function's
`timeout`. With a shorter one than the `timeout`, creating the mapping fails. A
queue with a customer-managed key also needs `kms:Decrypt` on that key.

## Give the function permissions

The role can only write its own logs. Add the rest with `extra_policy_json`:

```hcl
data "aws_iam_policy_document" "export" {
  statement {
    sid       = "ReadMeasurements"
    actions   = ["dynamodb:GetItem", "dynamodb:Query"]
    resources = [aws_dynamodb_table.measurements.arn]
  }
}

module "export" {
  # …
  extra_policy_json = data.aws_iam_policy_document.export.json
}
```

- Don't attach a managed policy to `exec_role_name`: the pipeline may not be
  allowed to do that.
- The permissions boundary is the upper limit. What it doesn't allow is refused,
  also when it is in `extra_policy_json`.
- Don't use the sids `LambdaServiceLogs` and `LambdaServiceDecryptEnvVars`. Those
  are the module's own, and a statement of yours with the same sid is dropped
  without a message.

## Mistakes to look for

1. **`function_arn` or a permission without `qualifier`** for something that calls
   the function. See above.
2. **`live_alias_invoke_arn` outside API Gateway.**
3. **No `permissions_boundary_arn` in a pipeline.** The plan is fine, and the apply
   fails with "AccessDenied" on `iam:CreateRole`.
4. **An `exec_role_path` that doesn't fit the deploy role.** A deploy role whose
   name starts with the repository's name only manages roles below
   `/services/<repository>/`, so the default `/` fails at apply. An older deploy
   role, with `-cicd-` in its name, only manages roles at `/`.
   **Don't just change the path of a function that is already running.** That deletes
   the role and creates a new one, and neither kind of deploy role may do both. The
   function can then be left without a role. A person with enough permissions has to
   remove the old role first, right before the deploy with the new path.
   After the move, the alias can't go back to a version from before it: every version
   keeps the role it was published with, and that role is gone. To go back, deploy
   the older artifact again, as a new version.
5. **The wrong `handler`.** The plan and the apply are fine, and every call fails.
6. **Two deployments with the same names.** The names come from the context, so two
   pipeline stages with the same `stage` in one account take over each other's
   function. Give each its own `stage`, or its own `attributes`.
7. **A name that is too long.** The role's name is the first to reach the limit of
   64 characters: `vlt-us-dev-cicd-mobile-export-exec` for the function
   `vlt-us-dev-mobile-export`. The plan says so. Shorten `service_name`.
8. **A `log group already exists` error.** The module never deletes its log group,
   so it is still there after a rename or a destroy. What to do depends on whether
   Terraform's state already has a log group for this module:
   - **It has none,** for example after a destroy. Import the group and keep its logs:
     `terraform import 'module.export.aws_cloudwatch_log_group.this' '/aws/lambda/<function>'`.
   - **It has one,** because a service gets an earlier name back. The import then
     fails. Delete the old group with `aws logs delete-log-group`, if its logs may go.
     To keep them, first take the current group out of the state with
     `terraform state rm`, and then import the old one. Nobody manages the current
     group after that.
9. **A `kms_key_arn` whose key policy doesn't allow CloudWatch Logs.** Creating the
   log group then fails. The policy must let `logs.<region>.amazonaws.com` use the
   key.

## Roll back

- **To stay on the old version:** deploy again with the previous `artifact_key` and
  `artifact_version`.
- **At once:** move the alias, with
  `aws lambda update-alias --function-name <function> --name live --function-version <number>`.
  Terraform doesn't know about that: the next apply moves the alias to the newest
  version again.

## Outputs

- To call it: `live_alias_arn`, `live_alias_invoke_arn`, `alias_name`,
  `function_name`.
- To pin or inspect: `function_arn`, `qualified_arn`, `published_version`.
- The role: `exec_role_name`, `exec_role_arn`.
- The logs: `log_group_name`, `log_group_arn`, for alarms and metric filters.
- For names and tags next to it: `tags`, and `label_context` for a child label. It
  has no name, so give the child one that no other service has.
