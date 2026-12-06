# Lecture 07 answers

## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

Paste the filtered plan from STEP 3 item 5.

- STEP 3 final plan line — `Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 final apply line — `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.` (Terraform state afterwards held the same 36 managed resources)
- STEP 4 `cloudfront_distribution_id` — `E37F0CWQAVZ1J`
- STEP 5 unauthenticated API result (first curl line) — `HTTP/2 401`
- STEP 5 Lambda logs (filtered using the command in the exercise)

```text
2026-12-06T19:02:21.346000+00:00 2026/12/06/[$LATEST]5fd2c4cdd5464224a053dde357ce4685 Using model: us.amazon.nova-lite-v1:0
2026-12-06T19:02:23.856000+00:00 2026/12/06/[$LATEST]5fd2c4cdd5464224a053dde357ce4685 Bedrock response: {"output": {"message": {"content": [{"text": "To log in to your AWS (Amazon Web Services) account, you'll need to follow these steps: … (answer text shortened)"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 416, "totalTokens": 427, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}, …}
2026-12-06T19:02:23.868000+00:00 2026/12/06/[$LATEST]5fd2c4cdd5464224a053dde357ce4685 REPORT RequestId: 3b089cd3-cc06-415b-b04b-094848b4f1e3	Duration: 4216.28 ms	Billed Duration: 4493 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 276.16 ms
```

- Observations and questions
  - The plan matched the expected 36 resources for one email. The Lambda block showed what will actually run: Python 3.14, 128 MB memory, a 30-second timeout, the Nova Lite model ID and the ARN of the shared Bedrock role, all set through environment variables.
  - Calling the API without signing in returned `401`. API Gateway's Cognito authorizer rejected the request before Lambda ran, so the logs contain only my signed-in request.
  - The signed-in question ("Where can I find the account to log in to AWS") was answered by my own account's Bedrock. The logs show no switch to the shared Bedrock role. It used 11 input and 416 output tokens and took about 4.2 seconds, including a 276 ms cold start (`Init Duration`).
  - The answer was generic AWS console instructions, because the model knows nothing about this course's SSO portal. Like the Lecture 01 bare LLM, the deployed app has no tools or glossary, only a model behind an API.
  - The Lambda function writes the full user message and the full model response to CloudWatch Logs. That makes checks like this easy, but in a real service those logs would store users' private text. I would log only metadata, such as token counts and duration, or log content only behind a debug flag.
  - Question: the frontend is public on CloudFront, while only the API requires Cognito sign-in. Is that the usual split, or do production apps also restrict the static site?

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress (Basic / Implementation / Advanced 1 / Advanced 2)
- Work performed
- Basic results (operation, access, architecture and monthly estimate)
- Where you used AI and what you verified yourself
- Observations and questions

### Implementation

- Change and reason
- Plan differences (final line and changed resources)
- Before/after results for the same question
- Rollback procedure and result

### Advanced 1

- Provider and model
- API details (authentication and request/response format)
- How the API key was provided (omit the key)
- Observed failure and evidence for its cause and fix
- Results (for example Lambda logs)
- Restoration before Advanced 2 (final plan line and `Using model:`)

### Advanced 2

<!-- Redact IDs and emails. Use the redacted STEP 3 command for plan excerpts. -->

- 2-1 criteria set before Green
- 2-1 Green change
- 2-1 final plan lines for alias, canary, switch and rollback
- 2-1 canary counts by version and observed differences
- 2-1 switch or rollback decision and reason
- 2-1 rollback time
- 2-1 drift after changing the alias outside Terraform and how you reconciled it
- 2-2 AI used and prompt
- 2-2 deployment report and decision
- 2-2 canary report and decision
- 2-2 switch report and decision
- 2-2 AI mistakes or rule violations and differences from 2-1

## Cleanup

<!-- Complete and push when done with AWS. If continuing beyond the deadline, record the planned cleanup date and update this section afterward. -->

- Cleanup status (done / scheduled, with date) — done, 2026-12-07
- Final `terraform destroy` line — `Destroy complete! Resources: 36 destroyed.` (`terraform plan -destroy` beforehand: `Plan: 0 to add, 0 to change, 36 to destroy.`, listing only the app's own resources)
- Final state bucket deletion line (redact the account ID) — `Deleted bucket simplechat-tfstate-<ACCOUNT_ID>-us-east-1.`
  - `delete-state-bucket.sh` confirmed `State contains no managed resources.`, then stopped with `ParamValidation: Bad value for --query Objects: Versions[].Key: Key`. AWS CLI 2.43 rejected the `{Objects: ..., Quiet: ...}` query, and nothing was deleted. I finished the same steps by hand: I listed the bucket's 10 object versions and 5 delete markers (only `simplechat/terraform.tfstate` and its `.tflock`), deleted them with `aws s3api delete-objects`, checked that 0 versions remained, then ran `aws s3api delete-bucket` and removed `terraform/backend.hcl`.
  - Afterwards the CLI showed 0 `simplechat` S3 buckets, CloudFront distributions, `simplechat` Lambda functions, API Gateway REST APIs, Cognito user pools, `/aws/lambda/simplechat` log groups and `simplechat` IAM roles in the account.
