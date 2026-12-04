---
title: Decisions API
description: Turn text or structured state into typed decisions with probabilities and confidence.
---

Use the Decisions API for fast, structured judgments rather than generated
text. It evaluates a `state` and optional images, then returns typed answers and
probabilities your code can use directly.

```text
POST /v1/systemone
```

For a walkthrough of question types, see
[Make a decision](/using-the-api/make-a-decision/). To generate text, see
[Generate text](/using-the-api/generate-text/).

## Example

```bash title="cURL"
curl --request POST \
  --url https://api.subq.ai/v1/systemone \
  --header "Authorization: Bearer $SUBQ_API_KEY" \
  --header 'Content-Type: application/json' \
  --data @- <<'EOF'
{
  "model": "subq-snap-1.3",
  "state": "Patient with asthma reports a sore throat, fever since yesterday, and shortness of breath walking to the kitchen this morning.",
  "questions": {
    "escalate": {
      "type": "noul",
      "instructions": "Should a nurse see this chat before the patient books anything?",
      "criteria": {
        "true": "Breathing trouble, chest pain, or a flare of a known condition",
        "false": "Stable symptoms the patient can book for themselves"
      }
    },
    "queue": {
      "type": "choice",
      "instructions": "Which team should own this chat?",
      "criteria": {
        "nurse_line": "Needs a nurse to assess symptoms today",
        "primary_care": "Book with the patient's own doctor",
        "pharmacy": "Refill or medication question only",
        "front_desk": null
      }
    },
    "acuity": {
      "type": "score",
      "instructions": "How soon should someone respond?",
      "criteria": [
        "Within a week",
        "Within a day",
        "Within an hour"
      ]
    }
  }
}
EOF
```

```ts title="TypeScript"
const baseURL = "https://api.subq.ai/v1";

// The text to judge.
const state =
  "Patient with asthma reports a sore throat, fever since yesterday, and shortness of breath walking to the kitchen this morning.";

// One question per judgment: a yes/no gate, an owning team, a response time.
const questions = {
  escalate: {
    type: "noul",
    instructions: "Should a nurse see this chat before the patient books anything?",
    criteria: {
      true: "Breathing trouble, chest pain, or a flare of a known condition",
      false: "Stable symptoms the patient can book for themselves",
    },
  },
  queue: {
    type: "choice",
    instructions: "Which team should own this chat?",
    criteria: {
      nurse_line: "Needs a nurse to assess symptoms today",
      primary_care: "Book with the patient's own doctor",
      pharmacy: "Refill or medication question only",
      front_desk: null,
    },
  },
  acuity: {
    type: "score",
    instructions: "How soon should someone respond?",
    criteria: ["Within a week", "Within a day", "Within an hour"],
  },
};

const response = await fetch(`${baseURL}/systemone`, {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.SUBQ_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "subq-snap-1.3",
    state,
    questions,
  }),
});

if (!response.ok) {
  const error = await response.json();
  throw new Error(
    `${response.status} ${error.detail.error_type}: ${error.detail.message}`,
  );
}

const result = await response.json();
const { escalate, queue, acuity } = result.answers;

// Your code decides what happens next. Unsure routing goes to a nurse,
// and so does anything the gate says needs one.
let owner = queue.confidence >= 0.6 ? queue.choice : "nurse_line";
if (escalate.noul >= 0.5) owner = "nurse_line";

const respondWithin = acuity.legend[String(Math.round(acuity.score))];

console.log(`Escalate: ${escalate.noul.toFixed(2)}`);
console.log(
  `Owner:    ${owner} (model picked ${queue.choice}, confidence ${queue.confidence.toFixed(2)})`,
);
console.log(`Respond:  ${respondWithin}`);
```

```py title="Python"
import os

import httpx2  # pip install httpx2

base_url = "https://api.subq.ai/v1"

# The text to judge.
state = (
    "Patient with asthma reports a sore throat, fever since yesterday, and "
    "shortness of breath walking to the kitchen this morning."
)

# One question per judgment: a yes/no gate, an owning team, a response time.
questions = {
    "escalate": {
        "type": "noul",
        "instructions": (
            "Should a nurse see this chat before the patient books anything?"
        ),
        "criteria": {
            "true": (
                "Breathing trouble, chest pain, or a flare of a known condition"
            ),
            "false": "Stable symptoms the patient can book for themselves",
        },
    },
    "queue": {
        "type": "choice",
        "instructions": "Which team should own this chat?",
        "criteria": {
            "nurse_line": "Needs a nurse to assess symptoms today",
            "primary_care": "Book with the patient's own doctor",
            "pharmacy": "Refill or medication question only",
            "front_desk": None,
        },
    },
    "acuity": {
        "type": "score",
        "instructions": "How soon should someone respond?",
        "criteria": ["Within a week", "Within a day", "Within an hour"],
    },
}

response = httpx2.post(
    f"{base_url}/systemone",
    headers={"Authorization": f"Bearer {os.environ['SUBQ_API_KEY']}"},
    json={
        "model": "subq-snap-1.3",
        "state": state,
        "questions": questions,
    },
    timeout=60,
)
result = response.json()
if response.is_error:
    detail = result["detail"]
    raise RuntimeError(
        f"{response.status_code} {detail['error_type']}: {detail['message']}"
    )

answers = result["answers"]
escalate = answers["escalate"]["noul"]
queue = answers["queue"]
acuity = answers["acuity"]

# Your code decides what happens next. Unsure routing goes to a nurse,
# and so does anything the gate says needs one.
owner = queue["choice"] if queue["confidence"] >= 0.6 else "nurse_line"
if escalate >= 0.5:
    owner = "nurse_line"

respond_within = acuity["legend"][str(round(acuity["score"]))]

print(f"Escalate: {escalate:.2f}")
print(
    f"Owner:    {owner} "
    f"(model picked {queue['choice']}, confidence {queue['confidence']:.2f})"
)
print(f"Respond:  {respond_within}")
```

## Request

The JSON body requires:

- `model` — a decision model ID, such as `subq-snap-1.3`. See
  [Models](/using-the-api/models/).
- `state` — the text, object, or array to evaluate. To ask about a document,
  send its text. See
  [Documents and images](/using-the-api/documents-and-images/).
- `questions` — 1–256 named noul, choice, or score questions. Each uses
  `instructions` and type-specific `criteria`, which can contain strings,
  objects, or arrays. Answer keys match the question names, which can be up to
  100 characters.

The request must fit the model's 384K-token (393,216) context window. A request
over the limit, or close to it, fails with `400`.

The question, option, and image limits on this page apply to `subq-snap-1.3`
and `subq-snap-latest`. The retired IDs `subq-snap-1.1` and `subq-snap-preview`
keep the earlier limits: 4 images, 128 questions, and 255 options per choice
question.

Optional:

- `images` — up to 16 images to evaluate alongside `state`. See
  [Images](#images).

### Noul

A noul is a yes/no gate. Its answer is `noul`, the probability of yes from `0`
to `1`. Optional `criteria.true` and `criteria.false` describe both outcomes.

### Choice

A choice selects one named option. Define 2–10,000 options in `criteria`; each
option's description may be `null`. The answer includes `choice`, a probability
for every option, and `confidence`.

### Score

A score uses 2–10 ordered levels. The answer includes a probability-weighted
`score`, so it can fall between levels, plus `legend`, `probabilities`, and
`confidence`.

### Images

Send each image as an object:

```json
{
  "images": [
    { "mediaType": "image/jpeg", "base64": "/9j/4AAQSkZJRgABAQAA..." }
  ]
}
```

- `mediaType` — `image/png`, `image/jpeg`, or `image/webp`.
- `base64` — the file bytes as one line of base64. No URL and no `data:`
  prefix.
- Send up to 16 images. Each can be up to 4 MiB decoded, with an 8 MiB decoded
  total. The whole request body can be up to 13 MiB. Image tokens count toward
  the context window.

See [Documents and images](/using-the-api/documents-and-images/#images) for
examples and image cost.

An invalid image fails with `422` `validation_error`. A file over 4 MiB:

```json
{
  "detail": {
    "error_type": "validation_error",
    "message": "images/0: image over 4 MiB"
  }
}
```

Bytes that do not match `mediaType` fail the same way:
`images/0: image bytes must match the PNG, JPEG, or WebP mediaType.` The same
status covers a URL or `data:` prefix, a bad decode, more than 16 images, or more
than 8 MiB decoded in total.

## Response

```json
{
  "model": "subq-snap-1.3",
  "answers": {
    "escalate": {
      "type": "noul",
      "noul": 0.92
    },
    "queue": {
      "type": "choice",
      "choice": "nurse_line",
      "probabilities": {
        "nurse_line": 1,
        "primary_care": 0,
        "pharmacy": 0,
        "front_desk": 0
      },
      "confidence": 1
    },
    "acuity": {
      "type": "score",
      "score": 1.86,
      "legend": {
        "0": "Within a week",
        "1": "Within a day",
        "2": "Within an hour"
      },
      "probabilities": {
        "0": 0,
        "1": 0.13,
        "2": 0.87
      },
      "confidence": 0.79
    }
  },
  "usage": {
    "input_tokens": 477,
    "output_tokens": 0
  }
}
```

You pay only for input tokens; `output_tokens` is always `0`.

Stored decisions, including images, follow the
[data-retention policy](/using-the-api/data-retention/).

## Errors

Errors use a `detail` object:

```json
{
  "detail": {
    "error_type": "validation_error",
    "message": "questions/queue: must have required property 'criteria'"
  }
}
```

- `400` — input over the token limit, or a request the model rejects.
- `401` — missing or invalid credentials.
- `402` — insufficient credits.
- `403` — the API key cannot use the requested model.
- `422` — invalid request (including an invalid or oversized image, or more
  images, questions, or options than the limits above) or a model that is not
  a decision model.
- `429` — rate limit exceeded.
- `5xx` — server error. `503` means the service is temporarily unavailable.
  `529` (`overloaded_error`) means the service is overloaded; back off and retry.
