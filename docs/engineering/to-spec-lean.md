## What it does

`to-spec-lean` turns an already-decided lean v1 conversation into a concise spec and publishes it to the issue tracker.

It does not interview again. Its defining constraint is an explicit Lean v1 contract: trusted input shapes, correctness invariants, valid domain failures, and deferred hardening are recorded before implementation starts.

## When to reach for it

You invoke this by typing `/to-spec-lean`, and the agent will not reach for it on its own.

Reach for it after `/grill-lean` when the work spans multiple [sessions](https://www.aihero.dev/ai-coding-dictionary/session) and needs a durable handoff. Use [to-spec](https://aihero.dev/skills-to-spec) for the unrestricted workflow.

## Prerequisites

[setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) must have configured an issue tracker and triage labels for the repository.

## A short decision record

The spec keeps only:

- problem and solution
- 3 to 7 observable user stories
- Lean v1 assumptions
- implementation and seam decisions
- testing decisions
- explicit Out of Scope

The seam check remains. Lean reduces production scope, not the feedback loop's clarity.

## Common questions

**Does trusted input mean undocumented input?**

No. The Lean v1 section names the expected shape. Trust means callers follow that contract, not that the contract is invisible.

**Do domain failures become Out of Scope?**

No. Domain failures that can occur with valid inputs remain correctness cases. Unsupported misuse is what gets deferred.

## It's working if

- The spec is recognizably shorter than a normal exhaustive spec.
- Every malformed-usage branch is either justified by correctness or listed as deferred.
- The agreed seam is stated before implementation.
- The marker **Lean v1** is visible to downstream tickets.

## Where it fits

`to-spec-lean` is the decision record in `grill-lean → to-spec-lean → to-tickets → implement-lean`. Normal [to-tickets](https://aihero.dev/skills-to-tickets) consumes it without a special mode. [ask-matt](https://aihero.dev/skills-ask-matt) maps the alternate route.
