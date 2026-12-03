# Reading list

Papers and articles to read. Picked from past research sessions. Move it into `notes/` once it's read.

## Reliability and evals

- [Which Failure Does an Intervention Repair?](https://arxiv.org/abs/2611.29290): skills vs harness vs bigger model, 0.9M trajectories. Self-evolving skills rarely beat a short human-written one. **Next up.**

- [τ-bench](https://arxiv.org/abs/2406.12045): introduced pass^k. Agents that work repeatedly, not just in demos.
- [τ²-Bench](https://arxiv.org/abs/2506.07982): agent and user both change shared state through tools.
- [When Agents Disagree With Themselves](https://arxiv.org/abs/2602.11619): same input, 2 to 4 different paths per 10 runs.
- [Consistency as a Testable Property](https://arxiv.org/abs/2605.10516): stats for checking trajectory stability under rewording.
- [Beyond Task Completion (PAE)](https://arxiv.org/abs/2603.03116)

## Memory and context

- [Folio](https://arxiv.org/abs/2611.16627): recoverable context folding instead of model-written summaries. 66/75 tasks vs 54 with normal compaction.

- [Don't Just Trust Your Memory (WikiTrace)](https://arxiv.org/abs/2611.14320): link each lesson to the evidence it came from.
- [TRACE](https://arxiv.org/abs/2608.06503): long runs losing the plot after compaction.
- [Agent Workflow Memory](https://arxiv.org/abs/2409.07429)
- [GEPA](https://arxiv.org/abs/2507.19457): reflective prompt evolution vs RL.

## Documents

- [M3DocRAG](https://arxiv.org/abs/2411.04952): reasoning across drawings, tables and many documents.
- [OmniDocBench](https://arxiv.org/abs/2412.07626): PDF parsing benchmark.

## Cost

- [Not Every Call Needs a Frontier Model](https://arxiv.org/abs/2610.09021): per-call-site evals of small models in a deployed agent.
