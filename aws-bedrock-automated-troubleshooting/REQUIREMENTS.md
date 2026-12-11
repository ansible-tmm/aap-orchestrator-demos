# Requirements - AWS Bedrock Automated Troubleshooting

## Infrastructure

- AAP Controller + automation orchestrator + EDA
- AWS account: SQS create/send/receive; Bedrock `InvokeModel`
- APD [Deploy Cloud Stack](https://ansible.github.io/product-demos/demos/deploy-cloud-stack/) host **`aws-rhel10`** (SSH from AAP EE)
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
| `target_host` | `aws-rhel10` | Inventory hostname in SQS payload / JT limit |
| `ao_webhook_url` | (required for EDA) | AO webhook including `/bedrock-automated-troubleshooting` |
| `bedrock_model_id` | Claude 3.5 Sonnet on Bedrock | Underlying model for LiteLLM |
