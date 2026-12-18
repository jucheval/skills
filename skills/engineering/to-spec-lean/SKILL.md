---
name: to-spec-lean
description: "Turn the current conversation into a concise lean v1 spec, with trusted input assumptions and minimal implementation scope, and publish it to the issue tracker."
disable-model-invocation: true
---

This skill synthesizes the current conversation and codebase into a concise lean v1 spec. Do not interview the user. Record decisions already made.

Call the Skill tool with "lean-code".

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

1. Explore the repo to understand the current state. Use its domain vocabulary and respect relevant ADRs.
2. Sketch the fewest test seams that cover intended behaviour and correctness. Prefer one existing high-level seam.
3. Check those seams with the user.
4. Write the spec with the template below, then publish it to the configured issue tracker.
5. Apply the `ready-for-agent` triage label. Mark the spec as **Lean v1** in its opening section so downstream tickets inherit the policy.

<spec-template>

> **Lean v1.** Trust the documented input contract. Malformed usage may fail naturally unless the spec identifies a correctness or safety requirement.

## Problem Statement

The problem from the user's perspective.

## Solution

The intended outcome from the user's perspective.

## User Stories

A short numbered list, usually 3 to 7 stories, covering observable intended behaviour.

## Lean v1 Assumptions

- Expected caller and usage
- Trusted input shapes
- Expected output shape

## Implementation Decisions

Only decisions that determine the implementation shape or constrain correctness.

Do not include specific file paths or code snippets unless a prototype snippet expresses a decision better than prose.

## Testing Decisions

- Agreed public seams
- Behaviour and correctness invariants to cover
- Valid domain failures to cover
- Prior art in the repository

## Out of Scope

Unsupported input shapes, hypothetical consumers, and hardening explicitly deferred from v1.

## Further Notes

Any remaining durable context.

</spec-template>
