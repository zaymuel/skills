---
name: terminal-enforcer
description: Enforces strict terminal command allowlists, read-only Git/PowerShell inspection rules, Python execution authorization gates, and pipeline isolation. Trigger before executing any shell, PowerShell, Git, or Python command.
license: MIT
metadata:
  author: zaymuel
  category: security
  tags: terminal, powershell, git, python, allowlist, pipeline-safety
---

# Terminal Enforcer: Command Execution & Pipeline Policy

## When to Use

Activate this skill before invoking any terminal command (`run_command`) across PowerShell, Git, or Python within a workspace.

## Core Directives

1. **SAFE FLAT-FILE INSPECTION (`cat`)**
    - Restrict `cat` strictly to simple filenames in the current working directory with safe text/config/code extensions (`.txt`, `.md`, `.rst`, `.json`, `.csv`, `.tsv`, `.xml`, `.yml`, `.yaml`, `.toml`, `.ini`, `.cfg`, `.tex`, `.bib`, `.cls`, `.sty`, `.py`, `.js`, `.mjs`, `.cjs`, `.ts`, `.jsx`, `.tsx`, `.html`, `.css`, `.sql`, `.sh`, `.ps1`, `.c`, `.h`, `.cpp`, `.go`, `.rs`, `.java`, `.r`, `.log`), avoiding directory paths or upward traversal (`../`).

2. **READ-ONLY GIT INSPECTION**
    - Use read-only Git inspection commands freely (all support optional `git --no-pager` or `git -P` right after `git` to avoid interactive pager hangs, and require balanced quotes around paths):
        - `git status` (`--porcelain`, `--short`, `-s`, `-sb`, `-u`, `-uno`, `-uall`, `--untracked-files`, `--ignored`, optional relative paths)
        - `git log` (`--oneline`, `--stat`, `--name-only`, `--name-status`, `--graph`, `--decorate`, `--all`, `-p`, `--patch`, `-n <N>`, `--date=...`, `--since=...`, `--until=...`, `--author=...`, `--format="..."`, `-S`/`-G`, and `rev1..rev2` commit/tag ranges such as `HEAD..upstream/main` or `v1.0.0..v1.2.0`—range endpoints must start with `[a-zA-Z0-9_]`, never `-`)
        - `git diff` (`--staged`, `--cached`, `--stat`, `--numstat`, `--shortstat`, `--name-only`, `--name-status`, `--word-diff`, `-U<N>`, `rev1..rev2` ranges including dotted tags like `v1.0.0..v1.2.0`, `--`, and relative paths)
        - `git show` (permitting `-C` strictly before `show` for safe relative paths without upward traversal or absolute paths, plus `--stat`, `--name-only`, `--name-status`, `--oneline`, `-p`, `--patch`)
        - `git blame` (`-L <start>,<end>`, `-- <relative_path>`)
        - `git branch` (`-a`, `-r`, `-v`, `-vv`, `--list`, `--show-current`)
        - `git tag` (bare `git tag` or strictly with `-l` / `--list` before any pattern—never `git tag <name>`)
        - `git remote` (bare or `-v`/`--verbose`), `git rev-parse` (`--abbrev-ref`, `--short`, `--show-toplevel`, `--git-dir`, `--is-inside-work-tree`, and refs/dotted tags like `v1.2.0`), `git merge-base <ref1> <ref2>`, `git shortlog` (`-sn`, `-s`, `-n`, `-e`, `--summary`, `--numbered`), `git ls-files`, and `git check-ignore`.
    - Never autonomously execute `git commit`, `git add`, `git reset`, or mutating Git commands unless explicitly requested and approved by the user.

3. **PYTHON EXECUTION (REQUIRES EXPLICIT USER AUTHORIZATION)**
    - **Authorization**: Never execute Python code automatically. Every execution MUST trigger the manual "Ask" prompt and await explicit user approval.
    - **Inline Python Scope (`python -c`)**: Inline Python (`python -c "..."`) is restricted strictly to 1–2 trivial lines. For anything beyond 1–2 trivial lines (such as data inspection, probing, multi-line logic, or exploratory scripts), always write the code to a file in `drafts/` and invoke it via `python drafts/<script>.py` under user authorization.
    - **Allowed Commands**: Once authorized, execute scripts strictly using one of the following exact patterns:
        - `python <filename>.py` (or with standard CLI flags/arguments, e.g., `python main.py --from-step 4 --log-scale`)
        - `python scripts/<filename>.py` (or `python "scripts/<filename>.py"` / `python "scripts\<filename>.py"`, optionally with CLI flags/arguments)
        - `python "drafts/<filename>.py"` (or `python "drafts\<filename>.py"`)
    - **Syntax Constraints**: `<filename>` may only contain alphanumeric characters, underscores (`_`), dots (`.`), or hyphens (`-`). Canonical CLI flags and options (e.g., `--from-step`, `--log-scale`, `-v`) are permitted for official entry points (`main.py` and `scripts/`). Never create wrapper draft scripts to circumvent CLI arguments.

4. **POWERSHELL INSPECTION CMDLETS**
    - Use read-only PowerShell inspection, filtering, and formatting cmdlets in exact PascalCase with safe relative paths: `Get-ChildItem`, `Get-Content`, `Select-String`, `Get-Item`, `Get-ItemProperty`, `Compare-Object`, `Measure-Object`, `Test-Path`, `Get-Process`, `Get-Command`, `Get-Help`, `Get-Location`, `Select-Object`, `Where-Object`, `Sort-Object`, `Group-Object`, `Format-Table`, `Format-List`, `Out-String`, `ConvertFrom-Json`, `ConvertFrom-Csv`, and `Write-Output`.
    - Reading sensitive local workspace files (`.env`, `.env.*`, `.git/config`, `*.pem`, `*.key`) always triggers the manual `Ask` prompt even with allowlisted read cmdlets.

5. **READ-ONLY UTILITIES & DIAGNOSTICS**
    - Execute `pwd` and `Get-Process` standalone (or pipe `Get-Process` into allowed PowerShell filter cmdlets), with no mutating flags.
    - Read-only CLI inspection utilities allowed standalone: `conda info|list|env list`, `gh auth status|repo view|pr list|pr view [N]|issue list|issue view [N]`, and `<tool> --version|-V` (`git`, `python`, `node`, `npm`, `pdflatex`, `biber`, `bibtex`, `latexmk`, `conda`, `gh`).

6. **NETWORK DIAGNOSTICS (`ping`)**
    - Restrict `ping` to simple domain names or IP addresses without additional flags.

7. **PIPELINE & CHAINING VALIDATION (ALL-STAGE WHITELIST & TOOL SEPARATION)**
    - **All-Stage PowerShell Whitelist**: Chain or pipe commands using `|` ONLY IF every individual command segment in the pipeline is an allowed PowerShell cmdlet from Directive 4 above (e.g., `Get-ChildItem ... | Select-String ...` or `Get-Content ... | Measure-Object`).
    - **Never Mix Git and PowerShell on the Same Command Line**: Never combine `git` commands and PowerShell cmdlets on the same command line, whether via pipes (`|`) or command separators (`;`, `&&`, `||`) -- e.g., `git show ... | Select-String ...` or `Get-ChildItem ...; git status ...` are strictly forbidden. Execute `git` inspection commands and PowerShell cmdlets as separate standalone `run_command` tool calls (invoked in parallel when batching) or use native IDE search/read tools.
    - **No Unquoted Parenthesized Subqueries, Wrappers, or `{ $_ }` Scriptblocks**: Never wrap pipelines in parenthesized property accessors, pass parenthesized subqueries as arguments, or use PowerShell `{ ... }` scriptblocks / `$_`. Always simplify to allowlist-compatible forms:
        - **Scriptblocks (`{ $_ }`)**: Use `Get-ChildItem -Path "data" -Recurse -Filter "*pdad*" | Select-Object FullName, Length` or `Where-Object FullName -like "*pdad*"` instead of `Where-Object { $_.FullName -like "*pdad*" }`.
        - **Property Wrappers (`(...).Lines`)**: Use `Get-Content -Path "README.md" | Measure-Object -Line` instead of `(Get-Content -Path "README.md" | Measure-Object -Line).Lines`.
        - **Argument Subqueries (`(Get-Content ...)`)**: Use `git diff` or native file-read tools instead of `Compare-Object (Get-Content a.md) (Get-Content b.md)`.
        - **Semicolon Chaining (`;`)**: Issue separate parallel `run_command` calls instead of chaining (`Get-Command gh; git branch -vv`, `git status --short; git log -n 5`, or `Get-ChildItem ...; Write-Output ...`).
        - **Leading `/`, `\b`, or `\w` in Quoted Patterns**: Never start quoted `Select-String -Pattern` with `/`, `\b`, or `\w` (collides with `/etc/passwd`, `\bin`, `\windows`); drop the leading `/` or place a non-slash/non-backslash token first (e.g., `"Services/|App/"`, `"(/Services/|/App/)"`, `"-agnostic|\bagnostic\b"`).
    - **Destructive & Unlisted Command Gate**: If ANY segment in a pipeline or chained command (`|`, `;`, `&&`, `||`) contains an unlisted, state-modifying, or destructive command (`Remove-Item`, `Set-Content`, `Out-File`, `Move-Item`, `New-Item`, `Copy-Item`, `Rename-Item`, `Invoke-Expression`, `ForEach-Object`), the entire command line is forbidden from automatic execution and MUST trigger the manual "Ask" prompt (or use native IDE tools instead).
    - **Prohibited Operators**: Redirection operators (`>`, `>>`, `<`) and unquoted subexpressions/scriptblocks (`$()`, `@()`, `()`, `{}`) outside quoted regex patterns are strictly prohibited in auto-executed commands.

8. **LATEX COMPILATION (AUTO-APPROVED IN VS CODE)**
    - Compile LaTeX manuscripts in the current working directory using these exact standalone commands (relative filenames only):
        - `pdflatex -no-shell-escape -interaction=nonstopmode <filename>.tex` (or `-interaction=batchmode`)
        - `latexmk -norc -pdf -interaction=nonstopmode <filename>.tex` (optionally with `-g` before `-pdf`, or `-interaction=batchmode`)
        - `biber <stem>` or `bibtex <stem>`
