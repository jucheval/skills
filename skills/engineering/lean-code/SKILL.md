---
name: lean-code
description: "Lean v1 coding discipline. Use when the user wants a small, direct implementation for trusted inputs, requests a happy path or lean flow, or wants redundant conversions, speculative validation, compatibility layers, and exception wrapping removed."
---

# Lean Code

Build the smallest correct implementation for the stated use case.

Lean code is not careless code. It protects domain correctness, tests public behaviour, and handles valid domain failures. It skips machinery for unsupported usage and hypothetical consumers.

## Trust the input contract

- Accept the one documented input shape.
- Use ordinary language and project types. Do not add runtime type checks just to police misuse.
- Let native exceptions expose malformed usage.
- Convert data once, at the boundary that requires it. Do not convert repeatedly or convert back and forth.
- Do not add compatibility adapters, union-shaped APIs, fallback defaults, or retry paths without a stated requirement.

## Keep error handling local

- Let exceptions propagate by default.
- Handle an exception only when the caller can act on the translated error or the enclosing constructor must establish a usable object.
- Preserve domain invariants. A valid domain failure such as no results is a domain case, not malformed usage.
- Do not wrap exceptions merely to make an unlikely failure message friendlier.

## Keep the design present tense

- Write the minimum structure that serves the current behaviour.
- Prefer direct functions and ordinary data structures.
- Extract a module only for clear duplication, a real seam, or independently testable behaviour.
- Add abstractions, configuration, and hooks only for a demonstrated need.

## Test the intended behaviour

Keep the normal TDD discipline and agreed seams. Cover:

- the main intended behaviour
- correctness invariants
- domain failures that can occur with valid inputs

Do not build an exhaustive test matrix for unsupported input shapes, speculative callers, or future compatibility.

## Review checklist

When reviewing a lean diff, remove code whose only purpose is:

- repeated or redundant conversion
- unsupported-input validation
- catch-and-wrap without a caller action
- fallback behaviour the spec never requested
- compatibility for an invented caller
- speculative abstraction, configuration, or extension points

Keep code required for irreversible actions, external trust boundaries, valid domain failures, or silent data corruption.
