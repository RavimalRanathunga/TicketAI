# Decision and Change Log

This file records every change to the baseline documents after v1 was approved, so the reasoning behind each change is traceable.

| Baseline document | File |
|---|---|
| MVP requirements specification | [`mvp-spec-v1.md`](./mvp-spec-v1.md) |
| System design and architecture | [`system-design-v1.md`](./system-design-v1.md) |

## How to use this log

1. **Record before or with the change.** Any change to a requirement, scope item, priority, target, ADR, technology choice, data model, API convention or deployment decision in the documents above gets an entry here, in the same pull request as the document edit.
2. **One entry per decision**, even if it touches both documents. Use the next free ID (`DEC-001`, `DEC-002`, …); never reuse or renumber IDs.
3. **Edit the baseline documents in place** and mention the `DEC-` ID in the pull request title or description. This log, not the document body, is the history of what changed and why.
4. **Do not delete entries.** If a decision is reversed, add a new entry that sets the old one to *Superseded* and links both ways.
5. **Not for wording fixes.** Typos, formatting and clarifications that change no meaning do not need an entry.
6. **New major versions.** When the accumulated changes warrant it, publish `mvp-spec-v2.md` / `system-design-v2.md`, keep the v1 files, and list the `DEC-` IDs the new version incorporates.

Relationship to ADRs: the architecture decision records in system design §14 capture the original technical choices. This log captures **changes made after v1**. A change to an ADR is recorded here and the ADR in the document is updated (or marked superseded).

**Statuses:** `Proposed` (under discussion), `Accepted` (approved and applied to the documents), `Rejected` (considered, not applied), `Superseded` (replaced by a later entry).

## Index

| ID | Date | Title | Documents affected | Status |
|---|---|---|---|---|
| — | — | No changes recorded yet | — | — |

*Add one row per entry, newest last.*

---

## Entry template

Copy the block below to the end of this file for each new decision.

```markdown
### DEC-NNN — Short title in plain words

| | |
|---|---|
| **Date** | YYYY-MM-DD |
| **Status** | Proposed / Accepted / Rejected / Superseded by DEC-NNN |
| **Decided by** | Name or role |
| **Documents affected** | `mvp-spec-v1.md`, `system-design-v1.md` (list each) |
| **Related** | Pull request / issue links, related DEC IDs, ADR IDs |

**Change type:** Added / Changed / Removed / Re-prioritised / Clarified-with-impact

**Context.** What happened or was learned that prompted this? (The problem, new information, constraint, or feedback.)

**Decision.** What is now true? State it as a clear, single statement.

**Alternatives considered.** Options rejected and the short reason for each.

**Impact on the documents.** Exactly what was edited, so a reader can find it:

| Document | Section / ID | Before | After |
|---|---|---|---|
| mvp-spec-v1.md | e.g. FR-015 (§7.2) | Should | Must |
| system-design-v1.md | e.g. ADR-008 (§14) | Celery | arq |

**Impact beyond the documents.** Effect on scope, milestones (spec §12), cost (design §16), risks (spec §13), tests or evaluation baselines, existing code. Write "None" if none.

**Follow-ups.** Actions still needed (update tests, re-run evals, new ADR file), each with an owner if known. Write "None" if none.
```

## Entries

*Newest entries are added below this line.*
