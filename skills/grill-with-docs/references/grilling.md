# Grilling procedure

Shared interview loop for `/grill-me` and `/grill-with-docs`. Read this when either skill starts.

## Design tree

Map the subject as a **design tree**: every decision branches into the decisions that hang off it. Interview branch by branch until nothing is left as an unstated assumption.

## Rounds and frontier

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask *now* without guessing at answers you have not heard yet.

Ask the whole frontier in one round. Number each question and give your recommended answer. Then wait for the user's answers before the next round.

A question whose answer depends on another question still open in this round belongs to a *later* round, not this one. Two questions never share a round if one depends on the other.

Each round of answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round.

## Question format

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer. If a recommendation argues against the question as worded, say so in the recommendation line so the user can answer the recommendation, not the trap wording.

## Facts vs decisions

Finding **facts** is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, code, tools), look it up yourself or dispatch a sub-agent with a fresh context; do not ask the user for anything you could find.

The **decisions** are the user's: put each to them and wait. Answering your own decisions breaks the skill.

## Done

The session is done when the frontier is empty: every branch visited, every fact looked up, nothing left silently assumed. Do not act on the plan until the user confirms you have reached a shared understanding.
