---
name: asa-ui-review
description: Review an ASA page or component against the ASA design system (Japanese gaming dashboard, burgundy/pink palette, typography, motion, accessibility, static-export constraints). Use when building or reviewing UI.
---

# ASA UI review

Reference: `docs/DESIGN_SYSTEM.md`, `.claude/rules/frontend.md`. Check the target files and report PASS / FAIL with `file:line`:

1. **Tokens** — colors come from ASA CSS variables/Tailwind theme, no stray hex values; burgundy dominant, coral = primary action, pink = highlight, lavender = stats/progression, cream text on dark.
2. **Gradients** — at most 1–2 prominent gradients per page; progress bars use pink→coral.
3. **Components** — rounded cards, subtle borders, soft shadows; shadcn/ui customized via variables, not forked.
4. **Typography** — Plus Jakarta Sans primary, Inter supporting; fonts self-hosted (no CDN).
5. **Layout** — sidebar / content / hideable right panel pattern; nav order matches PRD §4.
6. **Motion** — only `transform`/`opacity`; respects `prefers-reduced-motion` and the in-app setting.
7. **Accessibility** — keyboard focus, labels, contrast ≥ AA (check muted rose on wine/burgundy), icon-only buttons have accessible names.
8. **Static export** — no server-only Next features; data via Tauri wrapper in `src/lib/tauri/`; no business logic duplicated from Rust.
9. **Copy/tone** — friendly, supportive, never guilt-inducing.
10. **Performance** — heavy components lazy-loaded, long lists virtualized, no UI polling.

If the Figma MCP is relevant and the user provides a Figma link, compare against it as well. Suggest concrete fixes; don't edit unless asked.
