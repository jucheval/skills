## What it does

`grill-lean` sharpens a plan for a lean v1 through a relentless interview. It gives full attention to intended behaviour, domain correctness, invariants, and valid domain failures.

It deliberately narrows the design tree. Malformed usage, hypothetical future consumers, and speculative hardening become Out of Scope unless they affect irreversible actions, external trust, or silent result corruption.

## When to reach for it

You invoke this by typing `/grill-lean`, and the agent will not reach for it on its own.

Reach for it before a v1 where inputs are trusted and broad misuse coverage would add more code than value. Use [grill-me](https://aihero.dev/skills-grill-me) when you want the unrestricted interview.

## How the frontier stays lean

The normal design tree still applies. The lean policy only changes which branches earn questions:

| Situation | Lean frontier |
| --- | --- |
| Affects correctness for valid inputs | Resolve now |
| A valid domain failure | Resolve now |
| Irreversible, untrusted, or able to corrupt results | Capture the necessary guard |
| Malformed usage or hypothetical compatibility | Defer to Out of Scope |

## Common questions

**Is this a softer interview?**

No. It remains relentless on correctness. It is narrower only where another round would discuss unsupported usage.

**Can I use it in a repository?**

Yes. Unlike `grill-with-docs`, it is stateless and does not update a glossary or ADRs.

## It's working if

- The resulting plan names one trusted input contract.
- Correctness questions receive concrete answers.
- The plan explicitly defers unsupported usage instead of designing for it.
- The next step can be a concise spec without another defensive edge-case round.

## Where it fits

`grill-lean` begins the alternate chain: `grill-lean → to-spec-lean → to-tickets → implement-lean`. It wraps [grilling](https://aihero.dev/skills-grilling) with [lean-code](https://aihero.dev/skills-lean-code). See [ask-matt](https://aihero.dev/skills-ask-matt) for the full map.
