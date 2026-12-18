## What it does

`implement-lean` builds a ticket from a lean spec with direct, present-tense code. It trusts the stated input contract and avoids code whose only purpose is defending unsupported usage.

It retains the full engineering loop: agreed seams, [tdd](https://aihero.dev/skills-tdd), typechecking, the full test suite, a commit, and [code-review](https://aihero.dev/skills-code-review).

## When to reach for it

You invoke this by typing `/implement-lean` with a lean spec or ticket, and the agent will not reach for it on its own.

Reach for it when the originating spec is explicitly Lean v1. Use [implement](https://aihero.dev/skills-implement) for normal hardening expectations.

## Prerequisites

The ticket or spec must state the trusted input shape, correctness invariants, valid domain failures, and deferred misuse handling. Normal tracker setup from [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) is required when the input is a tracked ticket.

## Two review passes

The standard review checks fidelity and repository standards. A second lean pass removes code that exists only for repeated conversion, speculative validation, catch-and-wrap, fallback defaults, compatibility shapes, or invented extension points.

## Common questions

**Can implementation still throw?**

Yes. Unsupported usage should fail naturally. Catch only where a caller can act on the translation or a constructor must establish a usable object.

**Does lean relax tests or typechecking?**

No. It narrows the cases under test. Intended behaviour, correctness invariants, valid domain failures, typechecking, and the full suite remain required.

## It's working if

- The run follows the established input shape without normalization chains.
- Tests cover intended behaviour and domain correctness, not speculative callers.
- The review removes unnecessary defensive machinery.
- The committed diff contains no unrequested hardening.

## Where it fits

`implement-lean` is the build step in `grill-lean → to-spec-lean → to-tickets → implement-lean`. It applies [lean-code](https://aihero.dev/skills-lean-code) while writing and reviewing. [ask-matt](https://aihero.dev/skills-ask-matt) routes to it when the Lean v1 branch is appropriate.
