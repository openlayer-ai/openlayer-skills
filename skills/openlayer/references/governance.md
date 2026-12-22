---
name: openlayer-governance
description: Set up and track AI compliance in Openlayer governance — activate built-in frameworks (EU AI Act, ISO 42001, OSFI E-23) or build custom ones, manage platform vs evidence-based rules, scope to projects, and read compliance via the REST API or the UI. Use when the user asks about compliance, frameworks, audits, rules, or governance.
---

# Openlayer Governance

Governance tracks AI compliance across a workspace: a **framework** is a set of **rules** scoped to
projects, each scoped project gets a compliance checklist, and engineering work produces the evidence.
It is driveable **both via the UI and a full REST API**.

Docs (concepts): https://docs.openlayer.com/governance/overview.md and the per-topic pages
(`activate-framework`, `api-access`, `build-custom-framework`, `platform-rules`, `evidence-based-rules`,
`project-compliance`). Confirm request/response schemas from the API reference / OpenAPI.

## Two kinds of rules

- **Platform rules** — satisfied **automatically** as a byproduct of using Openlayer: capturing
  production traces, running CI/CD tests, evaluating bias/PII/hallucination, project metadata (owner,
  risk, approval). No upload. https://docs.openlayer.com/governance/platform-rules.md
- **Evidence-based rules** — a document, statement, or link (model card, risk assessment, policy), or
  an attestation of a value measured outside Openlayer, per project or workspace-wide, with a renewal
  cadence. Create attestation rules via the API. https://docs.openlayer.com/governance/evidence-based-rules.md

## REST API (frameworks, rules, compliance, evidence)

All endpoints take bearer `OPENLAYER_API_KEY` (workspace-scoped). Most are keyed by **`workspaceId`** —
get yours from `GET /projects` (each project carries a `workspaceId` field) or the workspace settings
page in the app. Governance endpoints are in the REST API reference (e.g.
https://docs.openlayer.com/api-reference/rest/governance/create-rule.md); confirm schemas there and in the
governance docs pages.

- **Frameworks:** `GET|POST /workspaces/{workspaceId}/frameworks` (create needs only `name`) ·
  `GET|PUT|DELETE /frameworks/{id}` (only custom frameworks delete; built-ins are `immutable` with a
  non-null `builtInSlug`) · `GET /frameworks/{id}/projects` · `GET /frameworks/{id}/project-rule-stats`.
- **Scope / activate:** `PUT /frameworks/{id}` with `enabled` + a `projectSelector`. Picks,
  future-project criteria, and the selector round-trip:
  https://docs.openlayer.com/governance/api-access.md (UI:
  https://docs.openlayer.com/governance/activate-framework.md). `match` criteria are ANDed. With no
  `includeProjectIds`, an empty or null `match` applies to every project. `property` is `name`,
  `ownerId`, `taskType`, `riskLevel`, `riskTotalScore`, or `tagIds` (project tag UUIDs from
  `GET /workspaces/{workspaceId}/project-tags`; `operator` `in` = any, `notIn` = none;
  `equals`/`notEquals` fold into those; other operators and non-UUID values are rejected).
  `modelTypes` is not in the enum (legacy writes are auto-converted to `tagIds`). `id` and
  `approvalStatus` are not `match` properties.
- **Rules:** `GET|POST /workspaces/{workspaceId}/rules` (create requires `name`, `scope`
  [`workspace`|`project`], `type` [`evidence`|`platform`]) · `POST /workspaces/{workspaceId}/rules/batch`
  (body is a **bare JSON array**, not `{items:[...]}`) · `GET|PUT|DELETE /rules/{id}`. A `platform` rule
  also needs an **`automationType`** so the evaluator can auto-check it (without one the rule-result is
  `status: error` "Unknown automation type"); values: `development_mode_enabled`,
  `development_traces_enabled`, `development_notifications_enabled`, `monitoring_mode_enabled`,
  `monitoring_traces_enabled`, `monitoring_sessions_enabled`, `monitoring_users_enabled`,
  `monitoring_notifications_enabled`, `test_setup`, `project_risk_level_set`, `project_description_set`,
  `project_owner_set`, `test_coverage`. `test_coverage` also needs `automationParams` with snake_case
  inner keys: `categories` (required; each `{name, subtypes, metric_keys?}`), plus optional `mode` and
  `required_step_names`. Unknown keys are rejected with 400.
  `test_setup` accepts `automationParams.requires_passing` (strict boolean; `"true"` or `1` gets 400).
  `PUT /rules/{id}` replaces the whole `automationParams` object, so include existing keys when toggling
  it. Default (`false`/omitted) passes once matching tests exist; `true` requires active matching tests
  to pass (full evaluation rules — including paused/suggested exclusion and skipped-result handling:
  https://docs.openlayer.com/governance/platform-rules.md#require-tests-to-pass and
  https://docs.openlayer.com/governance/api-access.md).
  An `evidence` rule can also carry `evidenceGuidance` (markdown) and an evidence
  template (`evidenceTemplateName` + `evidenceTemplateStorageUri`, optional
  `evidenceTemplateDescription`): evidence rules only, built-in rules' guidelines are read-only, and the
  template URI must be your own presigned upload in the workspace (`POST` to upload,
  `GET /storage/presigned-url` to download).
- **Auto-create `test_setup` tests:** `autoCreateTests` and `autoCreateTestRuleIds` on
  `PUT /frameworks/{id}`, and the UI review:
  https://docs.openlayer.com/governance/api-access.md and
  https://docs.openlayer.com/governance/activate-framework.md. Nothing is created from framework POST,
  on a disabled framework, or in the PUT response. The job runs after a PUT that leaves an **enabled**
  framework with the switch on, including when the rule subset or `enabled` changes. A PUT that omits
  `autoCreateTests` keeps the stored value.
  `GET /frameworks/{id}/auto-creatable-tests?taskType=…` returns `autoCreatable`, `creatableTaskTypes`,
  `blocker` (`requires_column`, `requires_parameters`, `requires_reference_dataset`,
  `unsupported_subtype`, `no_default_threshold`), and `usesLlmJudge` per rule.
- **Attach rules to a framework:** rules are created standalone on the workspace, then linked via
  `PATCH /frameworks/{id}/rules` with `{"ops": [{"op": "attach", "ruleId": "<id>"}]}` (`"op": "detach"`
  to remove). Passing `frameworkId` in the rule-create body is **silently ignored** — you must PATCH.
  Built-in frameworks can't detach rules.
- **Compliance status:** `GET /workspaces/{workspaceId}/rule-results` (filter to one framework with
  `?frameworkId=<id>`; results are per scoped project) · `GET|PUT /rule-results/{id}`.
- **Evidence:** `GET|POST /rule-results/{id}/evidence` — for document, url, and text, the required
  field depends on the rule's `evidenceType`: document → `storageUri`, url → `url`, text → `text`. Send
  **only** that one field (e.g. `{"storageUri": "..."}`) — an extra field like `fileName` gets 400
  "Unknown field." Posting valid evidence of those types flips the rule-result from `pending` to
  `passing` unless `requireEvidenceReview` or the Evidence review AI feature is on (non-attestation
  evidence then stays `pending` until a different user approves it via `POST /evidence/{id}/review` — or
  AI review auto-decides — and rejection sets the result to `failing`). For a **document**, get the `storageUri`
  by uploading the file first via the storage presigned-URL flow (`client.storage.presigned_url` /
  `POST /storage/presigned-url?objectName=<name>`, which returns `storageUri`, a one-time upload `url`,
  and optional `fields`), then post the returned `storageUri` — see `references/data-access.md`. Match
  the upload method to the `storageUri` scheme (the SDK upload helpers handle this automatically):
  `s3://` and `local://` take a `multipart/form-data` POST (for `s3://`, send every key/value from
  `fields` before the `file` field); `azure://`, `gcs://`, and `oci://` take a raw-bytes `PUT` with the
  file's `Content-Type` (`azure://` also requires `x-ms-blob-type: BlockBlob`).
  For a document rule whose source lives in Confluence, `POST /rule-results/{id}/evidence/confluence` with
  `{"pageId", "version"}` attaches an immutable versioned snapshot instead of downloading and re-uploading
  the file (document rules only). Both the workspace and the calling user must have connected Confluence in
  the app first.
  An **attestation** posts `value`, `periodStart`, `periodEnd` (`YYYY-MM-DD`, end not in the future), and
  `description`; optional proof is `url` or `storageUri` (not both), and `unit` must match the rule if
  sent. Only the latest `periodEnd` counts. https://docs.openlayer.com/governance/api-access.md

Bearer `OPENLAYER_API_KEY` is sufficient for all of the above (no cookie/admin auth needed).

Typical flow: create/activate a framework → scope it to projects → rules generate `rule-results` per
project → satisfy platform rules by doing the work, upload evidence for evidence-based rules → read
`rule-results` / `project-rule-stats` for status.

## How an agent helps most

Platform rules are satisfied **by code you can write**: set up monitoring
(`references/monitoring-instrumentation.md`), add CI/CD eval gates (`references/ci-cd.md`), and create
the relevant tests (`references/tests.md`, e.g. PII / bias / hallucination). That turns compliance into
a byproduct of the integration work — then read `rule-results` to confirm it flipped to satisfied.
For a `test_setup` rule, flip `autoCreateTests` instead of hand-building tests. Check
`GET /frameworks/{id}/auto-creatable-tests` and create only rules that return a `blocker`
(`references/tests.md`). With `requires_passing: true`, creating the tests is not enough: they must run
and pass, and a rule that requires both development and monitoring needs a separate test per mode for
each metric (auto-create fills in the missing one).

## Common Mistakes

| Mistake | Problem | Fix |
| ------- | ------- | --- |
| Assuming governance is UI-only | Misses automation | There is a full REST API (frameworks/rules/rule-results/evidence) |
| Activating a framework but not scoping it to projects | No checklist appears | Set `enabled` + a `projectSelector` on the framework |
| `match` on `id` or `approvalStatus` | Not `match` properties — matches nothing | Pin with `includeProjectIds` (governance API page). Criteria: `name`, `ownerId`, `taskType`, `riskLevel`, `riskTotalScore`, `tagIds` |
| Scoping by tag name or `modelTypes` | `modelTypes` is not in the enum (legacy writes auto-convert to `tagIds`); non-UUID values are rejected | `tagIds` of project tag UUIDs from `GET /workspaces/{workspaceId}/project-tags`, `operator` `in` (any) or `notIn` (none) |
| Read-modify-write of `projectSelector` | Silently unpins projects that joined through `match` | Omit `projectSelector` to keep the current scope (https://docs.openlayer.com/governance/api-access.md) |
| `/rules/batch` body as `{items:[...]}` | 400 "is not of type array" | Send a bare JSON array of rule objects |
| Setting `frameworkId` in the rule-create body to link it | Silently ignored — rule stays unattached | Create the rule, then `PATCH /frameworks/{id}/rules` with `{"ops":[{"op":"attach","ruleId":...}]}` |
| Creating a `platform` rule with no `automationType` | rule-result errors "Unknown automation type" | Set a valid `automationType` (e.g. `monitoring_traces_enabled`) so it can auto-evaluate |
| Expecting auto-created tests from framework POST, a disabled framework, or the PUT response | Nothing is created then | The job runs after a PUT that leaves an **enabled** framework with `autoCreateTests` on. A create POST has no rules yet, so a subset's `autoCreateTestRuleIds` goes on a later PUT. Hand-build only rules whose `blocker` is set (`requires_column`, `requires_parameters`, `requires_reference_dataset`, `unsupported_subtype`, `no_default_threshold`) |
| Sending a non-boolean `requires_passing`, sending a partial `automationParams` on `PUT /rules/{id}`, or expecting a `requires_passing: true` rule to pass once its tests are created | 400 on `automationParams`, wiped `automationParams` keys, or the rule keeps failing | Send a JSON boolean with the full `automationParams` object, then run the tests and get them passing in each required mode |
| Rule create with only `name` | 400 (scope/type required) | Include `scope` and `type` |
| Evidence POST with the wrong field, or an extra field (e.g. `fileName`) | 400 (field required / "Unknown field") | For document, url, and text, send exactly one field matching `evidenceType`: `storageUri`/`url`/`text`. An attestation needs `value`, `periodStart`, `periodEnd`, and `description` (https://docs.openlayer.com/governance/api-access.md) |
| Using one upload method for every presigned URL | Upload rejected by the storage backend | Pick by `storageUri` scheme: `s3://` & `local://` → `multipart/form-data` POST (`s3://` with `fields` before `file`); `azure://`, `gcs://`, `oci://` → raw `PUT` with `Content-Type` (`azure://` adds `x-ms-blob-type: BlockBlob`) |
| Expecting `passing` right after posting evidence, or trying to approve your own upload | Result stays `pending` when `requireEvidenceReview` or the Evidence review AI feature is on (or flips to `failing` if rejected); self-review returns 403 | Check `evidenceReviewState` / `reviewStatus` (and `aiReviewStatus` / `aiRecommendation` / `aiReason` if AI review is on); unless AI auto-decides, a different user must approve via `POST /evidence/{id}/review` |
| Exporting a Confluence page and uploading via presigned URL | Loses Confluence page version tracking | Use `POST /rule-results/{id}/evidence/confluence` with `{"pageId", "version"}` (after connecting Confluence in the app) |
| Confusing the two rule types | Wrong expectation | Platform rules auto-satisfy via usage; evidence rules need a submission (document, link, statement, or attestation) |
| Trying to `DELETE` a built-in framework/rule | Rejected | Only custom frameworks/rules are deletable |
| Treating platform rules as manual config | Wasted effort | Do the monitoring/testing work; the rule-result flips automatically |
| Uploading evidence that doesn't match the rule's intent | Rule stays effectively unmet | Read the rule's `evidenceGuidance` and template (if set) before preparing evidence |
| Setting an evidence template without both `evidenceTemplateName` and your own workspace `evidenceTemplateStorageUri` (or on a platform/built-in rule) | 400 / 403 | Evidence rules only (custom for edits); pair a name with a `storageUri` you uploaded via `POST /storage/presigned-url` (empty string clears a field) |
