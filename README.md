# Document Understanding Agent

A portfolio-grade agentic AI project: grounded question answering and structured
extraction over business documents (contracts, invoices, statements of work,
SLAs, policies), with **RAG, tool calling, structured outputs, a 50-case
evaluation gate, failure handling, tracing, and latency/cost tracking**.

It runs **fully offline with the Python standard library** — no API key, no
`pip install`, no paid credits. An optional OpenAI-compatible LLM can be
enabled for grounded answer rewriting, with automatic fallback to the offline
extractive answer if the LLM fails or fails grounding validation.

## Why this project

Enterprise AI roles ask for more than a chatbot demo. They ask: *Can you build
an agent that uses tools, returns structured data, cites evidence, refuses when
evidence is missing, survives prompt injection, and proves quality with evals?*
This project is built to answer exactly that, end to end.

## Features

- **Hybrid RAG retrieval** — BM25 + vector cosine search over overlapping
  document chunks, with per-chunk scores and exact-quote citations.
- **Tool calling** — OpenAI-style function schemas for five tools:
  `search_documents`, `extract_fields`, `calculate` (AST-whitelisted, no
  `eval`), `date_difference`, and `validate_grounding`.
- **Structured outputs** — every response is schema-validated JSON:
  `answer`, `confidence`, `citations`, `extracted_fields`, `tool_calls`,
  `trace_id`, `metrics`, `warnings`, `refused`.
- **Structured extraction** — named fields (invoice number/total/due date,
  liability cap, payment terms, go-live date, SLA targets, leave policy, …)
  with source quotes for every value.
- **50 evaluation cases** — 32 grounded QA, 8 extraction, 5 tool-use,
  3 refusal, 2 adversarial/prompt-injection. The eval runner is a regression
  gate (default threshold 90%) with per-category results, latency percentiles,
  and cost totals.
- **Failure handling** — weak-search retry with a broader query, LLM
  timeout/retry/fallback, invalid tool arguments, empty documents, and
  evidence-based refusal instead of hallucination.
- **Guardrails** — document text is treated as untrusted data (prompt-injection
  lines inside documents are flagged, never followed), secret-extraction
  requests are refused, personal attributes absent from evidence are refused,
  and numbers in answers are checked against the cited evidence.
- **Tracing + cost/latency tracking** — JSONL traces with named spans
  (plan → tool calls → compose → LLM), per-tool latency, estimated input/output
  tokens, and estimated USD cost from configurable per-1M-token rates.
  Emails, phone numbers, and secret-looking values are redacted in traces.
- **Web UI + REST API + CLI + Docker** — ask questions, add documents, run the
  eval suite from the browser, and inspect citations/tool calls/metrics.
- **Optional LLM** — any OpenAI-compatible endpoint (OpenAI, Azure gateway,
  OpenRouter, Groq, local vLLM/Ollama). The LLM only rewrites the grounded
  answer, must return JSON, and is rejected if grounding validation fails.

## Architecture

```mermaid
flowchart LR
    Q[Question] --> P[Planner / intent classifier]
    P -->|QA| S[search_documents<br/>BM25 + vector]
    P -->|Extract| E[extract_fields]
    P -->|Math| C[calculate]
    P -->|Dates| D[date_difference]
    S --> R{Evidence<br/>strong enough?}
    R -->|Weak| S2[Broader retry]
    S2 --> R
    R -->|No| REF[Refuse with reason]
    R -->|Yes| A[Compose grounded answer<br/>+ citations]
    A --> L{LLM configured?}
    L -->|Yes| LLM[Grounded LLM rewrite<br/>JSON only]
    L -->|No / failure| V[validate_grounding]
    LLM --> V
    E --> V
    C --> V
    D --> V
    V --> OUT[Structured JSON response]
    P -.-> T[(JSONL traces<br/>spans · latency · tokens · cost)]
    S -.-> T
    A -.-> T
```

## Quick start

Requires Python 3.10+.

```bash
# 1. Run the evaluation gate (50 cases)
python -m app.cli eval

# 2. Ask a grounded question
python -m app.cli ask "What is the liability cap and termination notice in the agreement?"

# 3. Extract structured fields
python -m app.cli extract invoice-1042 invoice_number,invoice_total,due_date

# 4. Start the web UI + API
python -m app.cli serve --port 8000
# open http://127.0.0.1:8000
```

Windows: use `python` or `py` the same way from the project folder.

Docker:

```bash
docker compose up --build
# open http://127.0.0.1:8000
```

## API

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/health` | GET | Status, document/chunk counts, LLM configured? |
| `/api/documents` | GET | List indexed documents |
| `/api/documents` | POST | Add/index a document `{document_id, title, text}` |
| `/api/ask` | POST | `{question, document_id?, fields?}` → structured agent response |
| `/api/tools` | GET | Tool schemas (function-calling shape) |
| `/api/traces` | GET | Latest 20 traces |
| `/api/evals/run` | POST | Run the 50-case eval gate |

Example response (trimmed):

```json
{
  "answer": "The Provider's total liability cap under this agreement is INR 5,000,000.",
  "confidence": 0.94,
  "citations": [{
    "document_id": "master-services-agreement",
    "chunk_id": "master-services-agreement#1",
    "quote": "The Provider's total liability cap under this agreement is INR 5,000,000.",
    "score": 0.82
  }],
  "tool_calls": [
    {"name": "search_documents", "status": "ok", "latency_ms": 0.46},
    {"name": "validate_grounding", "status": "ok", "latency_ms": 0.13}
  ],
  "trace_id": "4c35ffa465c44378",
  "metrics": {"mode": "offline-extractive", "latency_ms": 3.0,
              "estimated_input_tokens": 17, "estimated_output_tokens": 39,
              "estimated_cost_usd": 0.0},
  "warnings": [],
  "refused": false
}
```

## Evaluation

```bash
python -m app.cli eval            # writes reports/eval-report.json + .md
python -m unittest discover -s tests -v
```

Latest verified run on the bundled synthetic documents: **50/50 cases passed**,
average latency under 1 ms per case in offline mode, $0 cost. See
`reports/eval-report.md` after running the eval. The suite is a regression
gate: if a prompt, retrieval, or tool change drops the pass rate below 90%,
the command exits non-zero — the same idea as a CI release gate for agent
changes.

Failure modes the evals caught during development (and the fixes shipped):
heading text merging into evidence sentences, single-digit tokens
(“Severity **2**”) being dropped, field-label sentences losing tie-breaks to
generic sentences, and a nearby-fact answer instead of refusal for a personal
attribute absent from the documents. Details in `INTERVIEW_NOTES.md`.

## Optional LLM + cost tracking

Copy `.env.example` values into your environment:

```bash
export LLM_API_KEY="your-key"                 # never commit this
export LLM_BASE_URL="https://api.openai.com/v1"
export LLM_MODEL="gpt-4o-mini"
export INPUT_COST_PER_1M_USD="0.15"           # your provider's real rates
export OUTPUT_COST_PER_1M_USD="0.60"
python -m app.cli serve --port 8000
```

With a key set, answers are rewritten by the LLM from retrieved evidence only,
returned as JSON, grounding-checked, and costed from estimated tokens × your
rates. Without a key, everything still works offline at $0.

PDF ingestion is optional: `pip install pypdf`, then drop PDFs into
`data/documents/`. Text/Markdown/JSON/CSV need nothing extra.

## Project structure

```text
app/
  agent.py       Planner + tool loop, guardrails, grounded composition
  retrieval.py   Chunking, BM25 + vector hybrid search, PDF/text ingestion
  tools.py       Tool schemas + implementations (search/extract/calc/dates/validate)
  llm.py         Optional OpenAI-compatible client with retries + fallback
  tracing.py     JSONL spans, latency, token + cost accounting, redaction
  evals.py       50-case runner, regression gate, JSON/Markdown reports
  server.py      Stdlib HTTP server: web UI + REST API
  cli.py         ask / extract / documents / eval / serve
  models.py      Structured response types + schema validator
  text_utils.py  Tokenisation, stemming, hashing embeddings, redaction
data/documents/  6 synthetic business documents (MSA, invoice, SOW, SLA, policies)
evals/cases.jsonl  50 golden / refusal / adversarial cases
tests/           Unit tests incl. injection, refusal, cost formula, eval gate
static/          Web UI
reports/         Generated eval reports
traces/          Generated JSONL traces (git-ignored)
```

## Honest limitations

- Demo documents are synthetic; the 50/50 score proves the pipeline and
  regression gate on this corpus, not general document QA accuracy.
- Offline embeddings are deterministic hashing embeddings so the project runs
  with zero keys/dependencies. The embedder interface is isolated
  (`HashingEmbedder`) so a real embedding model can replace it without touching
  retrieval or agent code.
- Default answers are extractive (exact evidence sentences). That is a
  deliberate grounding choice; the optional LLM path adds fluent rewriting
  behind the same grounding check.
- Extraction patterns cover the bundled document types; new document types add
  patterns in `FIELD_PATTERNS` or use the LLM path.

## Resume / interview material

- `RESUME_BULLETS.md` — copy-ready bullets mapped to AI Engineer job language.
- `INTERVIEW_NOTES.md` — architecture walkthrough, failure modes, trade-offs,
  and “what I would do next in production” answers.
