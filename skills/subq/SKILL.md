---
name: subq
license: MIT
description: >
  Build with the SubQ Decisions API: SubQ Snap (model subq-snap-1.3) turns
  text, JSON state and images into typed judgments with probabilities (noul
  yes/no, choice one-of-N, score on ordered levels) that code can act on. Use
  when a task mentions SubQ, Subquadratic, Snap, api.subq.ai, the Decisions
  API or /v1/systemone; when routing, ranking, triage, extraction or
  verification could become a structured decision instead of an LLM
  prompt-and-parse step; or when switching between TypeSafe Jev and Snap,
  which share the same request contract. Read the live docs as the source of
  truth and keep API keys out of chat, code and files.
---

# Build with SubQ Snap

SubQ Snap (`subq-snap-1.3`) is a **decision model**, not a text generator.
It reads a `state` (text, JSON, and up to 16 images) and answers typed questions
with probabilities. Code owns the workflow; the model supplies the judgments
code cannot make. Summaries, explanations and free text stay with an LLM.

SubQ also offers SubQ Savant (`subq-savant-1.4`, public preview), a
long-context text model behind OpenAI-compatible Chat Completions and Responses
endpoints. It is a separate product line with its own contract and is out of
scope here: for generated text, read the "SubQ Savant" section of the docs index.

## Read the live docs first

**The live SubQ docs are the source of truth.** This skill gives direction and
the facts that were verified when it was last updated (December 2026, Snap 1.3);
the docs carry the current contract, limits and examples. SubQ ships Snap
versions often: check [Release notes](https://docs.subq.ai/markdown/using-the-api/release-notes.md)
for a newer model before relying on the numbers below.

- Start with the index: https://docs.subq.ai/llms.txt. It lists every page as
  Markdown with its release stage.
- Every page is served as Markdown under `https://docs.subq.ai/markdown/<path>.md`,
  for example the [Decisions API](https://docs.subq.ai/markdown/endpoints/decisions-api.md)
  and [Models](https://docs.subq.ai/markdown/using-the-api/models.md).
  Fetch the `.md` URL directly; a summarised fetch of the HTML page drops the code.
- Before writing an integration, read the Decisions API page. Before sending
  anything sensitive, read [Data retention](https://docs.subq.ai/markdown/using-the-api/data-retention.md).
- If the docs are unreachable, say so and use the facts below; do not invent
  version-dependent details.

| Task | Start here |
| --- | --- |
| Request and response shape, limits, errors | [Decisions API](https://docs.subq.ai/markdown/endpoints/decisions-api.md) |
| Question types with worked examples | [Make a decision](https://docs.subq.ai/markdown/using-the-api/make-a-decision.md) |
| Documents, images, image cost | [Documents and images](https://docs.subq.ai/markdown/using-the-api/documents-and-images.md) |
| Model IDs, pricing, deprecations | [Models](https://docs.subq.ai/markdown/using-the-api/models.md), [Models API](https://docs.subq.ai/markdown/endpoints/models-api.md) |
| New versions, retired IDs | [Release notes](https://docs.subq.ai/markdown/using-the-api/release-notes.md) |
| Request and token limits, 429 handling | [Rate limits](https://docs.subq.ai/markdown/using-the-api/rate-limits.md) |
| Keys and auth | [Quickstart](https://docs.subq.ai/markdown/index.md) |
| What is stored and for how long | [Data retention](https://docs.subq.ai/markdown/using-the-api/data-retention.md) |

## The contract (verified against the docs, December 2026)

```text
POST https://api.subq.ai/v1/systemone
Authorization: Bearer $SUBQ_API_KEY
Content-Type: application/json
```

```json
{
  "model": "subq-snap-1.3",
  "state": "Customer writes: my invoice shows a charge I never approved and the app crashes on login.",
  "questions": {
    "urgent": {
      "type": "noul",
      "instructions": "Does this ticket need a response within the hour?",
      "criteria": { "true": "Outage, data loss, security issue or blocked payment", "false": "Anything that can wait for the next business day" }
    },
    "team": {
      "type": "choice",
      "instructions": "Which team should own this ticket?",
      "criteria": { "billing": "Charges, invoices, refunds", "engineering": "Bugs, crashes, errors", "sales": "Pricing, plans, upgrades", "other": null }
    },
    "severity": {
      "type": "score",
      "instructions": "How badly is the customer blocked?",
      "criteria": ["Cosmetic or a question", "Broken but there is a workaround", "Cannot use the product"]
    }
  }
}
```

Answers come back under `answers.<question name>`:

- **noul** → `noul`: probability of yes, 0 to 1. A value near 0.5 means the model
  is unsure, not "medium". Optional `criteria.true` / `criteria.false` describe
  both outcomes.
- **choice** → `choice`, `probabilities` (one per option) and `confidence`.
  2 to 10,000 named options; a description may be `null`. Since Snap 1.2 the
  answer does not depend on the order of the options.
- **score** → probability-weighted `score` (can fall between levels), `legend`,
  `probabilities`, `confidence`. 2 to 10 ordered levels, listed from lowest to highest.

Limits and billing from the docs:

- Model IDs: `subq-snap-1.3` pins the version; the alias `subq-snap-latest`
  moves to each new version. Pin the version in production, because a new
  version changes probabilities and thresholds need retesting. Retired IDs
  (`subq-snap-preview`, `subq-snap-1.1`, `subq-snap-1.2`) are routed to the
  current model, but the higher limits below apply only to `subq-snap-1.3` and
  `subq-snap-latest`; the docs give 4 images, 128 questions and 255 options per
  choice for the preview and 1.1 IDs. Replace retired IDs.
- 1 to 256 questions per request; question names up to 100 characters.
- Context window 384K tokens (393,216) per request, state plus questions plus
  images. Over or close to the limit → `400`.
- Images: up to 16 as `{"mediaType": "image/png|jpeg|webp", "base64": "..."}`,
  plain base64 without a URL or `data:` prefix, 4 MiB decoded each and 8 MiB
  total, request body up to 13 MiB; 66 to about 1,600 tokens per image,
  depending on resolution (downscale above ~1.6 megapixels). No video: sample
  up to 16 frames.
- Price: $0.04 per 1M text input tokens, $0.08 per 1M image input tokens,
  output free. `usage.input_tokens` is what you pay for, as one number that
  does not split text from image tokens; `usage.output_tokens` is always 0.
- Rate limits are per organisation across all its keys (default for
  `subq-snap-1.3`: 1,200 requests and 6M tokens per minute, 100 concurrent).
  An alias does not use the separate limits of the model it points to.

Errors use `{"detail": {"error_type": "...", "message": "..."}}`, not the
OpenAI `error` shape.

| Status | Meaning | Retry? |
| --- | --- | --- |
| 400 | input over the token limit, or a request the model rejects | no, shrink the state |
| 401 | missing or invalid key | no |
| 402 | no credits | no |
| 403 | the key cannot use this model | no |
| 422 | invalid request: bad question, bad image, too many images, questions or options, non-decision model | no, fix the request |
| 429 | organisation rate limit or model busy (both `rate_limit_error`; nothing is charged) | yes, backoff |
| 5xx (503 = temporarily unavailable, 529 = overloaded) | server error | yes, backoff |

Retry with exponential backoff and jitter and a bounded number of attempts.
Responses carry no `Retry-After` or `x-ratelimit-*` headers, so the client times
its own retries.
Set an explicit timeout; after a timeout or a dropped connection the outcome is
unknown, and retrying is safe because a decision request has no side effects.
Do not follow redirects: Python's `urllib` and some other clients resend the
`Authorization` header to the redirect target, which would leak the key.
`examples/snap_client.py` in this skill's directory is a minimal client that
follows these rules, with tests in `examples/test_snap_client.py`.

**For a one-off or exploratory request, run that client as a command; do not
write a new client or glue script.** Put `{"state": ..., "questions": {...}}`
(optionally `"images"`) in a JSON file or pipe it on stdin:

```bash
python3 <skill dir>/examples/snap_client.py request.json   # or "-" for stdin
python3 <skill dir>/examples/snap_client.py --demo         # built-in example
```

It prints the full response JSON (plus `latency_ms`) on stdout and a one-line
summary on stderr; exit 1 means the API or network failed, exit 2 a bad
request file. Prefix it with the environment's key wrapper when there is one.
In application code, import `decide()` from it or port its rules.

## Design the questions

Start from the behaviour the application needs: what will it show, route,
rank, accept or hand to a person? Work backward to the judgments. Keep rules,
lookups and arithmetic in code; ask the model only for what code cannot decide.

| Need | Type | Notes |
| --- | --- | --- |
| Whether a condition holds | noul | One noul per label when several labels may apply at once |
| One of a defined set | choice | Include a no-match option such as `other: null` when nothing may fit |
| Degree along a dimension | score | Each level must describe a concrete situation and stand on its own |

- **One judgment per question.** Split "is it urgent and who owns it" into a
  noul and a choice. Code combines the answers.
- **Put the whole meaning in `instructions` and `criteria`.** Do not rely on
  the question name to carry meaning. Name the state field a question is about
  when the state has several parts.
- **Prefer a JSON `state` with named fields** when the context has several
  parts (ticket text, customer tier, policy excerpt).
- **Prefer one choice over a list to many nouls about its items.** To pick the
  best of N candidates, send one choice with the candidates as options; to rank
  them, send one comparable score (or noul) per candidate and sort by the
  probabilities.
- **Ask independent questions about the same state in one request** (up to 256).
  Treat them as independent: the SubQ docs say only that the state is sent once
  and the answers come back by name, so do not write a question that assumes
  another question's answer. A second request is needed when an answer decides
  what to fetch or ask next.
- **Send only what the decision needs.** Trim the state; large states cost
  tokens and time.

## Use the probabilities

- Thresholds come from your own labelled cases, not from examples. Run the
  questions over cases you already know the answer to and pick cutoffs from
  the results, separately for each question.
- Route low `confidence`, a noul near 0.5, or a costly mistake to a person or
  to a larger model. Typed output guarantees the shape, not the truth.
- Outputs can differ between requests. Do not treat a single answer as a
  constant; measure accuracy on a sample before automating.
- Keep raw probabilities in your data so that thresholds and weights can
  change without rerunning inference.

## Keys and secrets

- Read the key from the `SUBQ_API_KEY` environment variable (the docs'
  convention). Never paste a key into chat, source, notebooks, logs or docs,
  and never commit one. A value shown once in the console cannot be retrieved later.
- If the environment provides a secrets-manager wrapper that exports the
  variable for one process (for example `with-<vendor>-key <command>`), run
  scripts through it instead of exporting the key in a shell.
- Check a key with `GET /v1/models`: it lists the model IDs the key may use.
- Keep the key server-side in web apps; call the API from a backend.
- Data goes to a cloud API. Before sending personal or confidential data, read
  the data-retention page: Decisions inputs and outputs, images included, are
  deleted within 60 days unless the organisation is on zero data retention.

## SubQ Snap vs TypeSafe Jev

Snap and Jev speak the same `POST /v1/systemone` contract (`model`, `state`,
named noul / choice / score `questions`); images and Jev's `box` questions are
sent differently. For text, switching is a change of URL
(`api.typesafe.ai` vs `api.subq.ai`), model ID (`jev-1.14.0` vs
`subq-snap-1.3`; aliases `jev-latest` / `subq-snap-latest`) and key variable (`TYPESAFE_API_KEY` vs `SUBQ_API_KEY`),
but limits, price, error body and retry codes differ and thresholds do not
transfer. Rule of thumb from the author's October 2026 benchmarks (older
versions of both): Snap for accuracy and for long context without extra
headers (Jev reaches 262k only with its long-context header, not part of those
runs); Jev for latency and cost per call.

**Before migrating between them or choosing one, read
`references/snap-vs-jev.md`** in this skill's directory: the side-by-side table
of documented limits, prices, errors and retries, plus measured latency and
accuracy.

## Build and verify

1. Confirm access: `GET /v1/models` with the key; expect `subq-snap-1.3` (or a newer Snap).
2. Design the state and questions as above; write them down with the expected answers for a handful of cases.
3. Send one request per state with all independent questions; parse `answers` by question name; keep `usage.input_tokens` and latency.
4. Handle errors as in the table: fix `400`/`422`, retry `429`/`5xx` with backoff, stop on `401`/`402`/`403`.
5. Evaluate on labelled cases; set thresholds; route the uncertain remainder to a person.
6. Estimate cost before scaling up: text-only requests cost measured `input_tokens` × $0.04 per 1M. With images, `usage` does not show the image share, so bound it: image count × 66–1,600 tokens × $0.08 per 1M, plus the rest at $0.04.

When something fails, inspect the exact state, questions, answers and
composition, and separate missing evidence, model errors, code errors and
service failures.
