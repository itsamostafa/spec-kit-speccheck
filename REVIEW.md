# Payment retry review

**Blocked** · specs/001-retry/spec.md · manual review using the installed Codex skill

Source: [SpecCheck at 6142e5c](https://github.com/itsamostafa/spec-check/tree/6142e5c68e7c1c645289181668aab01142ef92c8). In an isolated copy, combine the sample story from review.js with the first Markdown example in rich.jsx. This is a test of the product's documented checkout example, not a live gateway.

| Source heading | Decision | Existing scenario | Gap |
| --- | --- | --- | --- |
| Successful payment already received | Show confirmed order without another charge | Success response lost | Covered |
| Safe retry | Allow a new attempt on confirmed failure | Retry after failure | How current must confirmation be? |
| Pending payment | Hold submission | Unknown status on checkout | Covered |
| Duplicate requests | Process one eligible attempt | Double click | Covered |
| Recovery | Reconcile before retry | Return after lost connection | Source of truth unconfirmed |

### Owner question

“Assumptions to confirm” leaves the authoritative order status open. If a failure is displayed but a success arrives before Retry is processed, does the last displayed result authorize the attempt, or must a fresh authoritative result be obtained? A stale failure could lead to a second charge. Clarify which state is final and which source governs the transition. This is a hypothetical race, not an observed defect.

### Proposed scenario

Given a retry lost its response and the shopper returns, when reconciliation confirms the previous payment succeeded, then show the confirmed order without another charge. This combines Recovery and Successful payment already received. The conflicting-status scenario needs an owner decision first.

**Next action:** record the authority and finality rule before planning retry behavior.
