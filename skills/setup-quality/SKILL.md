---
name: setup-quality
description: "Set up or extend code quality tooling for a repository: formatter, linter, typecheck, named check scripts, .gitignore, CI, and mandatory pre-commit hooks. Use for /setup-quality, \"set up linters\", \"bootstrap repo tooling\", or when adding a new language to an existing project. Do not use to fix lint errors in an already-configured repo or to build an end-to-end app verifier (that is /create-verification-skill)."
disable-model-invocation: true
---

# Setup quality

Give a repository (or a newly added language in an existing repository) a fast, consistent quality gate so humans, agents, and CI all run the exact same checks.

## 1. Inspect the repo first

Answer these from the codebase before proposing anything. Only ask the user what you cannot observe:

- **Languages and layout:** every language present (or being added) and whether the repo is single-package or multi-package/monorepo.
- **Package managers and runtimes:** what is installed and what the repo already uses (`pnpm`, `npm`, `bun`, `uv`, `cargo`, `go`, etc.).
- **Existing tooling:** existing formatters, linters, typecheckers, test runners, `.gitignore`, CI workflows (`.github/workflows/`), and git hooks (`.husky/`, `.lefthook.yml`, `.pre-commit-config.yaml`).
- **Git state:** whether the working tree is clean.

**Preserve working setups.** If a language already has a configured formatter or linter, keep it and fill only the missing pieces. Do not swap working tools unless the user asks.

## 2. Propose the plan and confirm

Pick **one formatter, one linter, and one type/build check** per language that lacks them. Prefer fast, standard defaults unless the repo already uses something else:

| Language | Formatter | Linter | Type / build check |
|---|---|---|---|
| TypeScript / JS | Biome (or Prettier if already present) | Biome (or ESLint if already present) | `tsc --noEmit` |
| Python | `ruff format` | `ruff check` | `pyright` or `mypy` |
| Go | `gofmt` | `golangci-lint` (or `go vet`) | `go build ./...` |
| Rust | `rustfmt` | `cargo clippy -- -D warnings` | `cargo check` |
| C++ | `clang-format` | `clang-tidy` (needs a compile database) | CMake build with `-Wall -Wextra -Wpedantic -Werror` (MSVC: `/W4 /WX`) |

Before installing packages or editing files, show the exact plan and wait for confirmation:

- **Languages covered:** new or missing languages
- **Tools / dev dependencies:** exact packages to install
- **Files to create or edit:** configs, `.gitignore`, CI workflow, hook config, `AGENTS.md`
- **Named commands:** the check and fix commands to add (e.g., `lint`, `format:check`, `typecheck`, `check`)
- **Pre-commit hooks:** the hook tool, the exact commands it runs on staged files, and whether it only blocks or also fixes and re-stages (default: only blocks). Hooks are always installed.
- **CI:** workflow file and triggers (`push`, `pull_request`)

Do not auto-format or lint-autofix existing source files as part of setup without separate confirmation.

## 3. Wire the tooling

Apply only what was confirmed:

- **`.gitignore`:** add missing entries for the language, tool caches, OS/editor junk, and `.env` files. Never delete existing entries.
- **Formatter, linter, and typecheck:** write minimal, strict-practical configs. Check current installed tool versions so config syntax matches the major version. Do not add rules that fight the formatter.
- **C++:** CMake is the build check. Set `CMAKE_EXPORT_COMPILE_COMMANDS=ON` so `clang-tidy` can read the compile database, and run it with `--warnings-as-errors=*`. Keep `clang-tidy` out of the pre-commit hook, because it is too slow for the 15-second budget. Run it in the check command and CI. Pin the `clang-format` and `clang-tidy` versions (`pip install clang-format==<v>` or the pre-commit `rev`), because different apt or Homebrew versions produce different formatting. Do not add a dependency manager (vcpkg, Conan, FetchContent) without confirmation, because it changes the build. Sanitizers (ASan, UBSan) belong in an opt-in debug test preset, not the default check.
- **One shared check recipe:** save the checks as named scripts or tasks (`package.json` scripts, `Makefile`, `justfile`, or `pyproject.toml`) so humans, agents, and CI call the exact same command. Separate check-only commands (for CI and agents) from explicit fix commands.
- **CI workflow:** run the exact same check commands on `push` and `pull_request` with read-only `permissions: { contents: read }`. Scope checks to the relevant package path in multi-language repos so unrelated changes stay fast.
- **Pre-commit hooks (always):** install with the hook tool for the main ecosystem: Husky, with its install in the `prepare` script, for JS/TS; `lefthook` for Go and Rust; the `pre-commit` framework for Python. Each hook runs the named checks only on staged files and must finish in about 15 seconds. The default is check-only: the hook blocks the commit and prints the fix command. Make it auto-fix and re-stage only when the user confirmed that. Write any per-clone install command (`pre-commit install`, `lefthook install`) into the README's setup section, because only the npm-based hook installs itself. In a brownfield repo, the hook blocks commits that touch files with existing violations, so report that count before installing.
- **Branch protection (manual):** hooks run locally, and `git commit --no-verify` skips them. CI is the enforced gate. Tell the user to make the CI check job a required status check on the default branch in GitHub settings. The skill cannot set that from the working tree, so report it as a manual step.
- **`AGENTS.md` (if present):** add one line naming the check command so future agents run it before finishing a task.

## 4. Prove it works

Run every newly added check command once locally and report the real command and output. Then prove the hook blocks a bad commit: in a throwaway clone under a temp directory (never the working repo), stage a file with a known violation, run `git commit`, confirm it is blocked and report the output, then delete the clone.

- In a **greenfield repo**, all checks must pass before finishing.
- In a **brownfield repo**, existing code may fail strict checks immediately. Report the exact failure count and sample errors; do not silently weaken rules or bulk-reformat the codebase without asking.
