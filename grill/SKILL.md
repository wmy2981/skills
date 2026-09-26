---
name: grill
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
metadata:
  skill_version: "1.0.0"
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: one entry per question, each with your recommended answer. Then wait for the user's answers before the next round.

**Ask with an interactive question tool, not with prose.** Whenever the environment offers one — `ask_user_question` here, or the equivalent `AskUserQuestion` / elicitation tool elsewhere — put the round through that tool. It is the primary channel: it collects one answer per question, lets the user pick from options, and keeps the round unambiguous about what is still open. Do not just write the questions out as text and stop; text is the fallback, not the default.

Each question carries the same content as the text form below: a short **title** and a **body** that states the decision, plus your **recommended answer** as the first option and marked as the recommendation. Send the whole frontier in one round — one call with every question, or several calls when the tool caps how many questions or options it takes at once. Keep open-ended questions in the round even if they only accept a free-form reply.

Fall back to the text format only when no question tool exists, its call fails, or a question genuinely cannot be expressed in it:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

An answer counts however it arrives — a tool result, a typed reply, an edited plan. Map it back to its question and settle that branch; an unanswered question stays on the frontier.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.