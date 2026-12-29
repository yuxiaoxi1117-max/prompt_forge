# prompt_forge

Say something rough, get back one efficient, copy-ready prompt.

Built from lauren (@poteto)'s eight core posts on prompting, plus her late-December 2026 post on three elemental agent skills. Each principle is a lever to pull only when it fits the input:

1. **Delusional goal** — amplify the ask, labeled as a stretch target with a fallback line.
2. **Restate first** — the executor restates the goal and problem in its own words before acting.
3. **No quick fixes** — ban the bandaid, fix the root cause, report what changed and why.
4. **Empirically** — the literal word stays in every forged prompt; conclusions cite evidence and are graded verified / inferred / unverified. For recurring or project work, every new ask is checked against durable decision principles and measurable project and subsystem goals before acting, with the human in the loop until those are fleshed out and evaluated.
5. **Expert vocabulary** — when you lack the words, the prompt supplies 8–12 precise domain terms first.
6. **Prune unstructured text** — cut repetition, replace prose with structure and examples.
7. **Codify repeated failures** — say "shift left": a correction becomes the earliest check that would have caught it (architecture, types, lint, tests, CI), shown failing without the fix, not another warning.
8. **Disappearing** — strip every step the model already does naturally; keep the minimum that changes behavior.

Length is a budget: simple tasks ≤5 lines, standard tasks ≤8 lines, longer only when genuinely complex.

## Files

- `SKILL.md` — the skill instructions.
- `skill.yaml` — the skill descriptor (name, description, category).
