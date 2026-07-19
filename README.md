# Idea Council

A Claude skill that spans 5 distinct AI advisor perspectives inside a single Claude session, has them peer-review each other, and synthesizes a final verdict.

Inspired by Andrej Karpathy's [LLM Council](https://github.com/karpathy/llm-council) methodology. Instead of querying multiple different models, this version uses Claude sub-agents, each assigned a different thinking style.

## How this differs from the original LLM Council

Karpathy's original queries **several different model vendors** (GPT, Gemini, Claude, Grok, etc.) and compares genuinely distinct outputs — real diversity from different training data and architectures.

This skill instead spawns **5 Claude sub-agents**, all on the **same underlying model**, each given a different persona. It simulates perspective diversity through prompting, not true cross-vendor diversity. The council surfaces different angles of reasoning, but shares the same underlying training and blind spots — it can't catch a bias baked into the model itself the way a true multi-vendor council could.

## Where this works

Requires spawning independent sub-agents in parallel, which needs:

- **Claude Code** — yes
- **Claude Cowork** — yes
- **Regular Claude.ai chat** (web/desktop/mobile) — no. That interface can't spawn parallel sub-agents, so it can at best simulate the 5 perspectives sequentially in one response, without true parallelism or blind peer review.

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

### Option 1: Let Claude install it for you (Cowork or Claude Code)

Open a new chat and paste this in:

> Please install this Claude skill for me. The SKILL.md file lives in this GitHub repo: https://github.com/srispace1645/Idea-council
>
> Set it up so I can start using it. Walk me through anything you need from me.

Claude will fetch the file and either add it for you or tell you exactly where to upload it.

### Option 2: Manual install

1. Download [`SKILL.md`](https://github.com/srispace1645/Idea-council/blob/main/SKILL.md) from this repo.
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
