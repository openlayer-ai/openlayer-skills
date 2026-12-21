---
name: openlayer-gateway
description: Route an app's LLM calls through the Openlayer Gateway for spend limits, gateway-issued API keys, runtime guardrails, model routing, and zero-instrumentation observability. Use when the user wants a proxy/gateway in front of providers without instrumenting app code.
---

# Openlayer Gateway

The Gateway is a proxy between your app and LLM providers. Point your client at it and you get spend
caps, gateway-issued keys, guardrails, provider routing, and auto-tracing — **with no app
instrumentation**. This is an alternative integration path to the SDK tracing in
`references/monitoring-instrumentation.md`.

Docs: https://docs.openlayer.com/gateway/overview.md (+ per-topic pages below). Confirm current code from the docs.

## Integrate an app (the only app-side change)

Override the base URL and use a **gateway key** (`sk-olga-…`), not a provider key:

```python
from openai import OpenAI
client = OpenAI(base_url="https://your-gateway.example.com/v1", api_key="sk-olga-...")
resp = client.responses.create(model="gpt-4o-mini", input="Hello!")
```

- `/v1/chat/completions` is served on the `openai` incoming format as a native passthrough for provider formats `openai` and `azure_openai` (the request goes upstream as sent; the response or stream comes back as the provider sent it). Cross-format routing to Anthropic works only on `/v1/responses`. A rule that routes `/v1/chat/completions` to an `anthropic` provider is refused with a 503 naming the rule.
- Auth header: `Authorization: Bearer sk-olga-…` (or `X-Api-Key`). Never put the *admin* key in app code.
- First request: https://docs.openlayer.com/gateway/make-your-first-request.md
- Gemini apps keep the Google Gen AI SDK in API-key mode, with the gateway key as the API key and the base URL set to the gateway root (not `/v1`): `genai.Client(api_key="sk-olga-...", http_options={"base_url": "https://your-gateway.example.com"})`. `vertexai=True` (Vertex-shaped paths) is not served.
- Gemini requests route only to `vertex_ai` providers. A route to or from the OpenAI or Anthropic APIs is refused with a 503 (no translation).
- **Trace session & custom metadata headers** (stripped before forwarding; pass via `extra_headers`, `headers`, or `default_headers`): `X-Openlayer-Session-Id` (≤255 chars) sets `session_id` to group multi-turn traces (otherwise each trace gets its own session). `X-Openlayer-Metadata` takes a JSON object of ≤16 keys (≤64 chars each) with flat scalar values only (strings ≤512 chars, finite numbers / 64-bit ints, or booleans); each key lands in root-step metadata and as an Openlayer column. Request-body `metadata` is ignored. Invalid JSON, oversized/excess entries, non-scalars, and reserved names (gateway labels like `model`/`provider`/`api_key_name`, row/root-step fields like `inferenceId`/`user_query`/`session_id`, and `openlayer_*`) are silently dropped without failing the request.
- **`X-Request-ID` must be unique per request**: it becomes the trace ID in Openlayer, so reusing it across requests collides/overwrites the trace. Use `X-Openlayer-Session-Id` to group multi-turn requests.

## Configure the gateway (admin, mostly UI)

- **Connect providers** (name, base URL, format `openai`/`anthropic`/`azure_openai`/`vertex_ai`; a provider key in an env var, or for `vertex_ai` a service-account JSON key file): https://docs.openlayer.com/gateway/connect-providers.md
- **Issue/revoke API keys** (`sk-olga-…`), per app/teammate: https://docs.openlayer.com/gateway/api-keys.md
- **Budgets & limits** (cost/requests/tokens, per key or team, daily/weekly/monthly) — UI; hitting a cap returns `429` and the request is not forwarded: https://docs.openlayer.com/gateway/budgets-and-limits.md
- **Guardrails** (PII / prompt-injection; input/output/both; block or redact): https://docs.openlayer.com/gateway/guardrails.md — see `references/guardrails.md`. Output guardrails skip streamed responses.
- **Observability**: set an Openlayer API key + inference pipeline id in the gateway config and every request is published as a trace — no SDK in the app: https://docs.openlayer.com/gateway/observability.md
- **Model routing / use any model**: route `/v1/responses` to Anthropic (and back) with auto-translation; images/docs/web-search aren't translated (`501`): https://docs.openlayer.com/gateway/route-requests.md , /gateway/use-any-model.md

## Gateway vs SDK tracing

Both publish traces to an inference pipeline. Gateway = zero app code, also gives spend/keys/routing;
SDK tracing = finer-grained custom spans via `@trace`. Don't run both for the same calls (duplicates).

## Common Mistakes

| Mistake | Problem | Fix |
| ------- | ------- | --- |
| Routing `/v1/chat/completions` to an `anthropic` provider | Refused with a 503 naming the rule; Chat Completions is not translated cross-format | Use `/v1/responses` for Anthropic models through an OpenAI-shaped API |
| Using `vertexai=True` | Vertex-shaped paths are not served | Keep the Google Gen AI SDK in API-key mode; base URL is the gateway root |
| Routing Gemini to an OpenAI or Anthropic provider, or through `/v1/responses` | Cross-API routes are refused with a 503; Gemini is not translated | Route Gemini only to a `vertex_ai` provider |
| Using a provider key in the app | Bypasses the gateway | Use the gateway `sk-olga-…` key |
| Putting the admin key in app code | Security risk | Admin key is for the portal only; ship issued API keys |
| Adding SDK tracing on top of the gateway | Duplicate traces | Pick one path per call |
| Expecting output guardrails to catch streamed tokens | They don't run on streams | Guard at input, or disable streaming where it matters |
| Assuming providers auto-connect | No upstream configured | Add providers in gateway config first |
| Passing custom metadata in the request body's `metadata` field | Ignored by the gateway | Send a JSON object in the `X-Openlayer-Metadata` header instead |
| Reusing `X-Request-ID` to group a conversation | Sets the trace ID, so requests collide/overwrite the same trace | Keep `X-Request-ID` unique per request; group turns with `X-Openlayer-Session-Id` |
| Sending nested/non-scalar values or reserved names (`user_query`, `inferenceId`, `model`, `api_key_name`, `openlayer_*`) in `X-Openlayer-Metadata` | Silently dropped without failing the request | Use flat scalars (strings, finite numbers, booleans) and non-reserved key names |
