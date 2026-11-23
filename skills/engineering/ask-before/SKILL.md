---
name: ask-before
description: Use whenever you want to clarify a task before implementing it.
disable-model-invocation: true
---

Interview the user until you reach a shared understanding of the task. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round with `vscode.askQuestions`.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait. The frontier is empty when every branch of the design tree visited, nothing left silently assumed.

Maintain this workflow in the platform's task system. Create every task before starting, update each status as its completion criterion is met.

1. Map the design tree.
2. Resolve the entire frontier.
3. Confirm shared understanding.
4. Implement the confirmed contract.
5. Validate and correct the implementation.
