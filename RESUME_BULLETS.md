# Resume Bullets — Document Understanding Agent

Use these as-is or shorten to fit one page. Every claim below is implemented
and tested in this repository; do not add production/users/revenue claims.

## Project title line

**Document Understanding Agent** — Agentic RAG over contracts, invoices, SOWs,
SLAs and policies · Python · BM25 + vector retrieval · Tool calling · Evals ·
Tracing · Docker

## Bullets (pick 4–5)

- Built an agentic document-understanding system that answers grounded
  questions and extracts structured fields from contracts, invoices, SOWs,
  SLAs and policies, returning schema-validated JSON with exact-quote
  citations, confidence, tool calls and a trace ID for every answer.
- Implemented hybrid retrieval (BM25 + vector cosine over overlapping chunks)
  with weak-search retry, evidence thresholds and refusal when documents do
  not contain the answer, instead of hallucinating.
- Designed a tool-calling agent loop with five schema-defined tools —
  document search, structured field extraction, a safe AST-whitelisted
  calculator, date arithmetic, and grounding validation that checks numbers
  in answers against cited evidence.
- Created a 50-case evaluation suite (grounded QA, extraction, tool use,
  refusal, prompt-injection/adversarial) used as a regression gate with
  per-category pass rates, latency percentiles and cost totals; latest run
  50/50 on the bundled corpus.
- Added observability with JSONL tracing (named spans per plan/tool/compose
  step), per-tool latency, estimated token usage and configurable USD cost
  tracking, plus PII/secret redaction in trace records.
- Hardened the agent against prompt injection inside documents, secret
  extraction requests and unsupported personal-attribute questions; document
  text is treated as untrusted data, never as instructions.
- Shipped a web UI, REST API, CLI and Docker setup using only the Python
  standard library for the offline path, with an optional OpenAI-compatible
  LLM rewrite layer (bounded retries, JSON-only output, grounding check,
  automatic extractive fallback).

## Skills line

Python, RAG, hybrid search (BM25 + embeddings), LLM tool/function calling,
structured outputs / JSON schema validation, agent evaluation (golden
datasets, regression gates), prompt-injection defence, tracing/observability,
latency & cost tracking, REST APIs, Docker, unit testing.

## GitHub description (one line)

Agentic document-understanding system: hybrid RAG, tool calling, structured
extraction, 50-case eval gate, guardrails, tracing and cost/latency tracking —
runs offline, optional OpenAI-compatible LLM.
