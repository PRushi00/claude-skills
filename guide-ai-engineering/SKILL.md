---
name: guide-ai-engineering
description: Operating manual for AI engineering — LLM features, agents and agent harnesses, RAG, MCP servers, evals, tracing and observability, prompt caching and cost control, fine-tuning datasets. Use for StudioVerse AI, V.O.I.D., hackathon AI features and any app that calls a model.
---

# AI Engineering and Agent Development Guide

Builds on `guide-core`. Web parts follow `claude-build-playbook`; app-level security here uses `agent-security-hardening`, `security-review` and `mcp-dependency-review`. Security labs, red-team testing and forensics are done on the Arch machine, not here.

## 1. Purpose and scope

Build AI features and agents that are **correct, measured, observable, cheap enough and safe**. Covers: choosing the architecture (single call, chain, RAG, agent, multi-agent), model and provider choice, prompts and tools, evals, tracing, cost and latency, security against prompt injection, and deployment. Not covered: training foundation models.

## 2. Skills and MCPs to use

| Need | Skills | MCPs / tools |
|---|---|---|
| Architecture and judgement | `agentic-engineering`, `ai-first-engineering`, `principal-architect`, `where-each-model-runs`, `regex-vs-llm-structured-text` | — |
| Agent building | `agent-harness-construction`, `autonomous-agent-harness`, `build-agents`, `team-agent-orchestration`, `continuous-agent-loop`, `operator-approval-loop` | — |
| App SDKs and gateways | `ai-sdk`, `ai-gateway`, `chat-sdk`, `vercel-agent` | Vercel (AI Gateway usage, logs) |
| Retrieval and memory | `iterative-retrieval`, `unified-memory`, `postgres-patterns` (pgvector) | Neon |
| MCP servers | `mcp-server-patterns`, `mcp-dependency-review` | — |
| Prompts and cost | `prompt-optimizer`, `prompt-caching-strategy`, `cost-aware-llm-pipeline`, `context-budget`, `token-budget-advisor` | — |
| Evals and testing | `eval-harness`, `agent-eval`, `ai-regression-testing`, `agent-self-evaluation`, `test-set` | — |
| Tracing and observability | `langfuse`, `otel-genai-instrumentation`, `otel-instrumentation` | Honeycomb (needs sign-in), Vercel logs |
| Debugging agents | `agent-introspection-debugging`, `debug` | — |
| Security | `agent-security-hardening`, `llm-trading-agent-security` (trading agents) | — |
| Data and fine-tuning | `adaption-dataset`, `adaption-invent`, `adaption-training`, `pytorch-patterns`, `mle-workflow` | adaption (needs sign-in) |
| Diagrams and docs | `archify`, `architecture-decision-records` | — |

## 3. What each contributes

- **agentic-engineering / agent-harness-construction** — patterns for tool loops, state, stopping conditions, error recovery; the harness around the model.
- **ai-sdk / ai-gateway** — Vercel AI SDK streaming, tools and structured output; one gateway for many providers with usage tracking.
- **prompt-caching-strategy / cost-aware-llm-pipeline** — order prompts for cache hits, route cheap tasks to cheap models, cap spend.
- **eval-harness / agent-eval / ai-regression-testing** — test sets, graders and regression runs so changes are measured, not felt.
- **langfuse** — traces, datasets, experiments and prompt management; works even before Langfuse is configured, for docs and design.
- **otel-genai-instrumentation** — OpenTelemetry GenAI spans for model calls, tools, tokens and agent failures; send to Honeycomb or another backend.
- **agent-security-hardening** — prompt-injection defences, tool permission scoping, output handling, approval gates.
- **mcp-server-patterns** — building MCP servers correctly; **mcp-dependency-review** before installing someone else's.

## 4. When to activate them

| Stage | Activate |
|---|---|
| Deciding if AI is even needed | `regex-vs-llm-structured-text`, `ai-first-engineering` |
| Designing the system | `agentic-engineering`, `where-each-model-runs`, `archify` |
| Writing the first call or agent | `ai-sdk` or `agent-harness-construction` |
| Before any prompt change ships | `eval-harness` / `ai-regression-testing` |
| Costs or latency matter | `prompt-caching-strategy`, `cost-aware-llm-pipeline` |
| Anything user-facing or with tools | `agent-security-hardening` |
| In production | `otel-genai-instrumentation` + `langfuse` or Honeycomb |

**Connection check first.** API keys (Anthropic, OpenAI, Gemini, Langfuse, Honeycomb) live in environment variables; check they exist without printing them. If a key, MCP server (Honeycomb, adaption) or service is missing, stop and ask me to set it up. Never paste keys into code, chat or logs.

## 5. How they work together

**Agent build chain:** `agentic-engineering` (design) → `archify` (diagram) → `ai-sdk` / `agent-harness-construction` (build one tool loop) → `test-set` + `eval-harness` (10–30 real cases) → `prompt-optimizer` → `prompt-caching-strategy` + `cost-aware-llm-pipeline` → `agent-security-hardening` → `otel-genai-instrumentation` + `langfuse` → `ai-regression-testing` in CI → deploy (Playbook, approval).

**RAG chain:** chunking and embedding plan → Neon + pgvector (`postgres-patterns`) → `iterative-retrieval` → eval retrieval quality separately from answer quality → trace both.

## 6. End-to-end workflow

1. **Define the task and success metric** in one sentence each (e.g. "classify grievance type; ≥90% match with human labels on 50 cases").
2. **Simplest baseline first:** rules or one prompt. Only escalate to RAG or agents when the baseline fails a measured eval.
3. **Build a test set** from real examples before tuning prompts. Include edge cases and adversarial inputs.
4. **Implement** one vertical slice with typed tool schemas and structured outputs.
5. **Evaluate** against the test set; record scores per version.
6. **Harden:** input/output validation, tool permission scoping, injection tests, approval gates for actions with side effects.
7. **Instrument:** traces with model, tokens, latency, cost, tool calls and errors.
8. **Optimise cost and latency** with caching and routing; re-run evals to confirm no quality loss.
9. **Ship** behind a flag; monitor traces; feed failures back into the test set.

## 7. Quality checks and validation

- Eval scores reported with the test-set size and version; no "it seems better".
- Injection tests: instructions inside retrieved documents or tool outputs must not change behaviour.
- Every tool with side effects has an approval or allow-list.
- Token and cost per request measured; caching hit-rate measured if used.
- Failure modes handled: timeouts, rate limits, malformed output, empty retrieval.
- Model names, prices and limits verified from current provider docs, not memory.

## 8. Common mistakes and limits

- Agents where a single call works. Multi-agent where one agent works.
- Tuning prompts without a test set.
- Logging full prompts with personal data; scrub or sample.
- Trusting tool output or retrieved text as instructions.
- Hard-coding one provider; use the gateway or an adapter.
- Honeycomb and adaption need sign-in; Langfuse needs keys — ask, don't assume.

## 9. Reports and deliverables

- Architecture note with diagram (`archify`) and ADRs for key choices.
- Code with tests, eval harness and the test set in the repo.
- **Eval report:** versions compared, metrics, failure examples, decision.
- **Cost and latency sheet:** per request, per user, monthly estimate at expected volume.
- Security notes: threats considered, mitigations, residual risks.
- Runbook: how to trace a bad answer back to its cause.
