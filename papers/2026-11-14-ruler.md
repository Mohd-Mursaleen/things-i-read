# RULER: What's the Real Context Size of Your Long-Context Language Models?

- **Link:** https://arxiv.org/abs/2404.06654
- **Authors:** Cheng-Ping Hsieh et al. (NVIDIA)
- **Published:** April 2024 (v3 August 2024)
- **Read on:** 2026-11-14
- **Tags:** long context, evals

## The idea in one line

A model that *accepts* 128k tokens doesn't necessarily *use* 128k tokens well. RULER measures where it actually starts breaking.

## How it works

```mermaid
flowchart LR
  A["Write a document with<br/>answers known in advance"] --> B["Hide facts in it<br/>A uses drawing B ... B is revision C"]
  B --> C["Ask: which revision<br/>does A use?"]
  C --> D["Pad with unrelated text<br/>4k → 8k → 32k → 128k"]
  D --> E["Score at each length"]
  E --> F["Find where accuracy drops"]
```

The old test was "needle in a haystack": hide one sentence in a long text and ask the model to find it. Almost every model aces that, so it tells you very little.

RULER makes it harder. It hides several facts that have to be **connected** (A points to B, B points to C), asks the model to **trace chains** of variables, and asks it to **aggregate** (count the most common words). Because the test text is generated, the right answer is always known. Then it keeps adding filler text and re-runs at longer and longer lengths.

Same idea for anything we build: a coding agent reading a whole repo, or iota reading a long chat history. Fitting it all in the window is not the same as using it reliably.

## What the paper shows

- 17 models, 13 tasks.
- Almost all of them were near perfect on plain needle-in-a-haystack, then dropped a lot as length and task complexity went up.
- All claimed 32k+ context. Only about half still performed well at 32k.

## Takeaway for me

Don't trust the advertised context limit. Test accuracy on our own tasks as the input grows, and find the length where it starts slipping. It's a test, not a fix.

## What we did

Nothing yet.

## Ideas / open questions

- Build a tiny RULER-style test for one agent: known-answer questions that need two facts from different parts of a long input. Run at 8k / 32k / 100k.
- Use it to decide when compaction or retrieval should kick in, instead of guessing.
