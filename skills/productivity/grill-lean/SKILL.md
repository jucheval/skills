---
name: grill-lean
description: A lean v1 grilling session focused on intended behaviour and correctness, without speculative hardening branches.
disable-model-invocation: true
---

Call the Skill tool with "lean-code" and the Skill tool with "grilling", in that order.

Run the normal grilling process, with this frontier policy:

- Resolve domain correctness, data semantics, invariants.
- Record the expected caller and one trusted input shape.
- Classify malformed-usage and unsupported-environment questions as Out of Scope unless the failure could cause irreversible action, cross an external trust boundary, or silently corrupt results.
- When a branch is only about compatibility, or defensive error messages, defer it instead of opening another question.

The completed understanding must be sufficient for a concise lean spec, not a catalogue of every possible misuse.
