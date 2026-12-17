---
name: grill-with-docs
description: "Grill a plan or design in a repo and write GLOSSARY.md (and rare ADRs) as terms and hard decisions settle. Use for /grill-with-docs or when the user wants a grilling session that leaves domain docs. Do not use with no working tree or when no docs should be written (/grill-me). A whole new product or multi-session architecture is /project-doc. An ordinary question stays a normal answer."
disable-model-invocation: true
---

# Grill with docs

Same interview as `/grill-me`, pointed at a codebase. When a term resolves, write it to `GLOSSARY.md` immediately. When a decision clears the ADR bar, offer an ADR under `docs/adr/`. Most answers stay in the conversation only.

## Pass

1. **Require a working tree.** This skill writes into the repo. If there is no project directory to write to, or the user wants no files, name `/grill-me` and stop.

2. **Redirect greenfield product scope.** If they are designing a whole new product or multi-session architecture before any project doc exists, name `/project-doc` and stop. This skill is for one change, or for sharpening vocabulary in an existing repo, not for a phased project doc with an approval gate.

3. **Read existing domain docs.** If `GLOSSARY-MAP.md` exists at the root, use it to find the right `GLOSSARY.md`. Else use root `GLOSSARY.md` if present. Create files lazily: only when the first term or ADR is ready to write.

4. **Run the interview.** Read `references/grilling.md` and follow it: design tree, frontier rounds, recommend-then-wait, facts vs decisions. Look up codebase facts yourself; put decisions to the user.

5. **Maintain the domain model during the interview.**
   - Challenge a term that conflicts with `GLOSSARY.md`.
   - When language is vague or overloaded, propose a precise canonical term.
   - Stress-test domain relationships with concrete edge-case scenarios.
   - When the user states how something works, check whether the code agrees and surface contradictions.
   - When a term resolves, update `GLOSSARY.md` right then. Read `references/glossary-format.md` before the first write. The glossary is vocabulary only: what a thing *is*, with rejected synonyms under `_Avoid_`. No implementation detail, no spec, no scratch pad.
   - Offer an ADR only when all three are true: hard to reverse, surprising without context, and the result of a real trade-off. Read `references/adr-format.md` before writing. Create `docs/adr/` lazily. Skip the ADR when any gate fails; say which failed if they ask.

6. **Stop at shared understanding.** When the frontier is empty, summarize settled decisions and what you wrote to disk, then ask the user to confirm. Do not implement until they confirm. If the scope grew into a full product design, point them at `/project-doc`. A standing lesson for later agents is `/compound`.

## Gotchas

- An agent that dumps every answer into `GLOSSARY.md` turns the glossary into a running spec. Refuse that: terms only, one or two sentences each.
- Few or zero ADRs in a session is normal. The three gates are strict on purpose.
- A decision that belongs in an approved `docs/<project-name>.md` decision log stays there. Do not mirror the same architectural call into both the project-doc log and `docs/adr/` unless the user asks for an ADR explicitly.
