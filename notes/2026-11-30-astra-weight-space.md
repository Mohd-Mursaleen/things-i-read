# GPT-6 Astra: Weight-Space Programming

- **Link:** https://rikiyat.github.io/blog/weight-space-programming/
- **Logs:** https://github.com/RikiyaT/lm_understand-logs
- **Source:** MIT CSAIL, blog post (not peer reviewed)
- **Published:** 2026-11-02
- **Read on:** 2026-11-30
- **Tags:** interpretability, weight editing

## The idea in one line

A big model was given a small model's raw weights in a Python session and fixed it by hand, no training, by finding and removing one "repeat yourself" direction.

## How it works

![How Astra fixed Qwen](../diagrams/astra-qwen-fix.png)

Astra got Qwen3.5-0.8B's weights loaded in Python and up to 50 practice batches of math problems. Gradients and training loops weren't allowed.

It noticed Qwen kept looping: 93% of its answers hit the 32k token cap before giving an answer. It traced the loop to one direction written by the feed-forward layers in blocks 15 and 19, then subtracted that direction from 64 columns in each layer. That's 131k weights, 0.016% of the model.

The control matters: subtracting a random direction of the same size only gained 1.6 points. So the jump came from that specific direction.

## What it shows

- MATH-500: 7.9% → 48.1%. GSM8K: 13.8% → 67.1%. IFEval: 21% → 62.3%.
- About 6x, not "exponential".
- No new math skill. It unblocked what Qwen already knew. On Gemma 270M, which doesn't loop, nothing improved.
- Critics (Honnibal, Goedecke) note the Qwen fix is basically activation steering, a known technique.
- The wilder bit: Astra read raw weights of tiny networks as plain text, no tools, and named which game each one played, 4 out of 4.

## Takeaway for me

Sometimes a model isn't dumb, it's stuck. A targeted fix to a failure mode can unlock a lot. But read "small model got way better" headlines carefully: check whether it learned something or just stopped breaking.

## What we did

Nothing yet.

## Ideas / open questions

- When a small local model underperforms, first check for failure modes (looping, hitting token caps) before blaming capability.
