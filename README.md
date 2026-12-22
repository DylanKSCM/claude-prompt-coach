# Claude Prompt Coach

**A drop-in Claude Code setup that turns plain, casual requests into structured prompts, explains the prompting terms you should have used, then does the work. A log tracks which terms you've mastered.**

---

## The problem

Most people who work with AI agents aren't prompt engineers. They're directors, analysts and operators who type the way they talk: "the dashboard looks off, fix it." The agent guesses, gets part of it wrong, and the person corrects it, often with the same correction they made last week. Generic prompt guides don't stick, because they aren't tied to the person's own requests and they never track progress.

## What it does

Every message gets four sections:

1. **What I heard:** the intent in one sentence, plus up to 3 clarifying questions when something important is missing.
2. **Translated prompt:** your request rewritten with `<context>`, `<task>`, `<constraints>`, `<output_format>` and `<success_criteria>` tags, using only the ones it needs.
3. **Vocabulary coaching:** a table of at most 4 rows: *what you said → better term → why it gets a better result*.
4. **Execute:** the task itself, unless you said "coach only."

A **vocab log** (`prompt-coach/vocab-log.md`) tracks every term you've been taught. A term becomes **Mastered** after 3 correct uses that the coach didn't prompt, and then it's no longer coached. Prompted uses and quiz answers don't count, so the log measures real habits.

**Commands**

| Say | Get |
|---|---|
| `coach only` | Sections 1–3, no execution |
| `quiet mode` | Sections 1 and 4 only |
| `quiz me` | 5 questions on your weakest logged terms, graded |
| `level check` | A summary of your progress |

**Baseline review (optional):** have the coach read your past prompts, for example your Claude Code session transcripts. It ranks your top gaps with real before → after rewrites, so coaching starts where you're weakest.

## How to use it

1. Copy `CLAUDE.md` and `prompt-coach/` into a folder.
2. In `CLAUDE.md`, replace the two `[YOUR ROLE]` / `[YOUR DOMAIN]` placeholders. This is what makes the examples come from your work.
3. Open Claude Code in that folder. `CLAUDE.md` loads automatically, so every session starts in coach mode.

Want coach mode everywhere? Put the same text in your user-level `~/.claude/CLAUDE.md` instead. That's user scope; a folder's `CLAUDE.md` is project scope.

See [`examples/example-exchange.md`](examples/example-exchange.md) for a full synthetic turn.

## What it teaches, in order

- **Core:** role, context, task, constraints, non-goals, scope, audience, output format, success criteria, grounding, few-shot examples, clarifying questions first
- **Advanced:** decomposition, prompt chaining, verification passes, rubrics, edge cases, evals, iteration loops, system vs. user prompts
- **Claude Code:** CLAUDE.md, plan mode, @file references, subagents, "read before editing", "show the diff first"

Terms are introduced as your requests need them, not as a lecture.

## Design choices

- **Coach on the gap that matters for this request.** One or two terms per turn, tied to what you just typed.
- **Credit only unprompted use.** Repeating a term the coach just suggested doesn't count toward Mastered.
- **Stop coaching what you've mastered.** Coaching should shrink over time.
- **Still do the work.** Coaching sits next to the task and never blocks it.

## Results

Used daily by a supply-chain director across operational agents (forecasting refreshes, vendor reconciliation, dashboards). In the first week the baseline review found the three gaps that caused most rework: vague bug reports (grounding), corrections after the fact instead of success criteria up front, and several tasks packed into one sentence (decomposition).

---

*Built by Dylan Krpan in a production retail environment; all data here is synthetic.*
