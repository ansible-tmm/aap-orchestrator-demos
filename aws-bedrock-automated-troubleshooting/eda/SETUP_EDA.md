# EDA setup - AWS Bedrock Automated Troubleshooting

## Prerequisites

1. Run **Bedrock Demo - Setup SQS Queue** (creates `aap-bedrock-troubleshooting`).
2. Create job template **Bedrock Demo - Post AO Webhook** pointing at `playbooks/post_ao_webhook.yml`.
3. Import the AO workflow and note the webhook URL for path `bedrock-automated-troubleshooting`.
4. Authorize an AO service account for that webhook; set Gitea-style or Controller extra vars:
   - `ao_webhook_url`
   - `ao_webhook_client_id`
   - `ao_webhook_client_secret`
   - `ao_webhook_validate_certs` (often `false` in labs)

## Rulebook activation

- Rulebook: `extensions/eda/rulebooks/aws-bedrock-automated-troubleshooting.yml`
- Attach **AAP Controller** credential and **AWS** credential with SQS read/delete.
- Extra vars example:

```yaml
aws_region: us-east-1
bedrock_event_queue_name: aap-bedrock-troubleshooting
ao_webhook_url: https://<ao-host>/api/v1/webhooks/bedrock-automated-troubleshooting
ao_webhook_client_id: <service-account-client-id>
ao_webhook_client_secret: <service-account-client-secret>
ao_webhook_validate_certs: false
```

## Smoke test

1. Inject the nginx fault on the demo host.
2. Launch **Bedrock Demo - Publish Troubleshooting Event** with `target_host` set to the inventory hostname.
3. Within a few seconds EDA should launch **Bedrock Demo - Post AO Webhook**.
4. Confirm a new run under AO **Workflow Runs**.

The SQS source exposes your JSON as `event.body` (not `event.payload`).
