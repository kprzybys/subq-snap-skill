# Changelog

## 0.3.0 — 2026-12-04
- Repository renamed `subq-skills` → `subq-snap-skill` (marketplace `subq-snap-skill`; the plugin is still `subq`).
- Model `subq-snap-preview` → `subq-snap-1.3`. The preview, 1.1 and 1.2 IDs are retired and routed to 1.3 with the
  old limits; the skill says to pin the version (alias `subq-snap-latest` moves) and retest thresholds on upgrade.
- Snap 1.3 facts: up to 16 images (66 to ~1,600 tokens each), 256 questions, 10,000 options per choice; text input
  $0.04 and image input $0.08 per 1M tokens; per-organisation rate limits; 429 covers both org limit and busy
  model, 529 = overloaded, no `Retry-After`; Decisions data deleted within 60 days.
- `subq-preview` (early access) replaced by SubQ Savant 1.4 (public preview), described as out of scope.
- `references/snap-vs-jev.md`: Jev 1.14 (images, `box` questions, 262k long-context header), current prices and
  retry rules; October benchmarks marked as measured on older versions.
- Example client defaults to `subq-snap-1.3`; new test for 529 (19 tests).
- `scripts/check_docs.py`: Authentication page removed (404, keys now in Quickstart); Quickstart, Make a decision,
  Documents and images, Rate limits, Release notes and TypeSafe errors added; snapshot refreshed.
- Docs-freshness workflow: the check step now runs under `bash -eo pipefail`. Before, `| tee` swallowed the exit
  code, so changed docs since November never failed the job or opened an issue.
- Evals: code-output graders require the pinned `subq-snap-1.3` (jev-to-snap also accepts the alias); price
  grader $0.04; Jev context fact includes the 262k long-context header.
- `check_docs.py` exits 2 (job fails, no issue) when pages only failed to fetch; 1 (issue) when a page changed.

## 0.2.0 — 2026-10-14
- Example client is now a command: `snap_client.py request.json` (or `-` for stdin) sends one decision and prints
  the response JSON with `latency_ms`; `--demo` sends the built-in request; exit codes 0 / 1 (API or network) /
  2 (bad request file). The skill tells the agent to run it for one-off requests instead of writing glue code.
  Six new tests (18 in total).
- Skill: the Snap vs Jev table and benchmarks moved to `references/snap-vs-jev.md`, read only before a migration
  or a model choice (about 300 fewer words loaded on every use).
- Skill: Jev limits follow the reworded TypeSafe models page (per-request and per-question context, no separate
  limit on the number of questions); docs snapshot refreshed.
- Evals: new cases `photo-damage-no-host` (no host name in the prompt, images, 400/422 handling) and
  `quick-live-test` (bundled client behind the key wrapper); `jev-to-snap` facts checked by regex graders instead
  of one long llm rubric. Runs 1–7 with notes in `evals/history/LOG.md`.

## 0.1.1 — 2026-10-14
- Example client: no redirects (urllib forwarded the key to the redirect target), retries also on dropped
  connections, `attempts` validated, injectable I/O, 12 unit tests.
- Skill: question independence no longer stated as a SubQ-documented fact; SWE-bench figure 87.5%; note on redirects.
- Evals: `no-literal-key` grader catches any literal bearer token; run history in `evals/history/`.

## 0.1.0 — 2026-10-14
- First version: skill `subq`, example client, three eval cases.
