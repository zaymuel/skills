# Credits

The progressive-disclosure architecture and instruction-design principles in `skill-authoring` synthesize two primary inspirations:

- **Anthropic's Agent Skills & `AGENTS.md` Router Pattern** (see [`anthropics/rattle/AGENTS.md`](https://github.com/anthropics/rattle/blob/main/AGENTS.md) and the open Agent Skills specification): Least-specific-to-most-specific layering (`AGENTS.md` router + hard invariants -> on-demand `SKILL.md` -> branch-specific `references/`).
- **[Matt Pocock](https://github.com/mattpocock)'s [`writing-for-agents`](https://skills.sh/mattpocock/skills/writing-for-agents) skill** ([`mattpocock/skills`](https://github.com/mattpocock/skills), MIT License): Context pointers, leading words, positive phrasing over negation, checkable completion criteria, and pruning no-ops and stale caches.

Combined with `zaymuel-skills`'s own strict `SKILL.md` (agent runbook) vs. `docs/` (human guide) separation and confirmation-gated safety conventions.
