---
name: readable-code
description: Use before implementing or refactoring features, especially configurable, stateful or deterministic behaviour. Keep rules easy to change, maths testable and failures traceable.
---

# Readable code

Cover all maintained markup, styles, scripts and backend code. Exclude generated and third-party code and assets.

## Before coding

Trace the happy path in domain verbs. Identify each setting's owner and consumers, what goes stale and when, and which causes can look alike. Plan one likely edit and a breakpoint for one plausible bug. Scale this to the task.

## Ownership

- Give each rule one owner across code, markup, styles and copy. Derive units, symbols, limits and messages from it. Derive dependent values. Group named defaults with their owner, specify units and allow useful test overrides.
- Group repeated cases by ID in records. Preserve external IDs. Make missing cases, precedence and exceptions explicit.
- Resolve defaults, overrides and fallbacks once. Pass resolved facts to pure calculations. Keep policy separate from maths.
- Make time, randomness, I/O and writes explicit. For time-dependent, external or mutable values, define expiry and refresh triggers. Capture once only for intentional snapshots.
- Preserve facts downstream decisions need to distinguish identical results through filtering, transformation and validation.

## Execution

- Separate independently changing responsibilities into cohesive modules with explicit dependencies. Never split solely by line count.
- Write the happy path first. Keep steps, retries and exits visible. Resolve domain decisions before rendering. Render supplied results without rereading inputs or deciding outcomes. Write in handlers.
- Keep orchestration to named steps. Extract substantive validation, calculations, decisions and rendering where they change independently. Pass only needed inputs. Prefer small records to long positional argument lists or shared application state. Extract named results or testable rules. Avoid forwarding chains and arbitrary splits. Remove wrappers that merely rename obvious operations.
- Keep simple decisions inline, one significant decision per line. Name complex conditions or use separate guards. Name intermediate values so breakpoints expose inputs, causes and outputs.
- Preserve return contracts and original errors. Keep causes inspectable without sensitive data or per-iteration logs.

## Source

- Follow project style or language defaults. Never minify maintained source. Indent consistently, wrap long expressions and attributes, and use one CSS declaration per line.
- Use descriptive names. Group settings, data, calculations, rendering and handlers. Expose key functions in editor symbols.
- Isolate named templates, SVGs, fixtures and assets from logic. Prefer native markup to escaped strings.
- Comment only on non-obvious decisions, constraints, ordering or boundaries. Use short section labels where helpful.

## Behaviour checks

1. Change rules and maths independently.
2. Reproduce the bug with known inputs. Locate the first wrong value without adding prints.
3. Test normal cases, exact boundaries and fallbacks or rejection separately. Derive expectations independently.
4. When preserving behaviour, compare fixtures or captured outputs. Preserve random draw order, short-circuiting, rounding and side effects. Investigate differences before changing expectations.
5. Change the setting with the most consumers. Verify every consumer follows without edits, including calculations, requests, labels, layouts and fixtures.
6. Trigger two causes of the same result. Verify downstream decisions and diagnostics distinguish them where needed. Show users only confirmed causes.
7. Advance time or change a dependency without restarting. Verify refresh or intentional snapshot behaviour at the boundary.

## Source checks

1. Can a newcomer find settings, main flow and rules in 30 seconds?
2. Can they read at typical editor width without routine scrolling sideways or reformatting?
3. Can they inspect inputs and outputs separately at a breakpoint?
4. Can they edit visuals or templates without tracing unrelated logic?
5. Does one property or rule change yield a focused diff?
6. Can they navigate each responsibility even in one file?
7. Verify all delivered source is complete, parses and has required entry points. Run the primary path where possible.

Report tests and remaining uncertainty.
