# How to use these skills

Temporary. This file is a guide while the commands are still unfamiliar. Delete it when you no longer need it.

You install the skills into the project you are building. You then type a command in a new agent chat in that project. The agent reads the skill and does the steps. You stay in the chat and answer.

## Install them in a fresh project

Open a terminal in the fresh project, not in this repo.

```bash
npx skills add johnkimec/scilla#v0.3.0 --agent cursor -y
```

That installs every skill for Cursor. Swap `cursor` for `claude-code` or `codex` if that is the agent you use.

One skill only:

```bash
npx skills add johnkimec/scilla#v0.3.0 --skill project-doc --agent cursor -y
```

Every project on this machine:

```bash
npx skills add johnkimec/scilla#v0.3.0 -g --agent cursor -y
```

The `#v0.3.0` part pins this release. A later push to the repo will not change what you installed.

Start a new agent chat after installing. An old chat will not see the new skills.

## What to run, and when

Use them in this order on a new project.

1. `/project-doc` before any design or code. This can take several sessions.
2. Build only after that doc says `approved`.
3. `/grill-with-docs` to stress-test a change in a repo (and leave `GLOSSARY.md`) before building it. `/grill-me` for the same interview with no files, or outside a repo.
4. `/design-kickoff` when you have an inspiration link and want a design system in Paper, before any screen.
5. `/build-from-example` when a working example already exists for the thing you are building.
6. `/walkthrough` when you are lost in code that already exists.
7. `/compound` at the end of a task, when the task taught you a fact the next task will need.
8. `/create-verification-skill` once the system actually runs and you want a scripted way to prove it.
9. `/maintain-verification-skill` later, when the system has changed and the verification notes may be stale.
10. `/deepen` when you have a task prompt and want a deeper version of it, not a bigger one, before the agent starts the work.
11. `/scilla-mode` when something is broken, you have a trace or a live symptom, or you want to change structure without changing behavior.
12. `/eval` only when you are changing a skill or a prompt and you want to know whether agents behave differently. Skip it while you are building the product.
13. `/socratic-tutor` when you want to be taught a topic until you can do it. Skip it while you are building the product.

`/project-doc` can also start on its own when you say you are starting a project or a design. `/socratic-tutor` can also start when you say "teach me", "tutor me", "quiz me", "drill me", or "help me master". The other commands start when you type them.

## `/project-doc`

Writes the design for the whole project before any code: the problem, the boundaries, the decisions you make, and the plan.

**You type:** `/project-doc` and one sentence about the project. Example: `/project-doc I want to build a notes app for myself.`

**The agent does:** Confirms a short name. Creates `docs/<project-name>.md` from a template and sets Status to `draft`. The first time, it also adds a rule to the project's root `AGENTS.md`, and creates that file if the project has none. Then it asks you questions.

**You do:** Answer in your own words. Expect one or two questions at a time. Vague answers get sent back. You sign off on each phase before the next one starts. A full doc can take several chats across a week.

The phases, in order:

1. **Problem and scope.** The problem, who it is for, constraints, non-goals, and what done means. You sign off.
2. **Breakdown.** The agent proposes the pieces and how they talk to each other. You check the boundaries and sign off.
3. **Decisions.** For each real architectural choice, the agent gives two or three options, the tradeoff, and a recommendation. You record your pick, why, and one line on what you learned. A thin reason gets challenged. You rewrite it yourself.
4. **Plan.** Ordered steps. Each step names the decisions it depends on and how you will know it worked. You sign off.
5. **Later changes.** If the plan has to change, the agent adds a new decision and marks the old one superseded. The old text stays. Then it edits the plan.

Status stays `draft` until you say "mark it in review" or "this is approved." Only you set `approved`. If you ask the agent to start building before that, it should stop and tell you what is still open.

**Coming back another day.** Open a new chat and type `/project-doc continue docs/<project-name>.md`. The new chat does not remember the old one. The file does. The agent reads it, tells you the phase and what is still open, and continues there. Commit the doc when you stop for the day so the file is not only in your working copy.

**You get:** `docs/<project-name>.md`, and a short rule in `AGENTS.md`.

## `/grill-me`

Stress-tests a plan or idea in interview rounds until assumptions are settled. Writes no files.

**Use it when** you have an idea or change worth taking seriously and want to pressure-test it before acting. Skip it when you want the work done now. A whole new product with phases and an approval gate is `/project-doc`. A deeper prompt with no interview is `/deepen`. A repo change that should leave `GLOSSARY.md` is `/grill-with-docs`.

**You type:** `/grill-me` and the idea. Example: `/grill-me Should this API be sync or async?`

**The agent does:** Maps the subject as a design tree. Asks every question whose prerequisites you have already settled, in one round, each with a recommended answer. Waits for your answers, then asks the next round. Looks up facts itself. Stops when nothing is left assumed, and asks you to confirm a shared understanding before doing anything.

**You do:** Answer by number. Push back when a question is wrong or the scope drifts. Say "I don't know" when you mean it.

**You get:** A clearer plan in the chat. No new files.

## `/grill-with-docs`

Same grilling interview in a repo. Writes `GLOSSARY.md` as terms settle, and rare ADRs for hard-to-reverse trade-offs.

**Use it when** you are in a working tree and want the interview to leave vocabulary (and maybe an ADR) on disk. Skip it when you want no files (`/grill-me`), or when you are scoping a whole new product (`/project-doc`).

**You type:** `/grill-with-docs` and the change. Example: `/grill-with-docs Align on how cancellations work in this codebase.`

**The agent does:** Runs the same round-based interview as `/grill-me`. Challenges fuzzy terms against the glossary, checks claims against the code, and updates `GLOSSARY.md` term by term. Offers an ADR under `docs/adr/` only when the decision is hard to reverse, surprising without context, and a real trade-off. Stops for your confirmation before implementing.

**You do:** Same as `/grill-me`. Read any glossary or ADR lines it writes.

**You get:** A sharper shared understanding, usually a leaner `GLOSSARY.md`, and sometimes zero ADRs (that is normal).

## `/design-kickoff`

Starts a design system in Paper from a page you bring, then stops before any screen.

**Use it when** you have a link whose look you want turned into a system. Skip it when a system already exists and you want to revise it, apply it, or explore with it. Skip it when you are still deciding what the product is. That is `/project-doc`.

**You type:** `/design-kickoff` and the link. Example: `/design-kickoff https://example.com`

**The agent does:** Opens the page in agent-browser and scrolls the whole page. It builds the first design system in Paper from that page: tokens, and one sheet that shows them. It writes a `## Design system` note into `AGENTS.md` at the project root, naming the Paper file. Then it stops.

**You need:** The agent-browser MCP and the Paper MCP, both connected.

**You do:** Bring the link. After it stops, leave comments on the system in Paper. Say when you want it applied. The first application is a paste of the system onto the screen.

**You get:** A Paper file with the system, and a note in `AGENTS.md`. You do not get a screen.

## `/build-from-example`

Builds a change by following code that already works, instead of inventing a new design.

**Use it when** you can point at a file, a path, a URL, another repo, or a behavior this repo already has. Example: "the export command" or "this GitHub file."

**You type:** `/build-from-example` plus the example and what you want. Example: `/build-from-example Add a delete command that works like the existing create command.`

**The agent does:** Opens the real source. For a URL, it fetches the raw file. If the example is another repository, it clones that repo into `/tmp`, follows the relevant part, and leaves the clone out of your commit. New files go where this repo already keeps that kind of file. If it cannot find a working example, it stops and says so.

**You do:** Name the example. If you have more than one, name all of them. Read the diff before you commit, and check that `/tmp` copies are not in `git status`.

**You get:** The new work in your repo, and a reply that names each example file it followed.

## `/walkthrough`

Explains a codebase in one document, in order, with every code snippet printed by a command from the files on disk.

**Use it when** you want to understand how the code actually works, or you want a tour of one file or one area.

**You type:** `/walkthrough`, or `/walkthrough the save path` if you want to stay inside one area.

**The agent does:** Reads the code, picks one path from the start of the story to the end, and writes `walkthrough.md` at the repo root. Commentary and snippets alternate. Each snippet is produced by a command (`sed`, `grep`, `cat`, and similar) through Showboat, so the document shows the bytes on disk. It checks the document with `uvx showboat verify walkthrough.md`.

**You need:** `uv` installed, so `uvx showboat` can run. The first run may download Showboat.

**You do:** Read `walkthrough.md`. If a `walkthrough.md` is already in the repo, the agent will ask before replacing it.

**You get:** `walkthrough.md` at the repo root.

## `/compound`

After a task, saves one lasting lesson into `AGENTS.md` so the next agent starts with it.

**Use it when** a finished task revealed a command, a path, or a constraint that already caused a wrong change. Skip it when all you have is status or "here is where we stopped." A full session brief for another chat is not this skill: stay in the chat, or point a new chat at an artifact path already on disk.

**You type:** `/compound` at the end of the task.

**The agent does:** Keeps one concrete sentence. Prefers a path or URL over pasting long detail. Redacts secrets. Writes it to `AGENTS.md` at the repo root, or to a subdirectory `AGENTS.md` when the lesson is only true there. If the file already says it, it leaves the file alone. If there is no lasting lesson, it says so and stops. It does not create a skill or any other file.

**You do:** Read the sentence it quotes back. If it saved a status update instead of a fact the next task needs, say so.

**You get:** One new or replaced line in `AGENTS.md`, or a report that nothing was added.

## `/create-verification-skill`

Builds a project-local skill that launches your system and drives it the way a person would, then records how to prove each user-facing behavior.

**Use it when** the system runs: a software app, firmware on a board, an FPGA design, a simulator, or a lab bench. Use it after there is something real to drive. A repo that does not build or start yet gets that fixed first.

**You type:** `/create-verification-skill`

**The agent does:** Learns the system from the repo. It asks you only what it cannot see. It writes `.cursor/skills/verify-<target>/SKILL.md` with the launch command, a health check, how to drive the system, what evidence to capture, and how to clean up. It also writes a feature map: `.cursor/skills/verify-<target>/features/README.md` plus one file per user-facing behavior (it starts with the top few). Each feature file says what the behavior is, how a person reaches it, the commands that drive it, and the traps. Then it runs that skill once: launch, drive one mapped behavior, capture evidence, clean up, and check the evidence is still there.

**You do:** Answer the questions it cannot answer from the repo (a serial port, a login, a board that is not on the desk). Let it drive the real system once. Read the feature file it produced and correct anything a person would not actually do.

**You get:** A `verify-<target>` skill and a feature map inside the project. The map is a verification recipe. It is separate from `docs/<project-name>.md`, which is the design you wrote before building.

## `/maintain-verification-skill`

Checks the feature map against the current system and drives every mapped behavior once.

**Use it when** the system has changed and you want to know whether the verification skill is still true. Run `/create-verification-skill` first if the project has no verification skill.

**You type:** `/maintain-verification-skill`

**The agent does:** Reads every feature file, compares it with the source, then drives every feature on the running system. It only edits the verification skill's own files. If the product itself is broken, it does not fix the product in that run. When the repo has a test suite, it can add one failing test for that break, on a separate change. It finishes with one of three results: `clean` (nothing to change), `changed` (one set of proven corrections), or `blocked` (it says exactly what stopped it).

**You do:** Let it launch and drive the system. If it reports `blocked`, the message names the missing piece (auth, a probe, a cable, a board). Fix that, then run it again.

**You get:** An updated feature map, or a clear statement that it was already right, plus any failing test it added for a real product break.

## `/deepen`

Rewrites a task into a deeper version of the same job, not a bigger one.

**Use it when** you already have a prompt or task and want the professional cut before the agent starts. Skip it when you only want more features or a longer todo list. Stress-testing a plan with an interview is `/grill-me`.

**You type:** `/deepen` and the task. Example: `/deepen Write a summary of this paper.`

**The agent does:** Answers four things first: what a top professional would do that you are not asking for; the rawest material they would start from; the specific methods and tools; and what, other than you or the agent, would show the result is right. Then it rewrites your prompt to ask for exactly that. It does not run the rewritten prompt unless you say to.

**You do:** Read the four answers and the rewritten prompt. Paste or run the rewrite if you want that work done.

**You get:** Four short answers, then one rewritten prompt. You do not get the task done in that same pass unless you ask.

## `/scilla-mode`

Routes a bug, a diagnosis, or a behavior-preserving refactor through one playbook. You do not name the playbook. You name the problem.

**You type:** `/scilla-mode` and the goal. Example: `/scilla-mode the last row of the csv export is missing. repro first, then fix.`

**The agent does:** Matches one playbook and copies its steps into the todo list.

- A bug to fix → Bug fix. It reproduces the bug, finds the cause with a run, makes the smallest fix, and verifies on the same surface.
- A live leak, spin, or glitch, and you want the cause → Runtime forensics. It captures an artifact from the running process and stops at the diagnosis.
- A profile, trace, heap snapshot, or spindump you already have → Trace forensics. It reads that file and does not re-run the capture.
- A rename, extract, or move that must keep behavior → Refactoring. It pins the current behavior, then changes structure, then runs the same check.

A step it skips stays in the list with `skip:` and a reason. Forensics does not edit the product. Ask it to fix the cause and it switches to Bug fix.

**You do:** Say what is wrong, or what must stay the same. Add a constraint when you have one, such as "repro first" or "don't change any code yet." "new task" starts a fresh match.

**You get:** The reply that playbook names. For a fix, that is the cause, the change, and the failing run next to the passing run. For a diagnosis, that is the artifact, the finding, and the file and line. For a refactor, that is what moved and the before and after of the same check.

## `/eval`

Runs a blinded check of whether a change to a skill, a file layout, or a prompt actually changes what agents do.

**Use it when** you are about to keep or reject a change to how agents work. Skip it for ordinary product work.

**You type:** `/eval` and what you want to compare. Example: `/eval Does the new project-doc skill make the agent ask me to decide, instead of writing the decision for me?`

**The agent does:** Writes a private rubric with a few concrete checks. Sets up a separate directory per candidate, with the change under test and a normal-looking task. The candidates do not see the rubric, and they are not told they are in a test. It runs two candidates on different model families, then one judge scores the outputs without being told which model wrote them. It also reads the transcripts to see which files each candidate opened. Then it compares the judge's verdict with its own reading.

**You do:** Say what behavior would count as success, in concrete terms. Read the final report before you keep the change. If the judge and the lead agent disagree, the report should say whether the rubric was fuzzy or the judge was biased.

**You get:** A report with the rubric, notes on each candidate, the judge's verdict, and a recommendation to keep the change or not. You do not get a product feature.

## `/socratic-tutor`

Teaches a topic until you can do it, by asking questions instead of lecturing.

**Use it when** you want to be taught, quizzed, or drilled on a topic until you can do it on your own. Skip it for a one-off "explain X", "what is X", or "how do I use X". Those get a normal answer.

**You type:** `/socratic-tutor` and the topic. Example: `/socratic-tutor Teach me SQL joins.` You can also say "teach me", "tutor me", "quiz me", "drill me", or "help me master". If it is unclear whether you want a lesson or a quick answer, the agent asks once: "Want a quick answer, or should I actually teach you this properly?"

**The agent does:** Splits the topic into 4-10 concrete subskills (fewer when the topic is narrow; a broad topic becomes a two-level tree and it starts on the first branch). It asks 3-5 diagnostic questions, one at a time, from easy to hard, and does not teach until that placement is done. Then it shows a skill map and proposes where to start. You can override. Each subskill is a level from 0 (unaware) to 5 (you could teach it, including an edge case). It works one question at a time and stops the message there. A wrong answer gets a narrower question, not the answer. It explains only after 2-3 failed tries, then asks the same idea again from another angle. A right answer sometimes gets a challenge. A short explanation is only for material you could not derive. When tools fit the topic, it sets an exercise and checks what you actually produced. It raises a level only after you show the idea on 2 or more separate checks, including once from memory. It re-tests earlier subskills without warning, and drops a level if you miss. It stops when every subskill is at the target (4 by default, 5 if you asked for full mastery), then gives a mixed final check: at least one question per subskill, plus one problem that ties them together.

**You do:** Answer one question at a time, in your own words. Say "show progress" for the map, "harder" or "easier" to change difficulty, or "just tell me" to get the answer to the current question only. Say "save state" for a block you can paste into a later chat, or "resume from:" plus that block to continue. A new chat does not remember the old one. The saved block does.

**You get:** A running skill map. At the end, the final map and a summary of your weakest areas. A failed final check sends you back into the questions.
