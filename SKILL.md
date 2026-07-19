---
name: idea-council
description: "Run any question, idea, or decision through a council of 5 AI advisors who independently analyze it, peer-review each other anonymously, and synthesize a final verdict. Inspired by Andrej Karpathy's LLM Council methodology. MANDATORY TRIGGERS: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', 'debate this'. STRONG TRIGGERS (use when combined with a real decision or tradeoff): 'should I X or Y', 'which option', 'what would you do', 'is this the right move', 'validate this', 'get multiple perspectives', 'I can't decide', 'I'm torn between'. Do NOT trigger on simple yes/no questions, factual lookups, or casual 'should I' without a meaningful tradeoff. DO trigger when the user presents a genuine decision with stakes, multiple options, and context that suggests they want it pressure-tested from multiple angles."
---

# Idea Council

One AI, one answer, one perspective. You have no way to know if it's the best answer or just the first one that came out.

This skill fixes that by spinning up 5 independent advisors inside Claude, each with a different thinking style. They analyze your question independently, review each other's work anonymously, and a chairman synthesizes it all into one clear verdict — including where they agree, where they clash, and what to do first.

Adapted from Andrej Karpathy's LLM Council concept (multiple models, peer review, chairman synthesis). This version runs entirely inside Claude using sub-agents with different thinking lenses instead of different models.

---

## Important: how this differs from the original LLM Council

Karpathy's original LLM Council queries **several different model vendors** (e.g. GPT, Gemini, Claude, Grok) and compares their genuinely distinct outputs. That gives real diversity — different training data, different architectures, different biases.

This skill instead spawns **5 Claude sub-agents**, each given a different persona/thinking-style instruction, but all running on the **same underlying Claude model**. It simulates perspective diversity through prompting, not true cross-vendor diversity. All 5 "advisors" share the same training and the same blind spots — the council surfaces different angles of reasoning, but it cannot catch a bias that's baked into the model itself the way a true multi-vendor council could.

## Where this works

This skill depends on spawning independent sub-agents in parallel (the `Agent`/Task tool), which is available in:

- **Claude Code** (yes)
- **Claude Cowork** (yes)

It will **not** fully work in regular Claude.ai chat (web, desktop, or mobile app) — that interface has no sub-agent spawning. In plain chat, Claude can only simulate the 5 perspectives sequentially, in a single response, without true parallelism or blind (anonymized) peer review. The result is a rougher approximation, not the full workflow described below.

---

## When to run the council

Use it for decisions where being wrong is expensive and there's genuine uncertainty.

Good questions:
- "Should I launch a $97 workshop or a $497 course?"
- "Which of these 3 positioning angles is strongest?"
- "I'm thinking of pivoting from X to Y. Am I crazy?"
- "Should I hire a VA or build an automation first?"

Bad questions (skip the council, just answer directly):
- "What's the capital of France?" — one right answer
- "Write me a tweet" — creation task, not a decision
- "Summarize this article" — processing task, not judgment

---

## The five advisors

Each is a thinking style, not a job title, chosen so they naturally create tension with each other.

1. **The Contrarian** — hunts for what's wrong, missing, or likely to fail. Assumes a fatal flaw exists and looks for it.
2. **The First Principles Thinker** — ignores the surface question, asks what problem is actually being solved, rebuilds from the ground up.
3. **The Expansionist** — looks for upside everyone else is missing. Doesn't worry about risk (that's the Contrarian's job).
4. **The Outsider** — has zero context about you or your field. Reacts only to what's in front of them, catching blind spots experts can't see.
5. **The Executor** — cares only about whether this can actually be done and what the fastest first step is.

**Why these five:** three natural tensions — Contrarian vs. Expansionist (downside vs. upside), First Principles vs. Executor (rethink vs. just do it) — with the Outsider keeping everyone honest in the middle.

---

## How a council session works

### Step 1 — Frame the question
Read any relevant context (CLAUDE.md, memory files, attached files, prior transcripts) so advisors get grounded, specific context rather than generic takes. Reframe the user's raw question as one neutral prompt covering: the core decision, key context, and what's at stake. If the question is too vague, ask exactly one clarifying question, then proceed.

### Step 2 — Convene the council (5 sub-agents, in parallel)
Each advisor receives their thinking-style description and the framed question, with instructions to respond independently, lean fully into their angle, and not hedge or try to be "balanced." Target 150–300 words per response.

### Step 3 — Peer review (5 sub-agents, in parallel)
Anonymize the 5 responses as A–E (randomized mapping, no positional bias). Each advisor reviews all 5 anonymized responses and answers:
1. Which response is strongest, and why?
2. Which response has the biggest blind spot?
3. What did all five responses miss?

### Step 4 — Chairman synthesis
One agent receives the original question, all 5 de-anonymized advisor responses, and all 5 peer reviews. It produces:

- **Where the council agrees** — high-confidence convergent points
- **Where the council clashes** — genuine disagreements, both sides presented
- **Blind spots the council caught** — things peer review surfaced that no single advisor saw
- **The recommendation** — a direct, actionable answer, not "it depends"
- **The one thing to do first** — a single concrete next step

### Step 5 — Present the verdict
Present the full verdict in chat as markdown. No separate files or reports unless the user asks for a saved transcript.

---

## Notes for implementers

- Always spawn all 5 advisors in parallel — sequential spawning wastes time and lets earlier answers bias later ones.
- Always anonymize before peer review, or reviewers will defer to perceived authority instead of merit.
- The chairman is allowed to side with a single dissenting advisor over the majority if the reasoning is stronger.
- Skip the council for questions with one right answer — it's built for genuine uncertainty only.

See `EXAMPLE.md` for a full worked session.
