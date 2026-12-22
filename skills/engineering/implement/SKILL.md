---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec, tickets or agreed plan.

For a ticket reference, follow the repository's configured tracker. Fetch the ticket, state its title, and resolve its spec via the tracker's explicit reference, native parent, or local convention. Distinguish no linked spec from a failed lookup. Ask when the ticket, required spec, or scope is unresolved.

Before implementing, record the base for the agreed review range. Use the current commit for new work; agree an earlier base explicitly when the scope includes prior work.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking and focused tests regularly for feedback. Agree and validate the evidence using the sibling [validation-evidence contract](../implement-spec/references/validation-evidence.md), rather than a second receipt format. Own background commands through final exits and cleanup; unfinished execution is not completion.

Once implemented, call the Skill tool with "commit" to commit this work's files to the current branch, leaving unrelated changes out.

Then call the Skill tool with "code-review" over the scoped commits. Supply the recorded base, exact review head, and original ticket, spec or agreed plan defining the scope, without the implementation narrative. Keep independent blind discovery and reconcile afterward using [the findings policy](../code-review/references/findings.md). Repair required findings, record optional/accepted/deferred decisions, verify changed surface and impact, and call the Skill tool with "commit" for the repairs on top. Full blind re-review needs changed invariants, not cosmetic churn.

Accept full required validation only for the final committed identity after review and any repair commits. If that evidence is unavailable, report validation as unresolved. Report validation and remaining scope separately from tracker closure; this skill does not itself close the ticket.
