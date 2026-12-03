# Requirements - AWS Bedrock Automated Troubleshooting

## Infrastructure

- AAP Controller + automation orchestrator + EDA
- AWS account: SQS create/send/receive; Bedrock `InvokeModel`
- RHEL 10 host with SSH from AAP execution environment
- OpenFlake (or ServiceNow-compatible Table API) for incidents
- LiteLLM (or equivalent) OpenAI-compatible proxy in front of Bedrock - see `infrastructure/aws-bedrock/`

## Collections / packages

- `amazon.aws` (EDA SQS source; boto3 on Controller for setup/publish playbooks)
- Podman on the Bedrock proxy host
- Target host: `nginx` package (installed by inject/golden playbooks)

## Credentials

| Where | Credential |
|---|---|
| SQS / Bedrock access playbooks | AWS |
| Host JTs | Machine (SSH) |
| OpenFlake JTs | OpenFlake custom credential (`openflake_instance_url`, user, password) |
| AO agent steps | Bedrock-backed AI credential from inference endpoint playbook |
| AO AAP steps | AAP Controller token/OAuth for job launch + MCP |

## Variables

| Var | Default | Purpose |
|---|---|---|
| `bedrock_event_queue_name` | `aap-bedrock-troubleshooting` | SQS queue |
| `aws_region` | `us-east-1` | AWS region |
| `target_host` | (required for publish) | Inventory hostname in SQS payload |
| `ao_webhook_url` | (required for EDA) | AO webhook including `/bedrock-automated-troubleshooting` |
| `bedrock_model_id` | Claude 3.5 Sonnet on Bedrock | Underlying model for LiteLLM |
