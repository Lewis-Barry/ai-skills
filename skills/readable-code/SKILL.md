---
name: readable-code
description: Apply before implementing features, multi-step changes or refactors, especially for configurable, stateful or deterministic behaviour. Keep rules easy to change, calculations independently testable and failures traceable.
---

# Readable code

Cover all maintained frontend, backend, scripts, markup and styles. Exclude third-party, compiled and generated code or assets.

## Before coding

Pick a likely change and a plausible bug. Plan the edit and breakpoint. Sketch the happy path in domain verbs, name each result and write that path first. Keep changes scoped and simple decisions inline when they fit in view.

## Give each decision a home

- Separate independently changing responsibilities into cohesive modules with explicit dependencies. Never split solely by line count.
- Group related settings in named defaults near their owner. Clarify ambiguous units. Allow boundary overrides where useful to callers or tests. Keep mathematical identities in formulas.
- If branches repeat IDs, group each case's properties in one record. Preserve external IDs, define missing cases and keep decision order and exceptions explicit in code.
- Resolve defaults, overrides, priorities and fallbacks once. Pass only resolved facts to calculations. Compare usage to quota after resolving the plan.
- Expose time, randomness, I/O and mutation. Read or choose when required, pass values to deterministic helpers and give writes clear owners.

## Make execution inspectable

Keep domain steps, retries and early exits in the entry point. Adapt to the language and task. Scripts can read, validate and apply in one file. UIs can derive views from state and write in handlers. APIs can validate before storage.

Extract helpers for named results, clear invariants or independent tests. Avoid forwarding chains and wrappers that merely rename obvious operations. Pass only needed inputs. Prefer small records to long positional lists or shared application state.

Put each significant decision on its own line. Name intermediate values that distinguish causes. Name complex conditions or use separate guards. For uploads, inspect the plan limit, measured bytes and comparison separately. Check equality against the spec.

Preserve boolean or empty return contracts while keeping reasons and measurements inspectable internally. Preserve causes when wrapping errors. Exclude sensitive inputs from diagnostics and avoid per-iteration logs.

## Make the source easy to scan

- Use project style and formatters or language defaults. Never minify or compress maintained source. Indent nested markup and control flow consistently. Use one CSS declaration per line. Break long expressions and attribute lists at meaningful boundaries.
- Use descriptive domain names and expand ambiguous abbreviations. Separate logical steps with whitespace. Group configuration, data, calculations, rendering and events distinctly. Keep details off the main path. Expose key functions in editor symbols.
- Isolate large templates, SVGs, fixtures and static assets from logic, even within one file. Name reusable assets and templates clearly. Prefer native markup to large escaped strings.
- Use short section comments where helpful. Explain decisions, constraints, non-obvious behaviour and order dependencies. Document units, assumptions and boundaries unclear from names. Cut narration, decorative banners and excess headings.

## Behaviour checks

1. Can rules and maths each change without understanding the other? Move misplaced case logic back to its owner.
2. Reproduce the plausible bug from known inputs. Find the first wrong value or failed condition without adding prints.
3. Test normal and exact boundary cases, then fallback or rejection separately. Derive expected results independently.
4. When preserving behaviour, use existing fixtures or capture representative outputs first. Preserve random draw order, short-circuiting, rounding and side effects. Investigate differences before changing expectations.
5. Single source of truth: Change one setting. Verify affected calculations, API requests, labels, layouts and fixtures follow without manual edits.
6. Failure distinction: Simulate different causes of the same failure. Preserve each cause in diagnostics and report only confirmed causes to users.

## Source readability acceptance tests

1. Navigation: Can newcomers find settings, main flow and relevant rules in 30 seconds?
2. Editor: At typical width, can they read without routine horizontal scrolling or mental reformatting?
3. Breakpoints: Can they pause on a significant operation and inspect inputs and output separately?
4. Assets: Can they edit an icon, template or visual without traversing unrelated logic?
5. Diff: Does one property or rule change produce a small, focused diff?
6. Single file: Can they identify and navigate each responsibility in one file?
7. Completeness: Verify that all delivered source files are complete, parse successfully and contain the required entry points. Run the primary execution path where possible. Report any unverified behaviour.

Report what you tested and any remaining uncertainty.
