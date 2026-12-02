# things-i-read

Papers, articles and blog posts I've read, what I actually understood, and anything we built or tested because of them.

One file per read in `notes/`. Each one has a diagram, a few short paras in plain words, the takeaway, and a "what we did" section that stays honest: an experiment with real numbers, or "nothing yet".

## Log

| Read | Title | Type | Topic | What we did |
|---|---|---|---|---|
| 2026-11-14 | [ACE: Agentic Context Engineering](notes/2026-11-14-ace.md) | paper | agent memory, self-improvement | Nothing built yet. Similar idea already lives in iota's skills |
| 2026-11-14 | [RULER: real context size of long-context LMs](notes/2026-11-14-ruler.md) | paper | long context | Nothing yet |
| 2026-11-20 | [Towards a Science of AI Agent Reliability](notes/2026-11-20-agent-reliability.md) | paper | reliability, evals | Nothing yet. Proposed: run every agent test 5x plus reworded inputs |
| 2026-11-30 | [MeMo: Memory as a Model](notes/2026-11-30-memo.md) | paper | memory, fine-tuning | **Experiment on atlas.** Trained a 1.5B memory model on iota's memories. Retrieval won 28/34 vs adapter 14/34 |
| 2026-11-30 | [GPT-6 Astra: Weight-Space Programming](notes/2026-11-30-astra-weight-space.md) | blog post | interpretability, weight editing | Nothing yet |
| 2026-12-02 | [Daily winning trap](notes/2026-12-02-daily-winning-trap.md) | article | decision-making, risk | Nothing yet |

## Up next

Queue lives in [reading-list.md](reading-list.md).

## Adding something

Copy [TEMPLATE.md](TEMPLATE.md) to `notes/YYYY-MM-DD-short-name.md`, put any diagram in `diagrams/`, and add a row to the log above.

Rules I'm keeping:

- Write what I understood, not the abstract or the article's intro.
- Keep the author's claims and numbers separate from my ideas about how to use them.
- "What we did" only lists things that actually ran. Plans go under "ideas".
