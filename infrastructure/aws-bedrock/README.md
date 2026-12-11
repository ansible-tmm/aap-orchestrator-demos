# AWS Bedrock infrastructure (demo prerequisite)

These playbooks are **not** on the AWS Bedrock Automated Troubleshooting marketplace card. In Ansible Product Demos they are the **Setup Bedrock** installable (piece #1). Run them once per lab before binding AO Task agent credentials.

## Job templates to create

| Suggested JT name | Playbook | Purpose |
|---|---|---|
| Infrastructure \| AWS - Provision Bedrock Access | `provision_bedrock_access.yml` | Verify/document Bedrock model access in the lab account |
| Infrastructure \| AWS - Provision Bedrock Inference Endpoint | `provision_bedrock_inference_endpoint.yml` | Start a LiteLLM proxy in front of Bedrock and print AO credential fields |

## What AO needs

After the inference endpoint playbook finishes, create an AO AI credential with:

- **base_url** - printed LiteLLM URL (`http://<host>:4000/v1`)
- **api_key** - printed master key
- **model** - printed model name (default `bedrock-claude`)

Bind that credential on both Bedrock agent steps in the troubleshooting workflow. Keep LiteMaaS for other demos.

## Notes

- Requires AWS credentials with Bedrock invoke permission in the chosen region.
- LiteLLM runs via Podman on the target host (bastion or dedicated EE host).
- Model id defaults to Anthropic Claude on Bedrock; override with `bedrock_model_id`.
