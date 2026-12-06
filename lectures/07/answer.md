# Lecture 07 answers

## Exercise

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

- Progress — Basic
- Work performed — Completed STEP 5 (signed in through the invitation email and asked a question in the browser), then read the Lambda logs, the Terraform code and `terraform state list` before cleanup, and looked up us-east-1 prices with `aws pricing get-products`.
- Basic results (operation, access, architecture and monthly estimate)

  **Operation (from the STEP 5 logs)**

  | Item | Value |
  |---|---|
  | Time | 2026-12-06 19:02:21 UTC |
  | Model (`Using model:` / `terraform output model_id`) | `us.amazon.nova-lite-v1:0` |
  | Tokens (`usage`) | input 11 / output 416 / total 427 |
  | Execution time (`REPORT`) | Duration 4,216 ms, Billed 4,493 ms, Init 276 ms (cold start), Max Memory 90 of 128 MB |

  **Access**

  | Who / what | Who can do it | Why (code) |
  |---|---|---|
  | See the page | Anyone with the URL | CloudFront serves it publicly over HTTPS (`redirect-to-https`). The S3 bucket itself blocks public access, and only this CloudFront distribution may read it (Origin Access Control plus a bucket policy limited to `cloudfront.amazonaws.com` with `AWS:SourceArn`). |
  | Call the API (`POST /chat`) | Only signed-in users | `authorization = "COGNITO_USER_POOLS"`. Without a token I got `HTTP/2 401`, and Lambda did not run. Only the CORS preflight (`OPTIONS`) has `authorization = "NONE"`, and it just returns CORS headers. |
  | Sign up | Nobody | `allow_admin_create_user_only = true`. The only account is the one Terraform created from `allowed_emails` (`aws_cognito_user.allowed[0]`), which received a temporary password by email. |
  | Requires login | Getting answers | Every path to Lambda and Bedrock goes through the Cognito authorizer. The static page loads without login, but cannot chat. |

  **Architecture → resources in `terraform state list` (36 managed resources)**

  | Role | Resources |
  |---|---|
  | CDN (CloudFront) | `aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website` |
  | Static files (S3) | `aws_s3_bucket.website`, `aws_s3_bucket_public_access_block.website`, `aws_s3_bucket_policy.website`, `aws_s3_bucket_cors_configuration.website`, `aws_s3_object.index_html`, `aws_s3_object.config_js`, `aws_s3_object.frontend[...]` ×2 (hashed JS and CSS) |
  | Sign-in (Cognito) | `aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[0]` |
  | API entry (API Gateway) | `aws_api_gateway_rest_api.chatbot`, `aws_api_gateway_resource.chat`, `aws_api_gateway_authorizer.cognito`, `aws_api_gateway_method.chat_post`, `aws_api_gateway_integration.chat_post`, OPTIONS method / integration / method response / integration response ×2 each (root and `/chat`), `aws_api_gateway_gateway_response.cors[...]` ×2, `aws_api_gateway_deployment.chatbot`, `aws_api_gateway_stage.prod` |
  | Request handling (Lambda) | `aws_lambda_function.chat`, `aws_lambda_permission.api_gateway` |
  | Answers (Bedrock permissions) | `aws_iam_role.chat_lambda`, `aws_iam_role_policy.chat_lambda_bedrock` (InvokeModel, plus AssumeRole for the shared Bedrock role), `aws_iam_role_policy_attachment.chat_lambda_basic` |
  | Logs (CloudWatch Logs) | `aws_cloudwatch_log_group.chat_lambda` (30-day retention) |

  The other 8 entries in `terraform state list` are `data` sources, which Terraform reads but does not create.

  **Monthly estimate** (100 users × 10 questions × 20 days = 20,000 calls, us-east-1 on-demand prices from the AWS Price List API, before free tier)

  Nova Lite: $0.00006 per 1K input tokens, $0.00024 per 1K output tokens.

  | Scenario | Input / output tokens per call | Bedrock per call | Bedrock per month |
  |---|---|---|---|
  | Measured, single question | 11 / 416 | $0.000100 | **$2.01** |
  | Conversation, history adds input (assumed average) | 1,000 / 416 | $0.000160 | $3.20 |
  | Upper bound: 20 history messages (`MAX_HISTORY_MESSAGES`), about 4,300 input; output capped by `maxTokens = 512` | 4,300 / 512 | $0.000381 | $7.62 |

  | Other services | Calculation | Per month |
  |---|---|---|
  | Lambda | 20,000 × 4.493 s × 0.125 GB = 11,233 GB-s × $0.0000166667, plus 20,000 requests × $0.0000002 | $0.19 |
  | API Gateway (REST) | 20,000 × $0.0000035 | $0.07 |
  | CloudWatch Logs | about 4 KB logged per call (full message, payload and response) ≈ 0.08 GB × $0.50/GB | $0.04 |
  | CloudFront, S3, Cognito (100 users) | Small static assets and few page loads. Cognito's per-user pricing and free-tier eligibility need to be checked separately | not estimated |

  Total: about **$2.3/month** for single questions and **$3.5/month** with typical conversation history, up to about **$8/month** in the worst case. Bedrock output tokens make up most of it: output costs 4× as much per token as input, and one answer produced 416 output tokens for an 11-token question.

- Where you used AI and what you verified yourself — I used Claude Code to read the Lambda logs and Terraform state, look up prices with the AWS Price List API, and draft this section. I verified myself that the invitation email arrived, that I could sign in and set a new password, and that the browser showed an answer to my question. The token counts, the 401 and the 36 resources come straight from command output.
- Observations and questions
  - The output token count drives the cost. Lowering `maxTokens`, or asking the model for shorter answers, would cut cost more than switching to a cheaper input price.
  - Conversation history is resent on every call, so the input cost grows with the conversation length. `MAX_HISTORY_MESSAGES = 20` caps that growth.
  - The 4.2-second duration is mostly the time spent waiting for Bedrock, but Lambda bills the whole wait. Nova Micro or a smaller `maxTokens` would reduce both the Bedrock and Lambda cost.
  - Question: for 100 users, is Cognito's free tier enough, and would CloudFront and S3 stay within the always-free limits?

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
