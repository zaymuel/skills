---
name: code-maintainability-formatter
description: Write code and technical documents that natively adhere to language-specific formatting and linting standards (such as autopep8 and PEP 8 for Python, or latexindent and chktex for LaTeX .tex documents) from the first draft, write high-signal "why" and "what" comments (including nested data structures and complex expressions) for AI agent and human maintainability, and follow a documentation-driven workflow. Use when the user asks to write, refactor, format, document, or clean up code or LaTeX (.tex) manuscripts in Python or any other programming/markup language.
license: MIT
metadata:
    author: zaymuel
    category: code-quality
    tags: python, pep8, autopep8, latex, latexindent, chktex, formatting, comments
---

# Code Maintainability Formatter

## Summary

Guides the agent to treat the codebase with **code ownership** ("the code is yours: keep it clean, modular, and organized so future work is fast and safe"), use **modern, idiomatic techniques for the target language/runtime version**, write code that natively conforms to strict formatting and linting standards from the very first draft, and pair it with documentation-driven development and rich "why" and "what" commenting for long-term human and AI maintainability.

## When to Use

- The user writes, refactors, reviews, or formats Python scripts or modules.
- The user asks to clean up, standardize, or document code in any programming language.
- The user wants code optimized for long-term maintainability by AI coding agents (such as Google Antigravity) and human engineers.
- The user asks to implement features drawing on project or library documentation.

## Steps

### 0. Own the Codebase for Future Maintainability

1. **Software Factory / Code Ownership Mindset:** Treat the repository as your own long-lived codebase: keep modules clean, cohesive, well-named, and organized to make _your_ future work (and human review) easier. Avoid quick hacks, copy-pasted blocks, or sprawling functions that create technical debt for later turns. Keep things tidy and well-documented.
2. **Use Current Idioms for the Target Language & Runtime:** Always write modern, idiomatic constructs appropriate for the project's declared language/runtime version (check `pyproject.toml`, `package.json`, `Cargo.toml`, `go.mod`, or preamble). Never carry over deprecated patterns from obsolete major versions (for example, Python 2 idioms in Python 3, legacy ES5 `var`/callbacks in modern TypeScript, or obsolete LaTeX packages).

### 1. Draw on Documentation First

1. Read relevant project files (`README.md`, architecture docs, `pyproject.toml`, linter configs) and official library documentation before modifying code.
2. Identify existing conventions, type definitions, and architectural invariants so new code integrates cleanly without duplicating logic.
3. Explicitly reference the source documentation or specification in module or function docstrings when implementing documented workflows.

### 2. Deduplicate Shared Helpers & Maintain `HELPERS.md`

1. **Reuse First:** Before writing a new utility, check root `HELPERS.md` (if present) and sibling modules to reuse an existing helper.
2. **Extract Duplicates:** When two or more modules repeat the same or parameterizable private helper (`_foo`), promote it to a shared module (e.g., `scripts/utils.py` or `src/common/`) with a public name and update all call sites.
3. **Sync Root `HELPERS.md`:** Create or update `HELPERS.md` whenever shared helpers change, grouped by functional category (e.g., *I/O*, *Validation*, *Formatting*, *Domain Logic*) with relative links (never `file:///`):

    ```markdown
    ## <Category>

    | Function            | Where                                    | Purpose               |
    | :------------------ | :--------------------------------------- | :-------------------- |
    | `helper_name(args)` | [`scripts/shared.py`](scripts/shared.py) | Concise one-line role |
    ```

4. **Done State:** No duplicate private helpers across sibling modules, and `HELPERS.md` reflects all added, moved, or removed shared helpers.

### 3. Write Code Natively with a Formatter and Linter Mentality

Load the matching language reference in `references/` whenever editing a language with dedicated rules:

- **Python (`.py`):** `autopep8` (`-aa`) and PEP 8 layout, idioms, and type hints — see [`references/python.md`](references/python.md).
- **LaTeX (`.tex`):** `latexindent` layout, `chktex` rules, non-breaking ties (`~`), and `hyperref`-safe `\texorpdfstring` section headings — see [`references/latex.md`](references/latex.md).
- **JavaScript / TypeScript:** `prettier` formatting and `eslint` best practices.
- **Go:** `gofmt` layout and `golangci-lint` idioms.
- **Rust:** `rustfmt` layout and `clippy` lint rules.
- **C / C++:** `clang-format` conventions.
- **Java / Kotlin:** `google-java-format` or `ktlint` conventions.

Follow idiomatic naming conventions, modular function design (single responsibility), explicit error handling, and strict typing across all languages.

### 4. Write Agent- and Human-Centric Maintainability Comments

1. **Module and File Headers:** Begin each file with a concise header block explaining the file's responsibility, its role in the broader architecture, and key dependencies.
2. **Docstrings / API Comments:** Add structured docstrings to every class, public function, and complex helper (e.g., Google-style or PEP 257 docstrings in Python, JSDoc in TypeScript, GoDoc in Go) detailing:
    - Purpose and behavior summary
    - Parameters, types, and valid ranges or constraints
    - Return values and types
    - Raised exceptions or error states
3. **"Why" Inline Comments (Intent & Decisions):** Write thorough inline comments explaining _why_ a decision was made, non-obvious edge cases, business logic rules, and performance trade-offs.
4. **"What" Inline Comments (Structural Clarity & Complex Constructs):** Explicitly include "what" inline comments whenever structural complexity or syntax requires mental unpacking:
    - **Deeply Nested Data Structures (more than 2 levels, e.g., `[[[]]]`):** Document the shape, hierarchy, or dimensions at each level, and clarify multi-dimensional index or key accesses.
    - **Complex Expressions & Multi-Part Patterns:** Break down dense expressions (such as regular expressions, nested comprehensions, bitwise operations, complex slicing, or chained pipelines) into readable sub-parts with inline comments explaining what each clause does.
    - **Control Block & Loop Entry:** Place a concise orienting comment on the first line inside loops or conditional blocks (especially when unpacking complex iterables) to state the immediate operation taking place.
    - **Constant Collections & Domain Mappings:** Annotate lists, tuples, or dictionaries of raw literals, thresholds, or configuration entries with inline comments and logical section headers so their domain meaning and structure are immediately clear.
5. **Agent Guardrail Comments:** Explicitly mark invariants and constraints that an AI agent cannot infer from the syntax alone (for example, `# AGENT-NOTE: Do not reorder these middleware calls; auth must precede rate-limiting, see tests/test_middleware.py`).

### 5. Synchronize Documentation and Self-Inspect

1. Update affected README sections, API docs, or inline docstrings whenever function signatures or behaviors change.
2. Mentally lint and inspect all generated code against `autopep8` and language-specific linter rules before outputting it so that if the user runs a formatter afterward, it produces zero or near-zero diffs.
3. **Architecture, Glossary & Mermaid Visualization:** When documentation updates involve complex workflows, pipelines, state transitions, architecture blueprints (ADRs or `docs/00_architecture_and_decisions.md`), or `GLOSSARY.md` definitions, load and follow [`workspace-enforcer`](../workspace-enforcer/SKILL.md) (Directives 8–10) to represent complex structures with Mermaid diagrams and preserve glossary purity.

## Gotchas

- Skip trivial "what" comments on flat, self-evident lines (such as `# increment i by 1` above `i += 1`), but ALWAYS include "what" comments on nested structures (more than 2 levels like `[[[]]]`), complex expressions, control block entries, and non-obvious constant collections. Also, on the first line inside loops, multi-line regex sub-clauses, hex/literal scales, categorized tuple lists, etc.
- When writing Python with an internalized `autopep8` mindset, use `x is None` (`E711`) by default, EXCEPT when custom `__eq__` methods overload `== None` (such as SQLAlchemy filter expressions). In those ORM cases, intentionally write `== None` and append `# noqa: E711` on that line so the user's local `autopep8` or linter setup will not break the query later.
- Never invent documentation references or library APIs. If documentation is missing for an external dependency, state clearly what could not be verified and inspect the source definitions first.
