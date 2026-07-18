# AI Advisor Council

A Claude skill that spans 5 distinct AI advisor perspectives inside a single Claude session, has them peer-review each other, and synthesizes a final verdict.

Inspired by Andrej Karpathy's [LLM Council](https://github.com/karpathy/llm-council) methodology. Instead of querying multiple different models, this version uses Claude sub-agents, each assigned a different thinking style.

## What's in this repo

- `SKILL.md` — the skill definition (install this in Claude / Claude Code / Claude Cowork)
- `EXAMPLE.md` — a full worked example of a council session

## The five advisors

1. **The Contrarian** — finds what's wrong or missing
2. **The First Principles Thinker** — questions the premise, rebuilds from scratch
3. **The Expansionist** — finds the upside others miss
4. **The Outsider** — reacts with zero prior context, catches blind spots
5. **The Executor** — only cares if it can be done and what the first step is

## How to install

1. Download `SKILL.md` from this repo.
2. In Claude (Claude Code or Cowork), go to Settings > Capabilities > Skills, and add it — either upload the file directly or create a new skill and paste in its contents.

## How to use

Once installed, say any of:
- "council this"
- "run the council on [your question]"
- "pressure-test this"
- "stress-test this"
- "war room this"

Claude will run the 5 advisors, have them peer-review each other, and deliver a chairman's final verdict: where they agree, where they clash, blind spots caught, a direct recommendation, and one concrete next step.

## Credit

Methodology adapted from Andrej Karpathy's [LLM Council](https://github.com/karpathy/llm-council).
