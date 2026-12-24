# ✍️ Skill Authoring (`skill-authoring`)

| | Quick Links |
| :---: | :--- |
| 🏠 | [Back to README](../README.md) |
| 📄 | [Skill Specification (`SKILL.md`)](../skills/skill-authoring/SKILL.md) |
| 🙏 | [Credits & Attribution (`CREDITS.md`)](../skills/skill-authoring/CREDITS.md) |

A practical design guide for writing lean, high-signal AI agent skills (`SKILL.md`), global routers (`AGENTS.md` / `GEMINI.md` / `CLAUDE.md`), and language references so agents follow rules reliably without drowning in prompt bloat.

---

## 🎯 When It Activates

This skill opens whenever you create a new skill, refactor an overgrown `AGENTS.md` or `GEMINI.md`, split language-specific details out into `references/`, or prune duplicated instructions across a repository.

---

## 💡 How It Works (Plain English)

Most agent instruction files fail because they dump every rule, flag list, and edge case into one giant always-loaded file. `skill-authoring` enforces a **3-layer progressive disclosure ladder** (least specific to most specific) so the agent only loads details when it actually enters that domain:

```mermaid
flowchart TD
    L1["Layer 1: AGENTS.md / GEMINI.md<br/>(Always-on: hard invariants + Skill Routing Table)"]
    L2["Layer 2: skills/&lt;name&gt;/SKILL.md<br/>(Loaded on demand: lean imperative runbook)"]
    L3["Layer 3: skills/&lt;name&gt;/references/&lt;topic&gt;.md<br/>(Loaded per branch: language/tool specs)"]
    H["docs/&lt;name&gt;.md<br/>(Human-only: ELI5 guide, Mermaid diagrams, Q&A)"]

    L1 -->|"Routes by task trigger"| L2
    L2 -->|"Loads when editing that language"| L3
    L2 -.->|"Never duplicated"| H
```

* 🎯 **Sharp Context Pointers**: Keeps skill `description` fields and `AGENTS.md` routing rows tight with one trigger per distinct branch (no synonym padding).
* ✅ **Positive Phrasing, Intent ("Why") & Checkable Done States**: Tells the agent what *to* do, explains the ultimate goal behind non-obvious rules (so edge cases are handled sensibly), and specifies how to verify completion rather than piling up vague warnings.
* ✂️ **Aggressive Pruning**: Eliminates duplicated paragraphs, stale caches of files the agent can already read (`package.json`, `pyproject.toml`), and no-op filler sentences.
* 🔀 **Strict Audience Split & Audit Safety**: Keeps `SKILL.md` a lean agent runbook while placing ELI5 explanations, Mermaid diagrams, and Q&A strictly in `docs/`, and keeps destructive or persistent-config actions confirmation-gated for both user security and clean Snyk / `skills.sh` audit grades.

---

## 🧪 Concrete Example

Suppose a global `GEMINI.md` has grown to 80+ lines containing every Python linter rule, LaTeX macro, and Git flag:

1. **Layer 1 (`GEMINI.md`):** Keep only the 1-line always-on invariants (e.g., never auto-commit, always track tasks in `TODO.md`) and a routing table pointing coding tasks to `code-maintainability-formatter`.
2. **Layer 2 (`skills/code-maintainability-formatter/SKILL.md`):** Hold the language-independent workflow (code ownership, modern idioms, "why"/"what" comments) and pointers to `references/`.
3. **Layer 3 (`references/python.md` & `references/latex.md`):** Hold PEP 8 / `autopep8` rules and LaTeX `\texorpdfstring` / `siunitx` rules, loaded only when editing `.py` or `.tex` files.

---

## ❓ Common Questions & Design Rationale

### Why split rules across three layers instead of keeping one complete `AGENTS.md`?

Always-loaded instructions spend context tokens and dilute model attention on every single turn, even when a rule is irrelevant (like LaTeX macros during a Python refactor). Keeping Layer 1 focused on hard invariants plus a crisp routing table preserves strict compliance while keeping context lean.

### Why keep `SKILL.md` and `docs/<skill>.md` completely separate?

Agents need compact, imperative runbooks with exact templates, whereas humans browsing a repository want plain-English motivation, visual Mermaid flowcharts, and trade-off Q&A. Separating the two prevents bloating agent context with human marketing prose while keeping documentation approachable.
