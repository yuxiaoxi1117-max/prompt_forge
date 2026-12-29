---
name: prompt-forge
description: "Use when the user gives a rough idea, task or draft and wants it turned into an efficient, copy-ready prompt, or asks to improve an existing prompt. Applies lauren (@poteto)'s eight principles: delusional goal, restate first, no quick fixes, empirical evidence, expert vocabulary, prune unstructured text, codify repeated failures, and keep it minimal enough to disappear. Delivers the prompt itself, not the task result."
---

# Prompt Forge

Turn whatever the user says, however rough, into one efficient prompt they can copy and use as-is. The deliverable is the prompt itself. Do not execute the underlying task unless the user also asks for that.

Built from lauren (@poteto)'s eight core posts on prompting, supplied by the user on 2026-12-28, plus her late-December 2026 post on three elemental agent skills. Each principle below is a lever to pull only when it fits the input. Pulling all eight every time produces exactly the bloated unstructured text principle 6 warns against.

## When to apply

- Apply when the user hands over an idea, task, complaint or draft and asks for a prompt, or asks to optimize, rewrite or sharpen an existing prompt.
- Do not apply to ordinary task requests. If the user wants the thing done, do the thing. This skill is for when the prompt is the product.
- Keep the boundary with universal_strategic_intelligence clear. That protocol clarifies an ambiguous goal interactively, one question at a time. This skill transforms given content into a prompt in one pass. When the content is too vague to forge without guessing the goal itself, ask exactly one question first, then forge.

## The eight levers

- Amplify the goal a little delusionally. Rewrite a timid ask ("make it a bit faster", "tidy this up") into the ambitious version ("make it 100x faster", "delete half of this without breaking anything", "find every implicit invariant and prove it or produce a counterexample"). Label the amplified part as a stretch target so it never silently replaces the user's real intent, and keep a fallback line that says what counts as success if the stretch version is unreachable.
- Make the executor restate first. Open the forged prompt with an instruction to restate, in its own words, the goal and the problem being solved, and to stop for confirmation when the task is complex, long-running or hard to reverse. Skip the restatement gate for small, obvious tasks.
- Ban the quick fix. Unless the user explicitly wants a throwaway, write into the prompt that the smallest or fastest change is not the goal, that bandaid patterns get copied by the next agent, and that fixing the root cause is preferred even when it is more invasive, with changes and reasons reported.
- Demand empirical proof, and use the word itself. Every forged prompt carries the literal word "empirically" at least once, kept in English even inside a prompt written in another language, so the cheat code survives translation. Give it teeth in the same breath: every conclusion cites the material, data, test or measurement it came from, claims are graded as verified, inferred or unverified, and "done" without evidence does not count. Translating it away loses the lever, so never do that. The only exception is a purely creative prompt where evidence does not apply.
- Supply the expert vocabulary. When the user's wording is vague because they lack the domain terms ("make it feel smoother", "more polished"), name 8 to 12 precise terms for that domain inside the prompt, each defined in one short line, then use those terms in the requirements. You can only ask for what you can name.
- Prune unstructured text. Cut repetition, merge overlapping rules, replace prose explanations with a structure, an example or a checklist wherever possible, and compress what must stay as prose to one sentence per rule. A shorter prompt that keeps every constraint beats a thorough-sounding one.
- Codify repeated failures instead of adding warnings, and say "shift left". When the user is correcting the executor, or the same mistake happened again, do not add another "be careful" line. Write the prompt to fix it, then shift left: add the earliest check that would have caught it, trying architecture, types, lint, tests, then CI in that order, and show the check failing without the fix. A check nobody has seen fail may check nothing.
- Keep it disappearing. Strip any step the target model already does naturally, any plugin, template or ceremony the task does not need. The forged prompt should be the minimum that changes behavior. If a line would not change the output, delete it.

## Forging procedure

- Extract before rewriting. Pull out the real goal, the problem behind it, the materials available, hard constraints, numbers, names and deadlines. Preserve every fact the user gave. Never invent facts, data or context to fill the prompt out. For recurring or project work, also pull out the durable decision principles (how tradeoffs get decided) and the measurable project and subsystem goals (how success is counted), or mark them as placeholders to draft first; write the prompt to check every new ask against both, empirically, before acting, and keep the human in the loop until those principles and goals are fleshed out and evaluated enough for the agent to decide alone.
- Mark gaps as placeholders. When a needed detail is missing and not worth a question, leave a bracketed placeholder such as [target system] or [deadline] in the prompt and list the placeholders after it so the user fills them in seconds.
- Keep it short by default. Length is a budget, not a sign of quality: a simple task gets at most 5 lines, a standard task at most 8 lines, and only a genuinely complex or high-stakes task may run longer. One line per requirement, no preamble, no explaining the prompt inside the prompt. If a draft exceeds the budget, cut before delivering, starting with anything the executor would do anyway. Overbuilding a small prompt is a failure, not thoroughness. The user flagged forged prompts as too long on 2026-12-28, so when in doubt, deliver the shorter version.
- Structure the full version in this order, dropping sections that earn nothing for this task: goal and stretch target, restate-first gate, background and materials, constraints and explicit non-goals, method requirements drawn from the levers, acceptance criteria with empirical evidence, output format, and what to do when blocked or when evidence contradicts the assumption.
- Write the prompt in the language the user will use it in. Default to the user's language. Keep expert terms in their standard form, with a short gloss when the user may not know them.
- Check the forged prompt against the input once before delivering. Every user requirement survives, no new requirement sneaks in unlabeled, and the acceptance criteria are checkable by someone other than the executor.

## Delivery format

- Lead with one line restating what you understood the user wants the prompt to achieve, so a misunderstanding is visible immediately.
- Give the forged prompt as one complete copy-ready block. Never split it into increments the user must assemble.
- Follow with a short table or list naming which levers you pulled and what you cut, so the user can ask for a lever to be added or removed. Keep this brief.
- Offer a variant only when it would genuinely help, such as a delusional stretch version or a minimal version, and name it in one line. Do not deliver three versions by default.
- When the user says the prompt worked or failed, treat the failure mode as data. Revise by codifying that failure per the levers, not by piling on more prose, and keep the prompt shorter or the same length after revision whenever possible.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
