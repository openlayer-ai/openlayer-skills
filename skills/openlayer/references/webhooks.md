---
name: openlayer-webhooks
description: Subscribe to Openlayer events (test created/updated/deleted, test-suite results, project and governance changes) via signed webhooks, and verify signatures. Use when wiring Openlayer into external systems — alerting, CI/CD triggers, or syncing test results and project/governance state instead of polling.
---

# Openlayer Webhooks

Openlayer sends a signed HTTPS POST to your endpoint when a subscribed event occurs — use it to alert,
trigger CI/CD, or sync, without polling.

Docs: https://docs.openlayer.com/security/webhooks/overview.md , /manage-webhooks.md , /events.md , /verify-signatures.md

## Create / manage

Webhooks are gated by a feature flag — the deployment must have `ENABLE_WEBHOOKS` enabled.
Managing a subscription is permission-gated (`*_WEBHOOK`, admin role). A workspace API key is
accepted (`Authorization: Bearer <API key>`); the key's role ceiling and workspace binding still apply.

- **UI:** Workspace settings → Webhooks → endpoint URL + event types. The **signing secret is shown
  once** — store it immediately (it can't be retrieved later).
- **REST:** `GET|POST /v1/workspaces/{workspaceId}/webhooks` and
  `GET|PUT|DELETE /v1/workspaces/{workspaceId}/webhooks/{webhookId}`.
  Create with `url` + `eventTypes[]`. Shapes:
  https://docs.openlayer.com/security/webhooks/manage-webhooks.md
- Delivery log (`GET …/webhooks/{id}/deliveries`, 90-day retention):
  https://docs.openlayer.com/security/webhooks/manage-webhooks.md
- **MCP:** when the Openlayer MCP is connected, create, list, update, and delete workspace webhooks
  with `create_alert_webhook`, `get_alert_settings`, `update_alert_webhook`, and `delete_alert_webhook`.
  `create_alert_webhook` shows the signing secret once.

## Event types

`test.created`, `test.updated`, `test.deleted`, and `tests.result.updated` (a test suite finished).
Envelope: `{ "type": ..., "timestamp": ..., "data": {...} }`. For `tests.result.updated`, the counts and
ids are nested under **`data.tests`**: `{ total, passing, failing, skipped, running, projectId,
projectVersionId, inferencePipelineId }` (verified).

`project.*` uses the same create/update `eventTypes[]`. UI groups **Projects** — `project.created`,
`project.updated`, `project.deleted`, `project.restored` — and **Governance** — `project.intake.updated`,
`project.risk.assessed`, `project.risk_exception.updated`, `project.lifecycle.changed`,
`project.lifecycle.approved`. `data.project` is the full snapshot; upsert by `data.project.id`.
Store the last applied `timestamp` per project and skip older events, dedupe on `webhook-id`, and
treat `project.deleted` as a soft delete. Payloads:
https://docs.openlayer.com/security/webhooks/events.md#project-and-governance-events

> The endpoint **URL must be HTTPS and publicly resolvable** — no localhost/private/internal IPs, no
> `openlayer.com` hosts, no credentials in the URL. Create/update returns **400** otherwise. For local
> dev, expose the endpoint through a public HTTPS tunnel. The delivery log has status/timing but no
> response body (`responseBody` is always null), so debug on the receiving side.

## Verify the signature (always)

HMAC-SHA256. Headers: `webhook-id`, `webhook-timestamp`, `webhook-signature` (space-delimited,
versioned). Signed content is `{webhook-id}.{webhook-timestamp}.{raw-body}`. The secret is `whsec_`-
prefixed **base64** — decode it before HMAC. Compare in constant time.

```python
import base64, hashlib, hmac

def verify(raw_body: bytes, headers: dict, secret: str) -> bool:
    signed = f'{headers["webhook-id"]}.{headers["webhook-timestamp"]}.{raw_body.decode()}'
    key = base64.b64decode(secret.removeprefix("whsec_"))
    expected = base64.b64encode(hmac.new(key, signed.encode(), hashlib.sha256).digest()).decode()
    return any(
        p.split(",", 1)[0] == "v1" and hmac.compare_digest(p.split(",", 1)[1], expected)
        for p in headers["webhook-signature"].split(" ")
    )
```

Deliveries expect a 2xx within ~10s; failures retry up to 3× with backoff. Dedupe on `webhook-id`
(constant across retries). Verify the doc page for current details before shipping.

## Common Mistakes

| Mistake | Problem | Fix |
| ------- | ------- | --- |
| Not saving the signing secret at creation | Can't verify; can't retrieve it later | Store it the moment it's shown |
| HMAC over the secret as-is | Verification always fails | Base64-decode after stripping `whsec_` |
| Signing only the body | Signature mismatch | Sign `{id}.{timestamp}.{body}` |
| `==` string compare on signatures | Timing-attack risk | Use `hmac.compare_digest` |
| Ignoring retries | Duplicate processing | Dedupe on `webhook-id` |
| Registering a `localhost`/private-IP endpoint | 400 on create/update | Use a public HTTPS tunnel |
| Slow/non-2xx endpoint | Marked failed, retried | Respond 2xx fast; do work async |
| Applying `project.*` deliveries in arrival order | An older retry overwrites a newer snapshot; `project.deleted` is reversible | Store the last applied `timestamp` per project and skip earlier events; dedupe on `webhook-id`; soft-delete on `project.deleted` |
| Read-only or non-admin API key on webhook CRUD | 403 | `*_WEBHOOK` is admin-role; the key's role ceiling applies |
