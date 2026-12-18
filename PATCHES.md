# Local patches

This file documents intentional divergences from upstream.

- **Upstream:** <https://github.com/mattpocock/skills>
- **Sync strategy:** Merge `upstream/main` into `main`
- **Policy:** Preserve local requirements while incorporating compatible upstream improvements.

## Patch inventory

| ID | File or path | Change type | Rationale | Sync considerations |
| --- | --- | --- | --- | --- |
| P001 | `skills\productivity\grilling\SKILL.md` | Modified | Use `vscode.askQuestions` for round formatting | Upstream comes with a better UI |
| P002 | several files | Modified | Replace "leading word" by "high-signal word" | Upstream comes with a better wording |
| P003 | `.github/workflows/release.yml` | Modified | Skip release workflow on forks | Upstream adds fork guards |
| P004 | several files | Modified | Shorten skill descriptions | Upstream modifies descriptions |
| P005 | several files | Modified | Add argument hints | Upstream adds argument hints |
| P005 | `skills\engineering\ask-before\SKILL.md` | Added | Ask questions before implementation | Upstream updates `/grilling` |
| P007 | lean v1 workflow skills and docs | Added/Modified | Add an explicit lean v1 workflow | Check upstream for equivalent skills and preserve the explicit opt-in route |

## Patch details

### P001 — Use `vscode.askQuestions` for round formatting

- **Files:** `skills\productivity\grilling\SKILL.md`
- **Reason:** Simplify the UX reducing friction with hand-written responses.
- **Upstream behavior:** Questions and answers are formatted as plain text with emojis. The user must manually number questions and provide answers in a separate message.
- **Local behavior:** Questions and answers are formatted as a single message using `vscode.askQuestions`. The user can provide answers by clicking buttons.
- **Sync checks:**
  - Check if upstream improves the UX.
- **Introduced after commit:** `2539c23989c06cbb9370faaaffc8fe667e6ed28b`

### P002 — Replace "leading word" by "high-signal word"

- **Files:** `.agents/writing-docs.md`, `docs/engineering/ask-matt.md`, `docs/productivity/wait-what.md`, `docs/productivity/writing-for-agents.md`, `skills/in-progress/writing-fragments/SKILL.md`, `skills/productivity/writing-for-agents/SKILL-MECHANICS.md`, `skills/productivity/writing-for-agents/SKILL.md`
- **Reason:** "high-signal word" is better than "leading word" for the intended meaning ("leading word" may be confused with the first word in a sentence).
- **Upstream behavior:** Use "leading word".
- **Local behavior:** Use "high-signal word".
- **Sync checks:**
  - Check if upstream improves the wording.
- **Introduced after commit:** `e815c83b5fdb062aab0e770eb5c01c816f5bb4ae`

### P003: Skip release workflow on forks

- **Files:** `.github/workflows/release.yml`
- **Reason:** The release workflow fails on forks because GitHub Actions is not permitted to create pull requests by default, and forks should not release upstream packages.
- **Upstream behavior:** The release job runs on any push to `main`.
- **Local behavior:** The release job only runs when `github.repository == 'mattpocock/skills'`.
- **Sync checks:**
  - Check if upstream adds fork guards to the release workflow.
- **Introduced after commit:** `4203dcfc3ebc01f9dff522bad78b6099d2bfba4b`

### P004: Shorten skill descriptions

- **Files:** `skills/engineering/code-review/SKILL.md`, `skills/engineering/codebase-design/SKILL.md`, `skills/engineering/tdd/SKILL.md`
- **Reason:** Short descriptions save some tokens.
- **Upstream behavior:** Long descriptions.
- **Local behavior:** Short descriptions.
- **Sync checks:**
  - Check if upstream modifies skill descriptions.
- **Introduced after commit:** `5cf8b905541a6879ec725116b6a2b8dede6214dd`

### P005: Add argument hints

- **Files:** `skills/engineering/implement/SKILL.md`, `skills/engineering/implement-spec/SKILL.md`, `skills/productivity/to-questionnaire/SKILL.md`
- **Reason:** Argument hints improve UX by providing guidance.
- **Upstream behavior:** No argument hints.
- **Local behavior:** Short argument hints.
- **Sync checks:**
  - Check if upstream adds argument hints.
- **Introduced after commit:** `9fe8b6d82a1a62d95ec2a041d146e1a74ac3e124`

### P006: New skill `ask-before`

- **Files:** `skills\engineering\ask-before\SKILL.md`
- **Reason:** Ask questions before implementing a task
- **Upstream behavior:** Not applicable
- **Local behavior:** New skill `ask-before` added.
- **Sync checks:**
  - Check if upstream updates `/grilling` (the skill that inspired this one) and whether the new skill is still relevant.
- **Introduced after commit:** `91e00fddfc40d97f902c781b0d88eeae3e123b3e`

### P007: Add an explicit lean workflow

- **Files:** `skills\engineering\ask-matt\SKILL.md`, `skills\engineering\implement-lean\SKILL.md`, `skills\engineering\lean-code\SKILL.md`, `skills\engineering\to-spec-lean\SKILL.md`, `skills\productivity\grill-lean\SKILL.md`
- **Reason:** Provide a deliberate path for lean v1 work that trusts documented inputs and avoids speculative hardening without reducing correctness.
- **Upstream behavior:** No lean v1-specific workflow.
- **Local behavior:** Adds `grill-lean` → `to-spec-lean` → `to-tickets` → `implement-lean`, supported by the shared `lean-code` discipline. Keeps the regular workflow as the default.
- **Sync checks:**
  - Check for upstream equivalents and reconcile their behavior with the lean v1 principles.
  - Keep the lean path explicit and the standard flow unchanged as the default.
- **Introduced after commit:** `31869edf9cc6aa8b308dbed454baa652619f78ae`

## Sync checklist

- [ ] Review upstream commits since the last sync.
- [ ] Resolve conflicts while preserving intended local behavior.
- [ ] Review every patch listed above.
- [ ] Check for upstream changes that affect local additions, even without conflicts.
- [ ] Update this document if the patch inventory changes.
