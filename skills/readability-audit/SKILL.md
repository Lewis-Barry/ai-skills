---
name: readability-audit
description: Independently verify readable-code at phase end, after major refactors, before opening or merging PRs, or on request across a diff or repository.
---

# Readability audit

Fetch and read [readable-code](https://github.com/Lewis-Barry/ai-skills/blob/main/skills/readable-code/SKILL.md) from main on every audit. Record its revision. If unavailable, report the audit blocked.

## Scope

- `phase` (default): changes since the phase began and affected modules, including uncommitted work.
- `diff`: changed lines and immediate dependencies.
- `repo`: all maintained source.

Identify the baseline and reviewed snapshot. If the baseline is unclear, state the comparison used and mark uncertain attribution unknown.

## Review

Where supported, delegate once to a fresh reviewer without inherited conversation. Supply requirements, scope, baseline, snapshot, checks and tests. Omit implementation justifications. The reviewer works directly without further delegation. Otherwise review directly and disclose the limitation.

Keep the working tree untouched. Run experiments in a disposable copy of the snapshot. Apply the current skill's behaviour and source checks to real changes and plausible bugs. Vary settings, exercise boundaries, inject distinct failures and run primary paths. Compare with the baseline before attributing regressions.

- Trace domain decisions through handlers, templates and renderers. Hold results fixed and vary external state. Only declared presentation inputs should affect the view.
- Inventory settings shared across layers. Change the one with the most consumers. Verify every representation, including units, symbols, limits and messages.
- Inspect orchestration. Try changing validation, maths, decisions and rendering independently. Flag changes that require unrelated edits.
- Seek a counterexample for each applicable rule. Intent, names, function length and a single passing example cannot establish compliance.

Mark each applicable check passed, failed or unverified from evidence. Map confirmed violations to failed checks. Add a check if none covers the finding. Reconcile findings, statuses and totals before reporting. Report coverage gaps and distinguish introduced, pre-existing and unattributed findings.

## Report

Lead with changes required, incomplete or passed. Include scope, coverage and check counts. For each finding give severity, file and line, reproduction or evidence, impact and smallest correction. List unverified checks with reasons. Skip scores and praise.

Return findings to the implementer. Only the implementer may fix confirmed issues introduced by the work, and only when authorised. Have the reviewer rerun affected checks. Leave unrelated fixes out of scope.
