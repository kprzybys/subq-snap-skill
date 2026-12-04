# SubQ Snap vs TypeSafe Jev

Snap and Jev speak the same `POST /v1/systemone` contract: `model`, `state`,
named `questions` of type noul / choice / score with `instructions` and
`criteria`. For text and those three types, moving between them is a change of
URL, model ID and key variable, plus the differences below. Images and Jev's
`box` question type use different request shapes. Facts marked *docs* are from
the vendors' documentation (checked December 2026); facts marked *measured*
come from the author's benchmarks (October 2026, on the older Snap Preview and
Jev 1.13, single runs, public datasets; code and numbers at
https://github.com/kprzybys/snap-vs-jev-swe). Re-measure before relying on them
for the current versions.

| | SubQ Snap | TypeSafe Jev |
| --- | --- | --- |
| Endpoint | `https://api.subq.ai/v1/systemone` | `https://api.typesafe.ai/v1/systemone` |
| Model ID | `subq-snap-1.3` (alias `subq-snap-latest`) | `jev-1.14.0` (alias `jev-latest`) |
| Key variable | `SUBQ_API_KEY` | `TYPESAFE_API_KEY` |
| Context (*docs*) | 384K tokens per request | 64k per request (state plus all questions); 32k per question (state plus any one question); both 262k with the `TypeSafe-Danger-Zone-Long-Context: true` header |
| Questions per request (*docs*) | 1–256 | no separate limit; the request must fit both context limits |
| Question types (*docs*) | noul, choice (2–10,000 options), score | noul, choice, score; `box` on Jev 1.14 |
| Images (*docs*) | up to 16, top-level `images` with `mediaType` and `base64` | PNG/JPEG as assets inside the request, with the `TypeSafe-Danger-Zone-Images: true` header |
| Price (*docs*) | $0.04 / 1M text input tokens, $0.08 / 1M image input tokens, output free | $0.042 / 1M input tokens, output free |
| Error body (*docs*) | `{"detail": {"error_type", "message"}}` | HTTP status with a JSON body; 413 above 32 MiB |
| Retry (*docs*) | 429, 5xx (503, 529); no `Retry-After` | 429, 529; honour `retry-after` when present |
| Median latency (*measured*, 8,631 short cases) | 453 ms | 255 ms |
| Accuracy (*measured*) | a few points higher on most classification sets; biggest edge where one request must read a lot (SWE-bench file localisation with 10 whole files, ~71k tokens: 87.5%) | could not take that input under the default 64k/32k limits used in October; the 262k long-context header was not tested |

Rules of thumb from those measurements: pick Snap when accuracy or long
context matters (Jev's 262k long-context mode is untested here); pick Jev when
latency or cost per call matters. Both
vendors have shipped new versions since those runs. Thresholds
tuned for one model do not transfer to the other; recalibrate on your data.
TypeSafe's own skill (`typesafe-ai`) and docs (https://docs.typesafe.ai/llms.txt)
cover Jev; this skill covers SubQ.
