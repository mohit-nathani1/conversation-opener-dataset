# conversation-opener-dataset

This repository contains the dataset described in the RO-MAN '26 paper *"How to start a conversation proactively?"*. The dataset is called **Contextually-aligned Conversation Openers (CCO)**.

## Overview

CCO is a dataset of proactive conversation openers, each generated for a specific situational **trigger** (e.g. a health reminder, small talk, an emergency) and paired with a rich structured **context** describing the user's state, traits, environment, and memory at that moment. Each record also includes the resulting **opener** — the proactive message a conversational agent would say to the user given that context.

The dataset is intended for training and evaluating models that generate contextually appropriate, proactively-initiated conversation openers, rather than purely reactive responses.

## File

- `cco_dataset.json` — the full dataset, combining the original train/val/test splits into a single file.

## Dataset statistics

| Split | Records |
|---|---|
| train | 1,760 |
| val   | 245 |
| test  | 482 |
| **Total** | **2,487** |

The dataset covers 7 distinct trigger types:

| Trigger | Records |
|---|---|
| hydration_reminder | 406 |
| small_talk | 406 |
| medicine_reminder | 404 |
| health_checkup_reminder | 402 |
| exercise_reminder | 388 |
| health_emergency | 241 |
| environmental_emergency | 240 |

## Schema

Each record in `cco_dataset.json` is a JSON object with the following fields:

| Field | Type | Description |
|---|---|---|
| `id` | integer | Unique identifier for the record (0-indexed, unique across the whole dataset) |
| `split` | string | Which original split the record belongs to: `"train"`, `"val"`, or `"test"` |
| `context` | object | Structured situational context used to condition the opener (see below) |
| `opener` | string | The target proactive conversation opener generated for this context |

### `context` structure

The `context` object captures the full situational state behind each opener:

- **`trigger`** — the event or reason the conversation is being initiated (e.g. `health_emergency`, `hydration_reminder`, `small_talk`)
- **`general_variables`** — background state not specific to the trigger:
  - `environmental_state` — e.g. weather, location, time of day, ongoing general events
  - `user_state` — e.g. current health status, activity, emotion, emotional intensity, dressing style
  - `user_memory_state` — conversational memory, such as whether a greeting has already occurred
  - `user_traits` — stable user attributes, e.g. engagement level, preferred tone, gender, age group, relationship status
- **`task_generic_variables`** — variables generic to the task being triggered, e.g. urgency level
- **`trigger_variables`** — variables specific to the fired trigger (e.g. for `health_emergency`: detection source, type of emergency, relevance to medical history)

Each leaf variable within `context` is itself an object with:
- `value` — the actual variable value
- `description` — what the variable represents and how it's meant to influence the generated opener
- `type` — the variable's role, e.g. `context`, `modifier`, `constraint`, or `prerequisite`

### Example record

```json
{
  "id": 0,
  "split": "train",
  "context": {
    "trigger": "health_emergency",
    "general_variables": {
      "environmental_state": {
        "current_weather": {
          "value": "very_cold",
          "description": "Current weather condition used for mood alignment, and activity or comfort suggestions.",
          "type": "context"
        }
      }
    },
    "trigger_variables": {
      "health_emergency": {
        "type_of_emergency": {
          "value": "low_heart_rate",
          "description": "Specific kind of medical emergency detected based on symptoms or conditions.",
          "type": "context"
        }
      }
    }
  },
  "opener": "Your heartbeat is dangerously slow; call emergency services now."
}
```

*(abbreviated for readability — see the actual file for the full context object)*

## Citation

This dataset accompanies a paper being presented at RO-MAN 2026. A formal citation (BibTeX) will be added here once the paper is published — check back soon, or reach out if you'd like a pre-publication reference.

## Contact

For questions about the dataset, please open an issue on this repository.
