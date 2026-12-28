---
name: readable-code
description: Use when writing new features, changing multi-step logic or refactoring code to make rules easy to change, calculations independently testable and failures easy to trace. Apply before the first implementation, especially for configurable, stateful or deterministic behaviour.
---

# Readable code

## Before the first line

Pick one likely change and one plausible bug. Where should a maintainer edit the rule? Where could they pause to see why the result was wrong? Design those two points into the first draft.

Sketch the happy path in domain verbs. Name the value each step produces. Write that path first, then fill in the details. Keep a simple operation inline when the whole decision already fits comfortably in view. Follow local conventions and keep the change scoped.

## Give each decision a home

When a file owns multiple independently changing responsibilities, separate them into cohesive modules with explicit dependencies. Keep the entry point readable as a sequence of domain operations. Avoid splitting files solely to satisfy a line-count target.

- Group values people tune together in named defaults near their owner. Include units where ambiguous. Allow overrides at the boundary when useful for tests or callers. Leave mathematical identities in the formula.
- When several branches ask about the same IDs, collect each case's properties in one record. Preserve stable external IDs. Give missing cases an explicit meaning. Keep ordered decisions and exceptions in readable code.
- Resolve defaults, overrides, priorities and fallback rules once. Pass the resulting facts to the calculation. For example, resolve a subscription tier to a quota once. The usage check only needs the quota and the measured usage.
- Keep time, randomness, I/O and mutation visible. Take a reading or make a choice at the point the behaviour requires it. Pass the value into deterministic helpers. Give writes a clear owner.

## Make the execution path inspectable

Use the project’s vocabulary. Spell out ambiguous abbreviations. Give each significant decision its own line so a breakpoint lands on exactly one operation.

Keep sequencing, retries and early exits in the entry point. Extract a helper when you can name its result, describe its invariant or test it independently. Avoid chains of forwarding functions.

Use named intermediate results where a debugger could distinguish two causes. Give complex conditions a name or separate guard. Prefer a small record of related inputs over a parade of positional arguments. Pass only what the stage uses. Avoid a shared bag of application state.

Adapt the shape to the language and task. A script can read, validate and apply a change in one file. A UI can derive a view from state and keep writes in event handlers. An API can reject invalid input before touching storage.

For example, if a valid upload gets rejected, a maintainer should be able to inspect the selected policy, measured size and exact comparison independently.

```text
limitBytes = uploadLimitFor(account.plan)
sizeBytes = measureBytes(file)
if sizeBytes > limitBytes:
    return rejected("file_too_large", actualBytes=sizeBytes, limitBytes=limitBytes)

return storeFile(file)
```

Here the equality case is intentional. Verify the comparison against the actual requirement. Keep sensitive inputs out of diagnostics and preserve the underlying cause when wrapping errors.

When callers require a boolean or an empty result, preserve that contract. Keep the reason and measurements inspectable inside the boundary. Avoid logging every iteration. Comment on why a constraint exists, especially when changing operation order could change the result.

## Prove the structure earns its keep

1. Walk the likely change in both directions. Can a maintainer change a business rule without understanding the underlying maths? Can they change how the calculation works without understanding the wider business rules? If changing a rule requires editing unrelated calculations, move the remaining case knowledge back to its owner.
2. Walk the bug. Can you reproduce it from known inputs and identify the first wrong value or failed condition without adding print statements?
3. Exercise a normal case and the exact boundary where the decision changes. Check fallback or rejection separately. Use an independent expected result so a faulty calculation cannot validate itself.
4. For behaviour-preserving work, compare against existing fixtures or capture representative outputs first. Preserve random draw order, short-circuiting, rounding and side effects. Investigate differences before updating expectations.
5. Remove abstractions that only rename a single obvious operation. Report what was tested and any remaining uncertainty.
