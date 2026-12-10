---
name: eval
description: "Test how a skill, structure, or prompt change affects agent behavior before promoting it. Use for /eval, \"eval this skill\", or a blinded check of whether a variant changes what agents do. Do not use to run a product test suite, CI, or to grade application code. That stays a normal task."
disable-model-invocation: true
---

# Eval

You own the experiment. Plan it, blind it, run it, and synthesize it. Scale the design to the change: skip full evals for mechanical fixes, and use only the controls that can change the merge decision. The parent holds the checks and rubric. Candidates do the task. One judge scores subjective outputs when deterministic checks do not decide the outcome. You decide whether to promote, trim, or reject the variant.

## Blinding

These rules apply to every directory, file, and prompt a candidate sees.

The word check is `scripts/scan-blind.py`. Run it. Do not scan the banned words from memory. Those words tell the candidate this is an experiment, and a missed one invalidates the run. From this skill's directory:

```bash
python3 scripts/scan-blind.py --help
python3 scripts/scan-blind.py <candidate-dir> <prompt-file>
```

Exit 0 means the names and file bodies are clean. Exit 1 means a hit. Stderr names the path, the line, and the word. Fix that path and run the scan again. Do not spawn while it exits 1. Exit 2 means the invocation was wrong. The script reads only, so a second run is safe. `--help` lists the words, the exit codes, and why there is no `--dry-run`.

- The candidate prompt looks like an organic user request. State the goal, not the meta.
- Do not ask the candidate to list which skills, principles, or files it applied. Ask for design notes generally. Grade chain-following from the files it opened and the shape of the work, not from its own claims.
- Directory and slug names look like names a user would pick for a real project.
- Do not tell a candidate that other candidates exist.
- The judge may know it is judging. It sees outputs by sanitized label only, never by model name.
- Comparing two variants: one judge scores both sets in a single pass on one scale, blind to which set each output came from. For pairwise judging, swap A/B order across two passes (count order flips as ties) to cancel position bias, and check whether winners are simply longer (verbosity bias).

The checks and rubric stay with the parent. Do not write them into a candidate directory, including a hidden or cleverly named subfolder. A candidate can open any path it is given.

## Pass

1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule, and promote threshold before running. Pair the variant against an unmodified control arm on identical `(task, model)` cells. Add a negative-control task when the edit could over-trigger or bloat unrelated work. For multi-part edits, run an ablation (minimal subset or leave-one-out) so dead clauses do not ride along. Define deterministic behavioral checks first; write 3–6 concrete rubric criteria only for subjective dimensions a judge must score (concrete: `The generated skill names the launch command and the ready signal.`; vague: `The skill is good.`). Hold both back from candidates.

2. **Set up one directory per candidate.** Put the variant in place, plus any context an organic task would have: a project skeleton, and the skills the candidate would naturally read. Use a git worktree when the variant needs a real checkout. Give each directory a project-shaped name. Do not place the checks, the rubric, the judge prompt, or another candidate's output on any path the candidate can read. Run `scripts/scan-blind.py` on the directory before you leave this step.

3. **Write one prompt.** What a user would type. Every candidate gets that same prompt per `(task, model)` cell. No leakage of what is being measured. Run `scripts/scan-blind.py` on the prompt file after you write it. Pilot the baseline once to rule out ceiling or floor effects before scaling up.

4. **Spawn the candidates.** Spawn only after `scripts/scan-blind.py` exited 0 for every candidate directory and the shared prompt. Default to two, on different model families available in this session. Use the same model more than once only when the user asked for a generation-variance check or when running `k >= 2` independent trials per cell because stochastic variance could flip the verdict (report spread or `pass^k`, and call gaps inside noise inconclusive). If the user named models, use those. If a slug is rejected, run that seat on the closest valid slug of the same family and say so. Spawn them all in one message with `run_in_background: true`. Each prompt contains the task, that candidate's own output path, and a request for short design notes. Nothing else. If a candidate produces no output, continue with the rest and record the dropout.

5. **Grade deterministically first, then spawn one judge after every candidate has finished.** Do not spawn the judge while a candidate is still writing. Skip the judge when deterministic checks decide the outcome. Otherwise use one model from a different family than the parent when one is available. The judge is readonly. It receives the subjective rubric and each output under a sanitized label. It scores every criterion and recommends whether the variant did the behavior. It never receives a model name. When two variants are under comparison, the judge scores both sets in that single pass, blind to which set is which; for pairwise judging, swap A/B order across two passes (counting order flips as ties) and check for verbosity bias.

6. **Verify adherence and zero contamination from transcripts.** Read each candidate's transcript under this workspace's `agent-transcripts/` directory. The system prompt names that path. Do not glob `~/.cursor/projects/*/`. That crosses workspace boundaries and reads private chats from unrelated projects. Confirm treatment opened the variant and control never read sibling variants, git history, or other runs. Record which files each candidate actually opened, and grade chain-following from files read plus output shape, never self-report. When dropouts or non-adherence occur, report intention-to-treat totals over all assigned runs before any per-protocol slice.

7. **Read every output yourself.** Compare your reading with the judge's verdict. Agreement supports the recommendation. Disagreement means a model is biased or a criterion is ambiguous. Say which. When output quality is human-read prose or judgment, include blinded baseline-vs-variant pairs so the operator can judge quality directly.

## Reply

Report the variant under test, the checks and rubric, notes per candidate (including dropouts, adherence, and which files were opened), the judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation to promote, trim, or reject the variant.
