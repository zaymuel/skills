---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user invokes /grill-me, wants to stress-test their thinking, or uses any 'grill' trigger phrases.
license: MIT
metadata:
  author: mattpocock (modified by zaymuel)
  category: design
  tags: grill-me, design-review, interview, architecture, trade-offs, planning
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer. Write questions in plain, everyday language using a concrete scenario rather than stacking multiple technical mechanics or jargon into one dense sentence, and parenthesize inline `or`/`and` sub-clauses like `(per page or record ID)` in long sentences to isolate their scope and prevent binding ambiguity.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.


## Integration with Other Skills

- **Chat-Native Questions Only ([`workspace-enforcer`](../workspace-enforcer/SKILL.md))**: Present every `/grill-me` round directly in chat using the `❓ **Q1**` / `➡️` format above; never call interactive UI question buttons (`ask_question`), matching [`workspace-enforcer`](../workspace-enforcer/SKILL.md) Directive 15.
- **Persist Settled Decisions ([`domain-modeling`](../domain-modeling/SKILL.md) & [`workspace-enforcer`](../workspace-enforcer/SKILL.md))**: Once the frontier is empty and the user confirms shared understanding, codify resolved domain terms in `GLOSSARY.md` and irreversible trade-offs in `docs/adr/` (via [`domain-modeling`](../domain-modeling/SKILL.md)) or `docs/00_architecture_and_decisions.md` (via [`workspace-enforcer`](../workspace-enforcer/SKILL.md) Directive 14) so decisions are not trapped in chat.
- **Session Handoff ([`handoff`](../handoff/SKILL.md))**: If the completed design tree produces a large implementation plan intended for a fresh session, offer [`handoff`](../handoff/SKILL.md) to transfer the settled decisions cleanly.
