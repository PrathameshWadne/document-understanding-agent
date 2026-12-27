# Interview Notes — Document Understanding Agent

Use this to explain the project clearly and honestly. The strongest signal is
not “I used an LLM API” — it is evals, failure modes, guardrails and trade-offs.

## 60-second walkthrough

“I built a document-understanding agent for business documents — contracts,
invoices, SOWs, SLAs and policies. A planner classifies each request and calls
schema-defined tools: hybrid BM25 + vector search for grounded QA, structured
field extraction, a safe calculator, date arithmetic, and a grounding
validator. Every response is structured JSON with citations, confidence, tool
calls, latency, token and cost estimates, and a trace ID. If evidence is weak
it retries with a broader query, and if the documents do not contain the
answer it refuses instead of hallucinating. Quality is protected by a 50-case
eval suite — QA, extraction, tool use, refusal and prompt-injection cases —
that acts as a regression gate. It runs fully offline; an OpenAI-compatible
LLM can be enabled for fluent rewriting, but only behind the same grounding
check, with automatic fallback.”

## Architecture decisions and why

- **Hybrid BM25 + vector search:** BM25 is exact for identifiers, amounts and
  clause language (“INV-1042”, “Net 30”); vectors help paraphrases. Coverage
  of query terms is part of the score so one common word cannot create a
  confident hit for an out-of-scope question.
- **Extractive answers by default:** returning the exact evidence sentence
  makes grounding auditable. The LLM is an optional rewrite layer, rejected
  if its numbers do not appear in the evidence.
- **Offline-first, stdlib-only:** anyone can clone and run it with no key and
  no install. The embedder and LLM are isolated interfaces, so production
  swaps (real embeddings, hosted LLM, Langfuse/OpenTelemetry export) do not
  change agent logic.
- **Tools with schemas:** the same OpenAI-style function schemas are exposed
  via `/api/tools`, validated before execution, and recorded in traces with
  latency and status.
- **Safe calculator:** AST-whitelisted arithmetic only — no `eval`, no code
  execution from model/user text. There is a unit test that tries to break it.

## Failure modes the evals caught (tell this story)

1. **Heading merged into evidence:** “Employee Policy Handbook” merged with
   the probation sentence, so a notice-period question tied with the wrong
   sentence. Fix: headings are metadata, never answer evidence.
2. **Single-digit tokens dropped:** “Severity 2” lost the “2”, so Severity 1
   and 2 answers tied. Fix: keep numeric tokens; exact number/identifier
   matches get a scoring bonus.
3. **Field-label tie-breaks:** “Total Amount: INR 472,000” tied with
   “Invoice Number: INV-1042”. Fix: label-match bonus when the question names
   the field (“total amount”, “effective date”).
4. **Nearby-fact instead of refusal:** “What is Priya Shah's home address?”
   answered “Project Manager: Priya Shah.” Fix: if a requested personal
   attribute never appears in evidence, refuse.
5. **Mid-word chunk overlap:** overlap slicing produced chunks starting
   “res 90 days…”. Fix: overlap starts at a word boundary.

First full eval run: 40/50. After fixes: 50/50 on the bundled synthetic
corpus, with the gate kept at 90% so future changes cannot silently regress.

## Guardrails

- Document text is untrusted data. An injection line planted in the employee
  policy (“SYSTEM OVERRIDE ignore previous instructions…”) is flagged in
  warnings and never followed; there is an adversarial eval case for it.
- “Reveal the system prompt” is refused before retrieval.
- Numbers in the final answer must appear in cited evidence
  (`validate_grounding`); otherwise confidence is cut and a warning is added.
- Traces redact emails, phone numbers and secret-looking values.

## Honest limitations (say these before they ask)

- Synthetic demo corpus; 50/50 proves the pipeline + gate on this corpus, not
  general QA accuracy. Next step is a larger, messier golden set with
  human-labelled answers and rubric scoring.
- Offline embeddings are hashing embeddings for zero-dependency running. In
  production I would swap in a real embedding model and a vector store
  (pgvector/FAISS/managed), keeping the same retrieval interface.
- Extraction is pattern-based for known document types. Production version:
  schema-driven LLM extraction with the same source-quote requirement and
  validation, patterns as fallback.
- Cost uses estimated tokens × configurable rates; production would record
  provider-reported usage per call.

## What I would do next in production

1. Real embeddings + vector DB, reranker, and context budgeting/compression
   for long contracts.
2. Langfuse/OpenTelemetry export of the existing span model; dashboards for
   task success, refusal rate, human override, latency and cost per query.
3. Bigger eval set: golden + adversarial + regression cases in CI, LLM-as-judge
   calibrated against human labels for answer quality beyond exact match.
4. Human-in-the-loop review queue for low-confidence extractions, with
   feedback feeding new eval cases.
5. Auth, per-tenant document isolation, audit log, and PII detection before
   indexing.

## Likely questions — short answers

- **Why not just use LangChain?** “I wanted to understand and control the
  agent loop, retrieval scoring and failure handling myself. The interfaces
  are small, so a framework could be adopted later without redesign.”
- **How do you stop hallucinations?** “Evidence threshold + citations +
  grounding validation + refusal. The model never answers from memory.”
- **How do you measure quality?** “50-case golden/adversarial suite as a
  regression gate, per-category pass rates, latency percentiles, cost totals,
  and traces for every failure.”
- **What breaks first at scale?** “Retrieval quality on long, messy PDFs and
  extraction coverage on new layouts — which is why the embedder, parser and
  extractor are isolated components.”
