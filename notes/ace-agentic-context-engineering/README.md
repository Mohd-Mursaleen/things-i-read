# ACE: Agentic Context Engineering

- **Full title:** Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models
- **Link:** https://arxiv.org/abs/2510.04618
- **Authors:** Qizheng Zhang and 12 others
- **Published:** October 2025 (revised 2026)
- **Read on:** 2026-11-14
- **Tags:** agent memory, self-improvement, context engineering

## The idea in one line

The model never changes. Its instruction notebook (a "playbook") gets better after every task, and the next task reads the better notebook.

## How it works

![ACE learning loop](ace-learning-loop.png)

There are three roles. The **generator** attempts the task. The **reflector** looks at what happened and pulls out a lesson. The **curator** adds or edits that one entry in the playbook, and leaves every other lesson alone.

Example: a coding agent runs `npm install` and fails because the repo uses pnpm. The reflector writes "this repo uses pnpm, not npm". The curator adds that as a new bullet. Next task, the runner puts the playbook into the model's input, so the agent uses pnpm from the start.

The key detail is **small edits, not rewrites**. Older methods kept rewriting the whole prompt to keep it short. Over many rounds the details got sanded off. The paper calls this **context collapse**. ACE keeps lessons as separate numbered bullets with helpful/harmful counters, so one update can't wipe out the rest.

![Store and supply](ace-example-store-and-supply.png)

## What the paper shows

- +10.6% on agent benchmarks and +8.6% on finance tasks over strong baselines.
- On the AppWorld leaderboard it matched the top production agent on average, using a smaller open-source model.
- It can learn without labelled answers, just from execution feedback. But bad feedback hurts: one online finance run without labels dropped from 70.7 to 67.3.

## Takeaway for me

Save specific lessons, update them one at a time, and never let a "summarise everything" step rewrite the whole thing.

Saving a note is not proof of learning. Check two things separately: was the lesson actually in the model's input, and did the agent's actions follow it? For rules that really matter, enforce them in code.

![Verify and enforce](ace-example-verify-and-enforce.png)

## What we did

Nothing built from the paper yet.

Closest thing we already have: iota's skills work like a playbook. A correction gets saved as a targeted patch to one skill file, not a rewrite, and gets loaded when that kind of task comes up. Example: "don't default to PPAP examples" was saved into the paper-explanation skill during this exact discussion. That's a similar mechanism, not an implementation of ACE (no reflector/curator loop, no counters).

## Ideas / open questions

- Replay past reviewer corrections into one client agent's playbook. Compare small edits vs full rewrites on held-out cases.
- Track helpful/harmful counts per skill lesson so stale ones can be retired.
