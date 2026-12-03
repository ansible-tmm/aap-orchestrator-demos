# AWS Bedrock Automated Troubleshooting

**Status: Coming soon** - scaffold ready for lab wiring and smoke test.

SQS delivers an unknown-issue event. Automation orchestrator gathers host evidence, opens an OpenFlake incident, and a **Bedrock-backed Task agent** uses AAP MCP to recommend a remediation job template with a confidence score. An operator approves; AAP applies the fix; Bedrock writes the close summary.

**Demo scenario:** a broken **nginx** configuration on **RHEL 10**. Nginx is the concrete fault in the playbooks - the marketplace card markets the Bedrock troubleshooting pattern.

## Flow

```text
Inject nginx fault → Publish SQS event → EDA → AO webhook
  → Gather evidence → Open OpenFlake incident
  → Bedrock agent (+ AAP MCP) → Update OpenFlake (waiting approval)
  → Human approval → Golden config JT → Validate
  → Bedrock close summary → Resolve OpenFlake
```

## Job templates

| Suggested name | Playbook |
|---|---|
| Bedrock Demo - Inject Nginx Fault | [`playbooks/inject_nginx_fault.yml`](playbooks/inject_nginx_fault.yml) |
| Bedrock Demo - Setup SQS Queue | [`playbooks/setup_sqs_queue.yml`](playbooks/setup_sqs_queue.yml) |
| Bedrock Demo - Publish Troubleshooting Event | [`playbooks/publish_troubleshooting_event.yml`](playbooks/publish_troubleshooting_event.yml) |
| Bedrock Demo - Post AO Webhook | [`playbooks/post_ao_webhook.yml`](playbooks/post_ao_webhook.yml) |
| Bedrock Demo - Gather Host Evidence | [`playbooks/gather_host_evidence.yml`](playbooks/gather_host_evidence.yml) |
| Bedrock Demo - Open OpenFlake Incident | [`playbooks/openflake_open_incident.yml`](playbooks/openflake_open_incident.yml) |
| Bedrock Demo - Update OpenFlake Incident | [`playbooks/openflake_update_incident.yml`](playbooks/openflake_update_incident.yml) |
| Bedrock Demo - Apply Nginx Golden Config | [`playbooks/nginx_golden_config.yml`](playbooks/nginx_golden_config.yml) |
| Bedrock Demo - Validate Service Healthy | [`playbooks/validate_service_healthy.yml`](playbooks/validate_service_healthy.yml) |

## Workflow JSON

Import [`ao/aws-bedrock-automated-troubleshooting.json`](ao/aws-bedrock-automated-troubleshooting.json). Replace AAP and Bedrock credential placeholders. Webhook path: **`bedrock-automated-troubleshooting`**.

## Bedrock prerequisite (separate)

See [`../infrastructure/aws-bedrock/`](../infrastructure/aws-bedrock/) - provision Bedrock access and a LiteLLM inference endpoint, then bind the printed values as the AO AI credential on both agent steps.

## Setup

See [SETUP_GUIDE.md](SETUP_GUIDE.md) and [eda/SETUP_EDA.md](eda/SETUP_EDA.md).
