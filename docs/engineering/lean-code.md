## What it does

`lean-code` is the shared discipline for writing the smallest correct implementation of a lean v1. It trusts the documented input contract, keeps the design direct, and preserves domain correctness.

It is not a quality shortcut. Valid domain failures, correctness invariants, and feedback loops remain in scope while malformed usage and hypothetical consumers can fail naturally.

## When to reach for it

Type `/lean-code`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it when a task explicitly calls for a lean v1, happy path, trusted inputs, or removal of redundant defensive machinery.

Use it when one caller and one present input shape are enough. Use [codebase-design](https://aihero.dev/skills-codebase-design) instead when the problem is the module's interface or seam.

## Present-tense code

Lean code solves today's behaviour. It converts at the necessary boundary, adds structure for a real need, and lets native exceptions expose unsupported usage.

Expected domain failures remain explicit. A no-result state, a singular matrix, or another valid domain case is part of correctness, not misuse.

## Common questions

**Does lean mean no error handling?**

No. Handle errors when a caller can act on the translation, a constructor must establish a usable object, an action is irreversible, an external boundary is untrusted, or failure could silently corrupt results.

**Does lean mean fewer tests?**

No. It means fewer speculative tests. Keep [tdd](https://aihero.dev/skills-tdd) tests for intended behaviour, invariants, and valid domain failures.

## It's working if

- One input shape crosses the boundary without repeated conversion.
- Native exceptions handle unsupported usage instead of catch-and-wrap layers.
- The diff contains no compatibility adapter or fallback with no current requirement.
- Valid domain failures still have explicit, observable behaviour.

## Where it fits

`lean-code` is the reusable discipline underneath `/grill-lean`, `/to-spec-lean`, and `/implement-lean`. It is a vocabulary and review layer, while [ask-matt](https://aihero.dev/skills-ask-matt) routes between the normal and lean chains.
