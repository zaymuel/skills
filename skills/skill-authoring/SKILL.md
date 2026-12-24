---
name: skill-authoring
description: Author, refactor, and prune AI agent skills (SKILL.md), global routers (AGENTS.md / GEMINI.md / CLAUDE.md), and language references using progressive disclosure, sharp context pointers, positive phrasing, and strict SKILL.md vs. docs/ separation. Use when creating a new skill, refactoring bloated instructions, or organizing rules across global, domain, and reference layers.
license: MIT
metadata:
  author: zaymuel (inspired by Anthropic and mattpocock)
  category: governance
  tags: skills, agents-md, progressive-disclosure, prompting, refactoring
---

# Skill Authoring & Layered Agent Instructions

## When to Trigger

Activate when creating or editing a `SKILL.md`, `AGENTS.md` / `GEMINI.md` / `CLAUDE.md`, or `skills/<name>/references/<topic>.md` file, or when pruning duplicated or sprawling agent instructions.

## Core Principles

### 1. Three-Layer Progressive Disclosure (Least Specific -> Most Specific)

Place every rule on the lowest layer where it still fires reliably:

1. **Layer 1 (`AGENTS.md` / `GEMINI.md`, Always-On Router):** Hard universal invariants (1-2 lines each) plus a concise Skill Routing Table mapping task triggers to `SKILL.md` files. Never paste multi-paragraph workflows or flag tables here.
2. **Layer 2 (`skills/<name>/SKILL.md`, On-Demand Runbook):** Imperative procedure, guardrails, exact templates, and 1-2 concrete calibration examples for one domain. Keep `SKILL.md` lean so attention stays sharp.
3. **Layer 3 (`skills/<name>/references/<topic>.md`, Branch Reference):** Version-specific syntax, linter rules, or edge-case catalogs loaded only when editing that specific language or tool.

### 2. Sharp Context Pointers & Frontmatter

A skill's `description` and a routing row in `AGENTS.md` are **context pointers** paid on every turn:

- Front-load the action verb and domain in `description`.
- List **one trigger per distinct branch**; collapse synonyms that name the same branch.
- Include valid YAML frontmatter (`name`, `description`, `license`, and `metadata` with `author`, `category`, `tags`).

### 3. Positive Phrasing, Intent, Leading Words & Checkable Criteria

- **State the positive target:** Prefer *"Use `pathlib.Path` and f-strings"* over *"Do not use `os.path`"*. Reserve prohibitions for hard security guardrails, and pair every ban with the safe alternative.
- **State the ultimate goal ("why"):** Briefly explain the underlying objective behind non-obvious or critical rules so the agent handles edge cases and unwritten situations accurately instead of applying rules mechanically.
- **Use compact leading words:** Replace repeated multi-word phrases with one strong pretrained concept (e.g., *red-to-green*, *seam*, *single source of truth*).
- **End steps with checkable completion criteria:** Specify observable done states (e.g., *"all unit tests pass"*, *"zero diff on formatter run"*) instead of vague goals (*"verify quality"*).

### 4. Prune Duplication, Caches & No-Ops

- **Single source of truth:** Keep each rule in one authoritative file and link to it elsewhere instead of duplicating paragraphs.
- **Do not cache cheap lookups:** Omit facts the agent can read directly from `package.json`, `pyproject.toml`, or `--help`; document unwritten conventions, trade-offs, and gotchas instead.
- **Delete no-ops:** Cut sentences the model already obeys by default; keep concrete calibration examples where abstraction would otherwise drift.

### 5. Strict Audience Separation (`SKILL.md` vs. `docs/`) & Safety

- **`skills/<name>/SKILL.md` (Agent Runbook):** Lean imperative steps, hard constraints, and concise examples. No Mermaid diagrams, marketing intros, or ELI5 essays.
- **`docs/<name>.md` (Human Guide):** Plain-English overview, Mermaid flowcharts, before/after walkthrough, and non-repetitive Q&A.
- **Confirmation-gated actions (Security & Audit Grades):** Gate destructive, external-network, or persistent-config mutations behind explicit user approval (unless workspace rules opt in), and never log raw untrusted payloads verbatim, keeping skills safe for users and clean on automated security audits (Snyk, `skills.sh`).

## Pre-Commit Checklist

1. Does `SKILL.md` stay focused on one domain, pushing language/tool catalogs into `references/`?
2. Is every rule in a single source of truth (no copy-paste between `AGENTS.md`, `SKILL.md`, and `docs/`)?
3. Are frontmatter fields (`name`, `description`, `license`, `metadata`) valid and free of synonym bloat?
4. Are destructive or persistent mutations confirmation-gated?
