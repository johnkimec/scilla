---
name: grill-me
description: "Grill a plan or idea in rounds until every assumption is settled. Use for /grill-me, \"grill me\", or when the user wants to stress-test thinking before acting. Do not use to implement, to rewrite a prompt only (/deepen), or to scope a whole new project (/project-doc). A repo change that should leave GLOSSARY.md or ADRs is /grill-with-docs."
disable-model-invocation: true
---

# Grill me

A relentless interview that sharpens a plan or idea. No files. The only result is a shared understanding in this chat.

## Pass

1. **Read the subject.** Use what the user named. If they have not named a plan or idea, ask once and stop.

2. **Redirect greenfield product scope.** If they are designing a whole new product or multi-session architecture, name `/project-doc` and stop. This skill is for one idea or change, not a project doc with an approval gate.

3. **Run the interview.** Read `references/grilling.md` and follow it: design tree, frontier rounds, recommend-then-wait, facts vs decisions.

4. **Stop at shared understanding.** When the frontier is empty, summarize the settled decisions briefly and ask the user to confirm. Do not implement, write files, or run the plan until they confirm. A deeper prompt rewrite without an interview is `/deepen`; lasting project lessons after work are `/compound`.
