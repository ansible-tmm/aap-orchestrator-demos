# AWS Bedrock Automated Troubleshooting

**Status: Coming soon** - scaffold ready for lab wiring and smoke test.

Default target host is **`aws-rhel10`** from [Deploy Cloud Stack in AWS](https://ansible.github.io/product-demos/demos/deploy-cloud-stack/) (Ansible Product Demos).

## What to install into Ansible Product Demos

Four surfaces (three setup/presenter pieces + the show):

| # | What | Type | Purpose |
|---|---|---|---|
| 1 | **Setup Bedrock** | Job template(s) / setup workflow | Provision Bedrock access + LiteLLM inference endpoint; print AO AI credential fields. See [`../infrastructure/aws-bedrock/`](../infrastructure/aws-bedrock/). |
| 2 | **Setup SQS + monitoring** | Job template(s) / setup workflow | Create the SQS queue, wire EDA (or equivalent) to post the AO webhook. |
| 3 | **Inject nginx fault** | Job template | Break nginx on `aws-rhel10` so the demo has something to diagnose. Outside the AO canvas. |
| 4 | **Main demo** | AO workflow + its job templates | Manual + SQS triggers → gather → Bedrock plan → OpenFlake → approve → remediate / close. |

## Flow

```text
Outside AO (presenter / setup):
  [1] Setup Bedrock (once per lab)
  [2] Setup SQS + EDA monitoring (once per lab)
  [3] Inject nginx fault on aws-rhel10 → optional SQS publish

Inside AO ([4] main workflow):
  Manual trigger  AND/OR  SQS/EDA webhook  (two entry points)
    → Gather evidence
    → Bedrock agent (+ AAP MCP)
    → Open OpenFlake incident (evidence + AI analysis + recommended JT)
    → Human approval
         ├── Approved → Golden config JT → Validate → Bedrock close summary → Close OpenFlake
         └── Rejected → Bedrock rejection note → Update OpenFlake (escalate, no remediations)
```

## Job templates (main demo + inject / SQS)

| Suggested name | Playbook | Bucket |
|---|---|---|
| Bedrock Demo - Inject Nginx Fault | [`playbooks/inject_nginx_fault.yml`](playbooks/inject_nginx_fault.yml) | #3 inject |
| Bedrock Demo - Setup SQS Queue | [`playbooks/setup_sqs_queue.yml`](playbooks/setup_sqs_queue.yml) | #2 SQS |
| Bedrock Demo - Publish Troubleshooting Event | [`playbooks/publish_troubleshooting_event.yml`](playbooks/publish_troubleshooting_event.yml) | #2 signal |
| Bedrock Demo - Post AO Webhook | [`playbooks/post_ao_webhook.yml`](playbooks/post_ao_webhook.yml) | #2 EDA helper |
| Bedrock Demo - Gather Host Evidence | [`playbooks/gather_host_evidence.yml`](playbooks/gather_host_evidence.yml) | #4 main |
| Bedrock Demo - Open OpenFlake Incident | [`playbooks/openflake_open_incident.yml`](playbooks/openflake_open_incident.yml) | #4 main |
| Bedrock Demo - Update OpenFlake Incident | [`playbooks/openflake_update_incident.yml`](playbooks/openflake_update_incident.yml) | #4 main |
| Bedrock Demo - Apply Nginx Golden Config | [`playbooks/nginx_golden_config.yml`](playbooks/nginx_golden_config.yml) | #4 main |
| Bedrock Demo - Validate Service Healthy | [`playbooks/validate_service_healthy.yml`](playbooks/validate_service_healthy.yml) | #4 main |

Bedrock setup JTs (#1) live under [`../infrastructure/aws-bedrock/`](../infrastructure/aws-bedrock/).

## Workflow JSON

Import [`ao/aws-bedrock-automated-troubleshooting.json`](ao/aws-bedrock-automated-troubleshooting.json). Replace AAP and Bedrock credential placeholders. Webhook path: **`bedrock-automated-troubleshooting`**. Manual survey default host: **`aws-rhel10`**.

## Setup

See [SETUP_GUIDE.md](SETUP_GUIDE.md) and [eda/SETUP_EDA.md](eda/SETUP_EDA.md).
