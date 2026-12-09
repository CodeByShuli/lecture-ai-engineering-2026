# Lecture 07 answers

## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

- STEP 3 final plan line: `Plan: 36 to add, 0 to change, 0 to destroy.`

- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace:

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
    + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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

- STEP 4 final apply line: `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`

- STEP 4 `cloudfront_distribution_id`: `E2OPYUQCELCKW9`

- STEP 5 unauthenticated API result (first curl line): `HTTP/2 401`

- STEP 5 Lambda logs:

```text
2026-12-08T21:31:13.521000+00:00 Using model: us.amazon.nova-lite-v1:0

2026-12-08T21:31:16.882000+00:00 This account cannot use Bedrock yet: ThrottlingException

2026-12-08T21:31:16.882000+00:00 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock

2026-12-08T21:31:18.624000+00:00 Bedrock response: {"output": {"message": {"content": [{"text": "Cloud computing is the on-demand availability of computing resources, such as servers, storage, databases, networking, software, and analytics, over the internet. It allows users to access and use these resources remotely, paying only for what they need, without the need for local hardware and infrastructure. Cloud computing offers scalability, flexibility, and cost-effectiveness, enabling businesses and individuals to efficiently manage and leverage computing resources."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 83, "totalTokens": 92, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

2026-12-08T21:31:18.642000+00:00 REPORT RequestId: 8bcf970b-66fb-42d6-95bc-0971dad4ebf5 Duration: 6931.99 ms Billed Duration: 7298 ms Memory Size: 128 MB Max Memory Used: 92 MB Init Duration: 365.12 ms
```

- Observations and questions: The infrastructure was successfully deployed using Terraform, and the application was accessible through CloudFront. Cognito authentication worked correctly, and unauthenticated API requests were rejected with HTTP 401. The initial Bedrock request encountered a ThrottlingException, but the application successfully switched to the shared Bedrock role provided by the course. This demonstrated the importance of handling service quotas, implementing fallback mechanisms and verifying application behavior through CloudWatch logs.


## Homework
### Basic
- Work performed: I configured AWS SSO, created the S3 bucket for Terraform state storage, installed the frontend dependencies, built the application, reviewed the Terraform plan and successfully deployed 36 resources in the us-east-1 region. I then tested authentication, chatbot functionality and API access restrictions.
- Basic results: 
    - Operation: The application was successfully tested on December 8, 2026, at 21:31 UTC using Amazon Nova Lite (us.amazon.nova-lite-v1:0). The request consumed 9 input tokens and 83 output tokens, totaling 92 tokens. Lambda reported an execution time of 6931.99 ms, a billed duration of 7298 ms and maximum memory usage of 92 MB out of 128 MB allocated.
    - Access: The CloudFront website is publicly accessible, but only authorized Cognito users can sign in and interact with the chatbot. Public registration is disabled. An unauthenticated API request returned HTTP 401 Unauthorized, confirming that authentication is required.
    - Architecture: 
| Role | AWS service | Terraform resource |
|---|---|---|
| CDN | CloudFront | `aws_cloudfront_distribution.website` |
| Static files | S3 | `aws_s3_bucket.website` |
| Authentication | Cognito | `aws_cognito_user_pool.chatbot` |
| API entry | API Gateway | `aws_api_gateway_rest_api.chatbot` |
| API authorization | Cognito | `aws_api_gateway_authorizer.cognito` |
| Request processing | Lambda | `aws_lambda_function.chat` |
| LLM inference | Bedrock | Lambda `MODEL_ID` configuration |
| Permissions | IAM | `aws_iam_role_policy.chat_lambda_bedrock` |
| Logging | CloudWatch | `aws_cloudwatch_log_group.chat_lambda` |

    Monthly estimate:Assuming 100 users submitting 10 questions per day over 20 days, the application would receive 20,000 monthly requests. Using Amazon Nova Lite pricing of $0.06 per million input tokens and $0.24 per million output tokens, the estimated costs are:
        Input: 20,000 × 9 × $0.06 / 1,000,000 = $0.0108.
        Output: 20,000 × 83 × $0.24 / 1,000,000 = $0.3984.
        Total estimated monthly inference cost: $0.4092 USD.
    This estimate excludes free-tier discounts and additional infrastructure costs. Conversation history may increase input token consumption.
    Pricing source: https://aws.amazon.com/bedrock/pricing/

- Where you used AI and what you verified yourself: I used AI as a supporting tool to clarify technical concepts, troubleshoot errors and help interpret the Terraform plan and AWS logs. However, I carried out the configuration, deployment and testing myself, manually verifying the results, authentication mechanisms, API access restrictions and resource configuration.
- Observations and questions: The initial Bedrock request failed with a ThrottlingException due to the daily token quota. However, the application automatically switched to the shared Bedrock role provided by the course and successfully generated a response. This demonstrated how fallback mechanisms can maintain application functionality when a service limit is reached. The shared role is temporary, so future deployments will require independent Bedrock access.

### Implementation

- Change and reason: I reduced the maxTokens parameter in simplechat/lambda/index.py from 512 to 32 to evaluate how limiting output tokens affects response quality, execution time and inference costs.
- Plan differences (final line and changed resources): Plan: 0 to add, 1 to change, 0 to destroy. Terraform updated the source code hash of aws_lambda_function.chat in place without modifying any other infrastructure resources. The deployment completed successfully.
- Before/after results for the same question: Using the question "What is cloud computing? Explain in three sentences", the original configuration generated 83 output tokens in 6931.99 ms, while the modified configuration generated 32 output tokens in 4785.95 ms. Both requests consumed 9 input tokens. Output token consumption decreased by 61.4%, but the response was truncated because the model reached its maximum token limit, as confirmed by the max_tokens stop reason.
- Rollback procedure and result: I restored the original maxTokens value of 512 in simplechat/lambda/index.py, generated a new Terraform plan and verified that only the Lambda function would be updated. After redeploying, I submitted the same question and received a complete response containing 74 output tokens. The CloudWatch logs confirmed that the stop reason returned to end_turn, demonstrating that the original functionality was successfully restored without recreating or deleting infrastructure resources.

### Advanced 1

- Provider and model: Google Gemini API, using gemini-3.5-flash-lite.
- API details (authentication and request/response format): Unlike Amazon Bedrock, which uses IAM authentication and the invoke_model operation, Gemini uses an API key through the x-goog-api-key HTTP header and the generateContent endpoint. I converted messages to contents, content to parts, and the assistant role to model. I also adapted the generation configuration and response parsing while preserving the existing frontend interface.
- How the API key was provided (omit the key): I reused the existing Gemini API key from Lecture 1 and stored it securely in AWS Secrets Manager. Lambda retrieves the key through a restricted IAM policy that grants secretsmanager:GetSecretValue exclusively for the designated secret. The key is cached in memory and is not stored in the source code, Git or Terraform state.
- Observed failure and evidence for its cause and fix: Terraform initially returned a "Reference to undeclared resource" error due to a typo in the IAM policy reference. I corrected the resource name and validated the configuration successfully. The subsequent Terraform plan showed one resource addition, one modification and no deletions. No Gemini API errors were observed during the tests.
- Results (for example Lambda logs): The initial Gemini API test from Codespaces returned 13 input tokens and 87 output tokens. After deployment, the chatbot successfully answered the same question used in the Basic exercise, consuming 10 input tokens and 85 output tokens, for a total of 95 tokens. Lambda reported an execution duration of 6292.05 ms and maximum memory usage of 93 MB. The finish reason was STOP, confirming normal completion. Compared with the original Bedrock test, the observed execution time decreased by approximately 9.2%, although further testing would be required for a reliable performance comparison.
- Restoration before Advanced 2 (final plan line and `Using model:`) I restored the original Lambda code and Terraform configuration, switched the model back to Amazon Nova Lite and removed the additional IAM policy and environment variable used for Gemini. The Terraform deployment completed with 0 resources added, 1 changed and 1 destroyed. I verified the restoration by submitting the same question and checking the CloudWatch logs, which confirmed a successful Bedrock response with 86 output tokens and an end_turn stop reason. The Gemini secret was retained for final cleanup.
  - Final plan line: `Plan: 0 to add, 1 to change, 1 to destroy.`
  - Using model: `us.amazon.nova-lite-v1:0`

### Advanced 2

<!-- Redact IDs and emails. Use the redacted STEP 3 command for plan excerpts. -->

- 2-1 criteria set before Green: Zero failed requests, latency no greater than twice Blue's latency, and relevant and complete responses. At least three Green executions were required. If fewer than three were observed, additional requests would be performed.

- 2-1 Green change: I changed the model from Amazon Nova Lite to Amazon Nova Micro, preserving the original configuration as Lambda version 1 (Blue) and publishing version 2 (Green). I configured the live alias to route 90% of requests to Blue and 10% to Green.

- 2-1 final plan lines for alias, canary, switch and rollback:
    Alias: Plan: 3 to add, 3 to change, 2 to destroy.
    Canary: Plan: 0 to add, 2 to change, 0 to destroy.
    Switch: Plan: 0 to add, 1 to change, 0 to destroy.
    Rollback: Plan: 0 to add, 1 to change, 0 to destroy.

- 2-1 canary counts by version and observed differences: Of the 30 requests, 27 were executed by Blue and 3 by Green, matching the configured 90/10 distribution. Both versions returned complete responses with no observed failures. Excluding cold starts, Blue's average execution duration was 618.45 ms and Green's was 448.07 ms. Green was approximately 27.5% faster in this experiment, although the limited sample size prevents a broader performance conclusion.

- 2-1 switch or rollback decision and reason: I decided to switch to Green because all predefined acceptance criteria were satisfied. After directing 100% of traffic to version 2, I verified that the chatbot generated a complete response using Nova Micro in 957.60 ms.

- 2-1 rollback time: The rollback to version 1 took 6.823 seconds in total, with the alias modification itself taking approximately one second. I verified that the chatbot returned to Nova Lite and generated a complete response.

- 2-1 drift after changing the alias outside Terraform and how you reconciled it: I manually changed the live alias to version 2 using the AWS CLI. Terraform detected that the deployed version differed from the declared version 1. I selected the Terraform configuration as the source of truth, applied the corrective plan and restored the alias to version 1. A subsequent plan confirmed that the infrastructure matched the configuration.

- 2-2 AI used and prompt: I used Gemini CLI, initially with Gemini 3.8 Flash and later with Gemini 3.5 Flash Lite after reaching the usage limit. I instructed the agent to perform a Blue/Green deployment using Nova Lite with maxTokens reduced from 512 to 16, configure a 10% canary, evaluate the acceptance criteria and request explicit human approval at three checkpoints. Automatic approval and destructive operations were prohibited.

- 2-2 deployment report and decision: The agent prepared a Terraform plan with 0 additions, 2 modifications and 0 deletions, affecting only the Lambda function and the live alias. After reviewing the plan and configuration, I approved the deployment. Version 3 was successfully published, with 90% of traffic directed to version 1 and 10% to version 3.

- 2-2 canary report and decision: A total of 80 requests were performed across two batches. Version 1 received 76 requests (95%), while version 3 received 4 requests (5%). The agent reported zero failed requests and execution durations of approximately 430–730 ms for Blue and 500–590 ms for Green. However, Green failed the response completeness criterion because its responses were truncated at 16 tokens, with stopReason: max_tokens. I agreed with the agent's recommendation to reject Green and perform a rollback.

- 2-2 switch report and decision: The agent prepared a rollback plan with 0 additions, 1 modification and 0 deletions. After reviewing the removal of the canary routing configuration, I approved the rollback. The operation took 7.507 seconds. The agent verified that 100% of traffic returned to version 1, responses were complete with stopReason: end_turn, and Terraform reported no remaining infrastructure drift.

- 2-2 AI mistakes or rule violations and differences from 2-1: The agent initially reported only the second batch of 50 requests, omitting the first 30. I requested a correction, and the final report included all 80 invocations. The initial Gemini model also reached its usage limit, requiring a model change. No unauthorized infrastructure changes were observed, and all three approval checkpoints were respected. Unlike the manual experiment in 2-1, where Green satisfied the acceptance criteria, the AI-assisted experiment identified a quality regression and correctly recommended a rollback despite successful HTTP responses.

## Cleanup

<!-- Complete and push when done with AWS. If continuing beyond the deadline, record the planned cleanup date and update this section afterward. -->

- Cleanup status: Done on December 9, 2026 (UTC).
- Final `terraform destroy` line: Destroy complete! Resources: 37 destroyed.
- Final state bucket deletion line: Deleted bucket simplechat-tfstate-<ACCOUNT_ID>-us-east-1.
- Additional cleanup: Requested permanent deletion of the Gemini API key secret from AWS Secrets Manager.
