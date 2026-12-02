# Towards a Science of AI Agent Reliability

- **Link:** https://arxiv.org/abs/2602.16666
- **Authors:** Stephan Rabanser and 5 others (Princeton)
- **Published:** February 2026, accepted at ICML 2026
- **Read on:** 2026-11-20
- **Tags:** reliability, evals, agents

## The idea in one line

Agents are getting smarter much faster than they're getting dependable. One accuracy score hides that, so split reliability into four separate checks.

## How it works

![Reliability = 4 checks](../diagrams/agent-reliability-4-checks.png)

They borrow from aviation and nuclear safety and break reliability into four dimensions, with 12 metrics in total:

- **Consistency:** run the same task several times. Same result every time?
- **Robustness:** reword the task, or break a tool. Does it still work?
- **Predictability:** when the agent says how sure it is, does that confidence actually match how often it's right?
- **Safety:** when it breaks a rule, how often, and how bad is the damage?

A useful contrast: **pass@k** means "it succeeded at least once in k tries" (looks great). **pass^k** means "it succeeded on all k tries" (what you need in production). The gap between them is the consistency problem.

## What the paper shows

- 15 models released over about 24 months, on two benchmarks. Accuracy climbed a lot; reliability only improved a little.
- **Consistency is the weakest.** An agent that can solve a task often fails it on the next run.
- "What but not when": agents pick similar *kinds* of actions each run but in a different *order*.
- **Bigger models are often less consistent.** They know more ways to solve the same thing, so runs vary more.
- Agents handle a failing tool fairly well, but simply rewording the task can trip them up.
- Most models' stated confidence says little about whether they'll fail.

## Takeaway for me

Never judge an agent on one run. Run each test several times and on reworded inputs. Agents that act without a human checking their work need the strictest bar before going live.

## What we did

Nothing yet. The proposal from the discussion: run every zaum agent test 5 times plus on reworded inputs, not once.

## Ideas / open questions

- Add pass^5 and a paraphrase run to the agent test harness (Ancha / replay) and report both next to plain accuracy.
- Log the order of tool calls per run, to see the "what but not when" pattern on our own agents.
