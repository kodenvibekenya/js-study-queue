# Mastery check — JavaScript Project 2 — Study Queue

“Nailed it” is a three-gate decision. You must pass **all three** gates; a green automated run alone is not mastery.

## Gate 1 — Automated project checks

From the repository root, run:

```sh
node --test test/mastery.test.mjs
```

Every check must pass without skipping, deleting, or weakening a check.

- [ ] All, open, and done filters derive the correct objects from application state.
- [ ] Initial rendering creates safe rows and derives the open-minute summary with reduce.
- [ ] Form and delegated list handlers add, toggle, and remove the intended object, with an explicit empty state.

These checks cover selected functional and structural criteria. They do **not** claim to judge visual quality, usability, or accessibility conformance.

## Gate 2 — Applicable manual browser and accessibility checks

- [ ] Using only the keyboard, add a topic, toggle it, filter it, and remove it; focus and button names remain understandable.
- [ ] Exercise All, Open, and Done when they contain items and when the result is empty.
- [ ] At 320 CSS pixels and 200% zoom, controls and dynamically added content remain visible and ordered.

Record the browser, viewport/zoom, input method, and any assistive technology used.

## Gate 3 — Explain back

Answer all three prompts in your own words. Each answer passes when it is accurate, points to concrete evidence in this project, and explains the reason or trade-off—not merely what a line says. A peer, mentor, or reviewer should ask one follow-up where an answer is unclear and record pass/revise for every prompt.

1. What is the single source of truth, and which displayed values are derived from it?
2. How does the delegated list listener identify exactly which item and action to update?
3. Why do filter and reduce return or compute values instead of storing duplicate state?

## Evidence record

Keep this short record in an issue, pull request, or learning log:

- Commit checked:
- Automated command, date/time, and result:
- Manual check environment and result for each item (or the documented not-applicable reason):
- Explain-back reviewer and pass/revise result for prompts 1–3:
- Help, tools, examples, or references used:
- Remaining limitation or next improvement:

## Honest boundary

This is formative practice, not a certification or proof of independent authorship. The repository owner can edit both code and visible checks, so CI records evidence about one revision rather than guaranteeing mastery. Manual observations and explain-back review remain necessary, and no single project demonstrates complete accessibility or professional readiness.
