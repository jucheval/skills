---
name: implement-lean
description: "Implement a spec or ticket with the lean v1 discipline: trusted inputs, direct code, and only the tests and error handling required for correctness."
argument-hint: What lean spec or ticket should be implemented?
disable-model-invocation: true
---

Implement the work described by the user in the lean spec or its tickets.

If the user passes a ticket reference, fetch it and its spec from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "lean-code" before designing or editing.

Call the Skill tool with "tdd" at the pre-agreed seams. Test intended behaviour, correctness invariants, and valid domain failures. Do not expand the test matrix for unsupported usage.

Build the smallest direct implementation that satisfies the spec. Trust its stated input contract, preserve domain correctness, and let malformed usage fail naturally.

Run single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review the work. The parallel sub-agents must use the Skill tool with "lean-code" in addition to their usual review checklist. Commit any fixes on top.
