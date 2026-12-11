# Setup guide - AWS Bedrock Automated Troubleshooting

## Prerequisites

| Component | Purpose |
|---|---|
| AAP 2.7+ with automation orchestrator | Workflow + job templates |
| AAP MCP reachable from AO | Agent discovers job templates |
| RHEL 10 demo host | nginx fault + golden config target |
| AWS credentials | SQS + Bedrock |
| OpenFlake | Incident create/update/resolve |
| Bedrock inference endpoint | AO AI credential (not LiteMaaS) |

## 1. Bedrock infra (once per lab)

1. Run **Infrastructure | AWS - Provision Bedrock Access**.
2. Run **Infrastructure | AWS - Provision Bedrock Inference Endpoint** against a Podman host.
3. Create an AO AI credential from the printed `base_url`, `api_key`, and model name.
4. Details: [`../infrastructure/aws-bedrock/README.md`](../infrastructure/aws-bedrock/README.md)

## 2. AAP project and job templates

Sync this repository (or the `aws-bedrock-automated-troubleshooting/` subtree) into an AAP project. Create the job templates listed in [README.md](README.md).

Attach:

- Machine credential + inventory limit for host-targeted JTs
- AWS credential for SQS playbooks
- OpenFlake credential for incident playbooks
- Prompt on launch / extra vars as needed for AO expressions

Exact golden JT name the agent looks for:

`Bedrock Demo - Apply Nginx Golden Config`

## 3. Import AO workflow

1. Import [`ao/aws-bedrock-automated-troubleshooting.json`](ao/aws-bedrock-automated-troubleshooting.json).
2. Bind AAP credential on every `aap_job_template` step.
3. Bind the **Bedrock** AI credential + model on both agentic steps.
4. Enable AAP MCP tools on **Bedrock Plan Remediation**.
5. Authorize a service account on webhook path `bedrock-automated-troubleshooting`.

## 4. EDA

Follow [eda/SETUP_EDA.md](eda/SETUP_EDA.md).

## 5. Presenter runbook

**Outside AO**

1. **Inject** - launch Bedrock Demo - Inject Nginx Fault against the RHEL 10 host (or break nginx by hand).
2. **Signal** - either publish Bedrock Demo - Publish Troubleshooting Event (`target_host` = inventory hostname) so EDA hits the webhook, **or** skip SQS and use the AO manual trigger.

**Inside AO**

3. Confirm the imported workflow shows **both** triggers: **Manual Troubleshooting Start** and **SQS Troubleshooting Event**.
4. Confirm the run starts at one of those triggers (not at inject).
5. Expand Bedrock Plan Remediation - show `selected_template` + `confidence`.
6. Confirm OpenFlake opens **after** that plan, with analysis + recommended JT in the incident body.
7. **Approved take:** approve → golden config → validate → Bedrock close summary → **Close OpenFlake** JT.
8. **Rejected take:** reject → Bedrock Rejection Note → OpenFlake update (ticket escalated, host unchanged).

## Webhook payload

See [`test/sample_event.json`](test/sample_event.json). `requested_action` must be `bedrock_troubleshoot`.
