---
name: openlayer-monitoring
description: Instrument an app with Openlayer tracing for live monitoring. Use when adding observability to LLM/agent code in any language (Python/TypeScript/C# tracers; OpenTelemetry, Gateway or row streaming for Java, Go and Ruby), wrapping an LLM client, or auditing existing Openlayer instrumentation.
---

# Openlayer Monitoring — Instrumentation

Add tracing to a live app so each request becomes a trace (inputs, outputs, intermediate steps,
tokens, cost, latency) that Openlayer runs tests and alerts on.

> **Traditional / tabular ML** (scikit-learn, XGBoost — no LLM call to wrap)? `@trace` is the wrong
> tool. Publish predictions directly instead — see `references/traditional-ml.md`.

**Always fetch current code from the docs** — providers and helpers change. Start here:
- Quickstart: https://docs.openlayer.com/monitoring/instrument.md
- Other integrations (LangChain callback, LiteLLM, Bedrock, Gemini, ADK, etc.): https://docs.openlayer.com/monitoring/alternative-integrations.md
- TypeScript: look up the TS SDK section from https://docs.openlayer.com/llms.txt

## C# / .NET

The `Openlayer` NuGet package (0.2.0+) ships a tracer in `Openlayer.Tracing`: `Tracer.TraceAsync(name,
inputs, fn)` / `Tracer.StartStep(...)` for your own steps, and `IChatClient.WithOpenlayerTracing()` to
auto-trace any `Microsoft.Extensions.AI` chat client (OpenAI, Azure OpenAI, Ollama, ...; the app needs
the provider adapter, e.g. `Microsoft.Extensions.AI.OpenAI` for `AsIChatClient()`). Same env vars as
below. Read the "Tracing" section of https://github.com/openlayer-ai/openlayer-csharp#tracing for the
current API. Use the OpenTelemetry route below only when the app is already on Semantic Kernel or
Microsoft Agent Framework telemetry.

## Languages without a tracer (Java, Go, Ruby)

Only the Python, TypeScript and C# SDKs ship a tracer. The Java and Go SDKs and the Ruby SDK (beyond
its one Google Conversational Search integration) are REST clients. Do **not** hand-roll a `trace`
equivalent on top of them. Use, in order:

1. **OpenTelemetry endpoint** — the app uses an OTel-instrumented LLM framework (Semantic Kernel,
   Microsoft Agent Framework, Spring AI, Microsoft.Extensions.AI / the OpenAI .NET SDK,
   OpenLLMetry / OpenLIT, ...). Add an OTLP exporter pointed at Openlayer:
   https://docs.openlayer.com/integrations/opentelemetry.md, then the framework page
   (e.g. https://docs.openlayer.com/integrations/semantic-kernel.md,
   https://docs.openlayer.com/integrations/microsoft-agent-framework.md,
   https://docs.openlayer.com/integrations/spring-ai.md).
2. **Openlayer Gateway** — the app calls LLM APIs directly: point the client's base URL at the
   gateway; no instrumentation code (`references/gateway.md`,
   https://docs.openlayer.com/gateway/observability.md).
3. **Stream rows** — simple apps: send one row per request with the SDK's data-stream call (or REST
   `POST /data-stream`). See `references/data-streaming.md` and
   https://docs.openlayer.com/monitoring/alternative-integrations.md.

Steps 3 and 5 below are written for Python/TypeScript (C# equivalents: see above). Step 4 (verify one trace lands) applies to every path.

## Workflow

### 1. Assess current state

- Is `openlayer` installed? (`pip show openlayer` / check `package.json`.)
- Which LLM provider/framework is used? Grep the code for `openai`, `anthropic`, `litellm`,
  `langchain`/`langgraph`, `bedrock`/`boto3`, `mistral`, `groq`, `gemini`/`google.generativeai`,
  `portkey`, `oci`. The right wrapper depends on this.
- Is there existing Openlayer instrumentation to audit instead of adding fresh?

**Prefer the matching integration over manual spans** — wrappers capture model name, tokens, and cost
automatically. Use `@trace()` only for your own (non-LLM) functions.

### 2. Set up credentials and a target pipeline

Traces publish to an **inference pipeline**. Both env vars are required — without the pipeline id,
traces are created but never published:

```bash
export OPENLAYER_API_KEY=...
export OPENLAYER_INFERENCE_PIPELINE_ID=...   # required to publish
# self-hosted / local backend only:
export OPENLAYER_BASE_URL=https://api.openlayer.com/v1
```

Get a pipeline id: create a project + inference pipeline in the app, or via MCP
(`create_project` → `create_inference_pipeline`) / SDK. See `references/data-access.md`.

### 3. Instrument (minimal footprint)

The pattern (Python): wrap the LLM client with the matching tracer, decorate the functions that make
up a request with `@trace()` (or `@trace_async()` for async). Available wrappers include
`trace_openai`, `trace_async_openai`, `trace_anthropic`, `trace_litellm`, `trace_bedrock`,
`trace_mistral`, `trace_groq`, `trace_gemini`, `trace_google_adk`, `trace_portkey`, `trace_oci_genai`,
plus a LangChain callback handler. Confirm the exact import and call from the docs above — do not
guess provider-specific signatures.

For frameworks without a wrapper, decorate your own functions with `@trace()`. Nesting follows the
**call stack**: a decorated function becomes a child step only when it is called from *inside* another
decorated function — calling two decorated functions side-by-side from an undecorated parent yields two
separate (sibling) root traces, not one nested trace.

```python
from openlayer.lib import trace
from openlayer.lib.tracing import log_context, log_question   # explicit logging (NOT re-exported from openlayer.lib)

@trace()                                              # child step (called inside answer → nested)
def retrieve(question: str) -> list[str]:
    return vector_search(question)

@trace()                                              # root step
def answer(question: str) -> str:
    context = retrieve(question)                      # nested child of answer
    log_question(question); log_context(context)      # populate the question/context columns
    return llm(question, context)
```

#### Every parameter of a traced function becomes a column — keep them serializable

`@trace()` reflects on the decorated function's **declared parameters** and captures each argument as
an input variable. Those names are written into the row's `inputVariableNames`, but the values are
JSON-serialized — and anything that doesn't survive `JSON.stringify` / `json.dumps` (a callback, a
client handle, a DB session, a file object) is dropped from the payload while its **name stays in the
config**. The row then arrives one column short of what it declared:

```
400 There is one issue with the row/config streamed: 1. Not all input variables specified in
`inputVariableNames` are in the dataset.
```

Fix it by changing the signature, not by removing the trace — pass plain data and derive the
non-serializable thing inside the function body:

```ts
// ✗ measureTime is declared, captured, then silently dropped on serialization
const processQuery = trace(async (messages, model, measureTime: (l: string) => void) => { … })

// ✓ every captured parameter is serializable data
const processQuery = trace(async (messages, model, apiStart: number) => {
  const measureTime = (label: string) => console.log(label, Date.now() - apiStart)
  …
})
```

The same applies in Python: a traced function taking `db_session`, `client`, or an `on_progress`
callback will declare a column it can't fill. If a non-serializable argument genuinely has to stay in
the signature, wrap the traced work in an inner function that takes only data and decorate that one.

`context_kwarg`/`question_kwarg` are an alternative to `log_context`/`log_question`, but they read from
the decorated function's **own declared parameters** — `@trace(context_kwarg="context")` errors with
`Context kwarg 'context' not found in inputs` unless `context` is a parameter of that function. When the
step *computes* its context internally (as above), call `log_context()`/`log_question()` instead.

### 4. Run once, then verify a trace lands BEFORE adding more

Execute one real request, then confirm the trace appears (Data page in the app, or
`client.inference_pipelines.rows.list(...)` / MCP `list_inference_pipelines`). Do not add ten spans
before confirming the first one publishes — most failures are "configured but nothing arrives."

### 5. Enrich (only what's relevant — infer from code, ask when unclear)

| If the code has…                          | Add                          | How | Docs |
| ----------------------------------------- | ---------------------------- | --- | ---- |
| Conversation history / chat endpoints     | user/session context         | `set_user_session_context(user_id=…, session_id=…)` → lands as `openlayer_user_id` / `openlayer_session_id` | https://docs.openlayer.com/monitoring/sessions-and-users.md |
| Retrieval / RAG                           | context (+ question)         | `@trace(context_kwarg="…", question_kwarg="…")` on the **root** fn — they resolve from its **input args** (NOT `update_current_trace`) | https://docs.openlayer.com/monitoring/context.md |
| Useful request attributes                 | custom columns               | `update_current_trace(field=value)` → first-class row column; `update_current_step(metadata={…})` for step-level metadata (see the `promote` caveat below) | https://docs.openlayer.com/monitoring/metadata.md |
| Ground truth arriving later               | update rows after the fact   | read the published row's `openlayer_inference_id`, then `inference_pipelines.rows.update(inference_id="…", …)` (details + trace-time id below) | https://docs.openlayer.com/monitoring/updating-data.md |

`set_user_session_context`, `update_current_trace`, `update_current_step`, `trace`, `trace_async`,
`trace_openai` are all importable from `openlayer.lib`. **Context/question are driven by the
`context_kwarg`/`question_kwarg` decorator args (read from the root function's inputs), not by
`update_current_trace`** — setting them via `update_current_trace` won't populate the row's
`context`/`_question` columns. Custom row columns come from keyword args to
`update_current_trace(field=value)`. To later update a row (e.g. add ground truth), correlate it by its
inference id: simplest is to read the published row's server-assigned `openlayer_inference_id` and pass it
to `rows.update(inference_id="…")`. If you instead want to choose the id at trace time, only the exact
camelCase `update_current_trace(inferenceId="…")` works — snake_case `inference_id` silently becomes an
ordinary column and the row still publishes under a server id. `@trace(promote=[...])` only promotes the decorated fn's input args
(or keys of a dict return) and errors on a computed scalar, so it isn't a general custom-column mechanism.
For local dev without publishing, set `OPENLAYER_DISABLE_PUBLISH=true`.
Offline buffering is available for unreliable networks (see the tracing docs).

### 6. Point the user to next steps

Tests run on the live traces — to add quality checks, see the tests docs
(https://docs.openlayer.com/tests/overview.md) and guardrails docs
(https://docs.openlayer.com/guardrails/overview.md).

## Common Mistakes

| Mistake | Problem | Fix |
| ------- | ------- | --- |
| `OPENLAYER_INFERENCE_PIPELINE_ID` not set | Traces created but never published — nothing appears | Set the pipeline id env var (or pass `inference_pipeline_id` to `@trace`/`configure`) |
| Wrapping the wrong client instance | The calls that run aren't traced | Wrap the exact client object your request path uses |
| `@trace` on a function that also uses a wrapped client, expecting one to replace the other | Double-counted or confusing spans | Wrapper traces the LLM call; `@trace` traces your function — use both intentionally, not redundantly |
| Hardcoding the API key in code | Leak / fails in CI | Use `OPENLAYER_API_KEY` env var; never paste keys into chat |
| Using sync `trace_openai` on an `AsyncOpenAI` client (or vice-versa) | Calls not traced / errors | Match async: `trace_async_openai` with `AsyncOpenAI` and `@trace_async()` |
| Adding lots of instrumentation before verifying | Hard to debug why nothing lands | Verify one trace publishes first, then enrich |
| Guessing provider wrapper names/signatures from memory | Wrong import, runtime error | Fetch the current snippet from the instrument / alternative-integrations docs |
| Assuming TS auto-publishes without the pipeline env var | Silent no-op | TS publishes only when `OPENLAYER_INFERENCE_PIPELINE_ID` is set; `OPENLAYER_DISABLE_PUBLISH=true` disables |
| A traced function takes a callback, client, or session as a parameter | 400 `Not all input variables specified in inputVariableNames are in the dataset` — the name is declared, the value is dropped on serialization | Pass plain data and build the non-serializable value inside the function (see "keep them serializable" above) |
| `OPENLAYER_BASE_URL` set without the `/v1` suffix | 404s on every publish, or traces that silently never land | The SDK's base URL is the full API root and **includes** `/v1` — unlike the CLI profile URL, which omits it (see `references/cli.md`) |
| C# trace never shows up in a short-lived app (console, function, test) | Traces publish in the background when the root step ends; the process exits first | `await Tracer.FlushAsync()` before exit |
| C# child steps appear as separate traces | `Tracer.StartStep` was called inside an `async` helper that returned the step; the active step does not flow back to the caller | Start the step in the method that does the work (`using var step = Tracer.StartStep(...)`) or wrap the work in `Tracer.TraceAsync(...)` |
| OTel exporter left on gRPC (.NET OTLP exporter and Java SDK autoconfigure default to `grpc`) | No traces arrive — Openlayer's endpoint speaks OTLP over HTTP (protobuf), not gRPC | Set `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`; in Go use `otlptracehttp`, not `otlptracegrpc` |
| Signal-specific endpoint (`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, .NET `Endpoint` set in code) given the base URL | Traces never land — these settings are used as-is, without `/v1/traces` appended | Use the full `https://api.openlayer.com/v1/otel/v1/traces`; the generic `OTEL_EXPORTER_OTLP_ENDPOINT` takes `https://api.openlayer.com/v1/otel` |
| OTLP headers with only `Authorization` | 400 `You must specify the pipeline ID in the x-bt-parent header` — nothing lands | `OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer <key>, x-bt-parent=pipeline_id:<pipeline id>"`; the pipeline must be an LLM pipeline |
