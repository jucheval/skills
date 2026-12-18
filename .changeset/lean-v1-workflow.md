---
"mattpocock-skills": patch
---

Add an explicit lean v1 workflow: `grill-lean` narrows the interview to intended behaviour and correctness, `to-spec-lean` records trusted inputs and a short implementation contract, and `implement-lean` builds direct code without speculative defensive machinery. The shared `lean-code` discipline keeps valid domain failures, TDD, review, and correctness checks in scope while repeated conversion, unsupported-input validation, compatibility layers, and exception wrapping stay out unless the spec requires them.
