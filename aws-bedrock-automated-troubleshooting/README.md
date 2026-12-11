# AWS Bedrock Automated Troubleshooting

**Status: Coming soon** - scaffold ready for lab wiring and smoke test.

**Outside automation orchestrator (human setup):** inject a broken **nginx** config on **RHEL 10** (AAP JT or by hand). That failure is what monitoring/SQS (or a manual AO start) reacts to.

**Inside AO:** two triggers (manual survey **and** SQS/EDA webhook) → gather evidence → Bedrock plan (+ AAP MCP) → **open OpenFlake with that AI plan** → approval. Approved path remediates, Bedrock writes a close summary, then AAP **closes OpenFlake**; rejected path branches to a Bedrock rejection note on the ticket (no host changes).

## Flow

```text
Outside AO:
  Inject nginx fault (AAP JT or manual) → SQS event (optional if using manual AO trigger)

Inside AO:
  Manual trigger  AND/OR  SQS/EDA webhook  (two entry points)
    → Gather evidence
    → Bedrock agent (+ AAP MCP)
    → Open OpenFlake incident (evidence + AI analysis + recommended JT)
    → Human approval
         ├── Approved → Golden config JT → Validate → Bedrock close summary → Close OpenFlake
         └── Rejected → Bedrock rejection note → Update OpenFlake (escalate, no remediations)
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
