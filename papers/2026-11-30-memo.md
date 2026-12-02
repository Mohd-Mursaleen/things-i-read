# MeMo: Memory as a Model

- **Link:** https://arxiv.org/abs/2605.15156 (read v2)
- **Code:** https://github.com/arunv3rma/MeMo
- **Authors:** Arun Verma et al. (MIT and Singapore)
- **Published:** May 2026
- **Read on:** 2026-11-30
- **Tags:** memory, fine-tuning, RAG alternative

## The idea in one line

Skip the vector database. Train a small "memory model" on your documents, and let the big frozen LLM ask it questions like a colleague who read everything.

## How it works

```mermaid
flowchart LR
  D["Your documents"] --> Q["Generate Q&A pairs<br/>incl. cross-document ones"]
  Q --> T["Fine-tune a small model<br/>(Qwen 1.5B to 14B)"]
  T --> M["Memory model<br/>knows facts in its weights"]
  U["User question"] --> L["Big LLM (frozen)<br/>can be closed, e.g. Gemini"]
  L -- "asks targeted questions" --> M
  M -- "answers from weights" --> L
  L --> A["Final answer"]
```

First they turn the documents into lots of question-answer pairs, including questions that need facts from two different documents. Then they fine-tune a small model on those pairs. At answer time the big model (which never changes) asks the memory model questions, over several turns, and uses the replies.

Why it's interesting: it can link facts across documents, isn't thrown off by noisy retrieval, works with closed models (no weights or logits needed), and the lookup cost doesn't grow with corpus size.

## What the paper shows

- With Gemini as the main model: 53.58% vs 26.62% for the best retrieval baseline on NarrativeQA. But 66.67% vs 66.33% on BrowseComp-Plus, basically a tie.
- Giving the main model the right source documents directly beat MeMo on all three benchmarks.
- LoRA version of the 1.5B model scored 29.78% vs 44.11% with full fine-tuning on BrowseComp-Plus.
- Expensive: 150 to 240 GPU-hours just to generate training data, plus 90 to 180 GPU-hours to train the 14B runs.

## Takeaway for me

Real idea, but the win depends heavily on the task. Before training anything, check whether simply putting the notes in the prompt, or good retrieval, already does the job.

## What we did

**Ran a small MeMo-style experiment on atlas (2026-11-30).** Full write-up: [Google Doc](https://docs.google.com/document/d/13hFJSgkCvrpxE2xdh-UmAeApngPf-cZOJwcZig4-V8w/edit).

- **Data:** 38 durable, non-sensitive iota memories became 88 training Q&As (76 single-fact, 12 combining facts). 24 dated incidents were kept in a separate searchable timeline, never trained on. 34 held-out test questions.
- **Training:** Qwen2.5-1.5B-Instruct, 4-bit, MLX QLoRA on atlas (M4 Pro, 24 GB). Base weights frozen, only the LoRA adapter trained. Smoke run: 40 batches in 13.3 s, peak 1.86 GB. Real run: 264 batches, three passes over the data.
- **Simplification:** one query to the memory model, not the paper's multi-turn protocol.

| Setup | Held-out score | Median latency |
|---|---|---|
| Retrieval over notes | 28/34 | 0.76 s |
| All notes in prompt | 28/34 | 2.37 s |
| Trained memory adapter | 14/34 | |
| Untuned small model | 13/34 | |

Incident timeline search answered 7/8 known incident questions (0/8 without it) and correctly refused all 3 unknowns.

**Verdict:** retrieval won. Don't deploy the adapter. Pick for iota: retrieval for durable facts plus separate search for incidents. Live iota wasn't changed. The atlas folder (`~/local-llm/iota-memo`) was later deleted to free space, so the doc is the record now.

## Ideas / open questions

- 88 examples is tiny next to the paper. A bigger, coverage-checked dataset might close some of the gap, but retrieval sets a high bar.
- Try the paper's multi-turn querying before calling the idea dead.
