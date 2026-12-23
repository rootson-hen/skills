---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user until you reach a shared understanding of the requested outcome. Map the choices that can change that outcome as a **design tree**. Use the user's stated environment and decisions as the baseline. In an established project, look up how the closest working example behaves and use that as the default unless the task gives a concrete reason to change it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer. State the decision and what someone would see happen if they chose it. Explain an unfamiliar setting or term by describing its effect here. If a lookup or a small in-scope check can settle a premise, do it before asking a decision that depends on it.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it. Put the decisions that still need the user's judgement to them and wait.

The session is done when the frontier is empty, the choices that affect the requested outcome are settled, and their factual premises are checked. Output the final agreed summary and STOP immediately. Do NOT write code, apply diffs, or modify project files. Wait for the user to invoke a downstream skill (such as `/to-spec`).
