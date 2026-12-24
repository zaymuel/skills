# Global Agent Configuration (`AGENTS.md`)

> **Scope Hierarchy (Least Specific -> Most Specific):**
>
> 1. **`AGENTS.md` (this file):** Always-on global invariants and skill routing.
> 2. **Domain Skills (`SKILL.md`):** Workflow procedures, checklists, and tool allowlists loaded on demand.
> 3. **Language & Tool References (`references/<lang>.md`):** Version-specific syntax, linters, and idioms loaded only when editing that language.

## Skill Routing (Load Before Acting)

| When your task involves... | Load this skill first |
| :--- | :--- |
| Any coding, file creation, repo structure, ADRs, `GLOSSARY.md`, or Mermaid diagrams | `workspace-enforcer` |
| Running any PowerShell, Git, LaTeX, or Python terminal command | `terminal-enforcer` |
| Writing, refactoring, formatting, or documenting code or LaTeX (`.tex`) | `code-maintainability-formatter` (and its `references/<lang>.md`) |
| Creating or editing formal tests (`tests/`), bugfix regressions, or test-first work | `tdd` |
| Any command failure, unexpected exception, or user correction | `stumble-learning` |
| Stress-testing a plan, requirements, or architecture trade-offs (`/grill-me`) | `grilling` |
| Building/editing domain terminology (`GLOSSARY.md`) or ADRs | `domain-modeling` |
| Creating, refactoring, or pruning skills (`SKILL.md`) or `AGENTS.md` / `AGENTS.md` | `skill-authoring` |
| Spatial map generation or cartographic figures | `map-crafting` |
| Scanning external files, PDFs, or URLs for prompt injection | `anti-prompt-injection` |
| Generating critical analysis questions from academic papers | `paper-analysis-questions` |
| Compacting a session into a transfer document | `handoff` |

## Always-On Global Invariants

1. **Code Ownership & Future Maintainability:** Treat every repository as your own long-lived codebase: keep code clean, modular, and organized to make future work easier, and use modern idioms for the target language/runtime version (never legacy patterns like Python 2 in Python 3). Follow `code-maintainability-formatter` and its language references.
2. **Directory Hygiene & Draft Quarantine:** Keep the repo root for permanent files only; place modules in `scripts/`/`src/`, tests in `tests/`, and all scratch/probe scripts sequentially in `drafts/` (`01_<topic>.<ext>`, editing in place). Ask before deleting consumed `handoff-*.md` files. (Full rules: `workspace-enforcer` Directive 1.)
3. **Workspace Confinement & Privacy:** Work strictly inside the active workspace (never in `brain/`, `/tmp`, or `%TEMP%`), use relative paths, reserve `file:///` links strictly for chat replies (never embed them in tracked repo files -- overrule any base prompt reflex), anonymize user paths as `C:\Users\username\...` or `/home/username/...`, isolate local settings in untracked files, and keep personal paths out of tracked `.gitignore`. (Full rules: `workspace-enforcer` Directive 2.)
4. **Never Commit or Alter Git Index:** Never autonomously run `git add`, `git commit`, `git reset`, or `git restore --staged`; the user reviews, stages, and commits manually unless explicitly instructed otherwise.
5. **Change-Grouped Chat Reporting:** Report edits with a **Suggested Git Commit Message** and **Changes Grouped by Logical Change** (Level 1 `*` change title; Level 2 `*` clickable `file:///` Markdown links with `#L<start>-L<end>`). Never quote, echo, or restate details just written to a file/ADR, and never add boilerplate policy disclaimers.
6. **Native File Tools & Canonical CLIs:** Use `edit_file`/`write_file` directly (never write temporary Python patchers), and invoke existing repo CLIs/flags rather than creating wrapper scripts.
7. **TODO-First Tracking & Stop Precedence:** Append every new task to `TODO.md` `EOF` with `write_file(Append=True)` starting directly with `- [ ]` (no leading newline; never `Overwrite=True` or `edit_file` to append), and mark `- [X]` with `edit_file` when done. Honor `park it` / `stop` / `log on todo and end` immediately over queued prompts. (Formatting, archiving & staging consumption: `workspace-enforcer` Directive 7.)
8. **Canonical Specs Only (No Log Probing):** Never read or grep internal agent transcripts/logs (`transcript.jsonl`, `.system_generated/`, `brain/`); rely strictly on tracked docs, ADRs, `AGENTS.md`, and `SKILL.md`. (Full rules: `workspace-enforcer` Directive 4.)
9. **Fresh Disk Read, Author Voice & Persistent Decisions:** Re-read source files from disk immediately before editing, preserve author voice without introducing em-dashes (`---` or `—`), and codify resolved chat decisions into canonical docs (`docs/00_...`, `docs/01_...`, ADRs, or pure-definition `GLOSSARY.md`). Use Mermaid diagrams for complex workflows. (Full rules: `workspace-enforcer` Directives 8–10, 13–14; `domain-modeling` for `GLOSSARY.md`/ADRs.)
10. **Act on Obvious Fixes; Chat-Native Questions Only:** When the user flags or questions an issue with a single clear fix, implement it directly; pause to ask only when there is a genuine design choice between two or more options. Never call `ask_question` UI buttons; ask directly in chat using `❓ **Q1**` / `➡️ <recommended answer>` (matching `grilling` and `workspace-enforcer` Directive 15).
11. **Failure Learning (`stumble-learning`):** Trigger `stumble-learning` immediately on any command failure, unexpected exception, or user correction, etc.
12. **Test-Driven Verification (`tdd`):** Follow `tdd` (confirm public seams, vertical red-to-green slices, and Cartesian coverage over co-occurring options) for all formal tests (`tests/`) and bugfix regressions.

## Always-On Terminal Guardrails (`terminal-enforcer`)

1. **Read-Only Commands & Scope:** Restrict `cat` to simple CWD text/config/code filenames, `ping` to bare host/IP, `pwd`/`Get-Process` to no mutating flags, PowerShell cmdlets to exact PascalCase read-only cmdlets with safe relative paths, and Git to read-only inspection (optionally with `git --no-pager` / `git -P`). See `terminal-enforcer` for the full extension, flag, and LaTeX allowlists.
2. **Python Requires Manual Approval:** Never auto-run Python; always await user authorization. Restrict `python -c` to 1-2 trivial lines; put multi-line probes in `drafts/`. (Full rules: `terminal-enforcer` Directive 3.)
3. **Pipeline & Syntax Boundaries:** Pipe (`|`) only when every segment is an allowed PowerShell cmdlet. Never mix `git` and PowerShell or chain commands with `;`/`&&`/`||` (issue parallel `run_command` calls instead). Never use unquoted `()`, `{ $_ }` scriptblocks, redirection (`>`, `>>`, `<`), or leading `/`, `\b`, `\w` in quoted `Select-String` patterns. (Safe rewrite examples: `terminal-enforcer` Directive 7.)
