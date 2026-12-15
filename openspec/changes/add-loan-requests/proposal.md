# Proposal

## Why

The registrar's office of the Riverside Regional Museum receives requests from other institutions to borrow works from the collection. Today these requests arrive and are tracked with paper files, spreadsheets and email, so it is hard to see which requests are pending, whether they respect the museum's lending rules, and what was decided. The museum needs one place where borrowers submit requests and the head of the registrar's office decides on them.

## What Changes

- Borrowing institutions can submit a loan request for one or more works of the museum's collection, stating the exhibition and the loan period.
- Only museums, foundations and public institutions can submit loan requests; other kinds of institutions cannot.
- A loan request must arrive at least thirty days before the opening of the exhibition.
- The requested loan period cannot exceed six months.
- The head of the registrar's office reviews each pending request and either approves it or refuses it.
- Every request has a visible status (pending, approved, refused) so the borrower and the registrar's office know where it stands.

## Capabilities

### New Capabilities
- `loan-requests`: Submission of loan requests by borrowing institutions, the lending rules a request must satisfy (eligible institution types, minimum notice before the exhibition opening, maximum loan duration), and the approval or refusal of each request by the head of the registrar's office.

### Modified Capabilities
<!-- None: this is the first capability of a greenfield project. -->

## Impact

- New system; there is no existing code or specification to change.
- Replaces part of the current paper, spreadsheet and email handling of incoming loan requests.
- People involved: borrowing institutions (submit requests) and the head of the registrar's office (decides on requests).

## Assumptions

These points were not stated by the client and are assumed for this proposal. They are kept out of the specs until confirmed.

- A request concerns works of the Riverside Regional Museum only (the museum lends; it does not borrow through this process).
- A request that breaks a lending rule (ineligible institution, less than thirty days of notice, more than six months) is not accepted for review, rather than being accepted and left for the head of the registrar's office to refuse.
- The loan period is the period between the date the works leave the museum and the date they return to it.
- Only the head of the registrar's office approves or refuses requests; nobody else decides on them.
- A decision is final: an approved or refused request does not change status again within this change.

## Open Questions

To confirm with Elena:

1. Is the thirty-day notice a strict rule (late requests are rejected) or a recommendation (late requests are accepted but the head of the registrar's office may refuse them)? The client said requests "should" arrive thirty days before.
2. From which date is the six-month maximum counted: departure of the works from the museum, exhibition opening, or another date? And until when: return of the works, or exhibition closing?
3. How does the museum know an institution's type (museum, foundation, public institution)? Does the borrower declare it, or does the registrar's office verify it?
4. What information must a loan request contain (contact person, exhibition title and venue, opening and closing dates, list of works, insurance, transport, facility report...)?
5. Can one request cover several works? Can the head of the registrar's office approve some works and refuse others in the same request?
6. Must a refusal state a reason? Is the borrower informed of the decision, and how?
7. Can a borrower withdraw or modify a request after submitting it?
8. Can the head of the registrar's office ask the borrower for more information before deciding? Is there a deadline for the decision?
9. Is anyone else (curators, conservators, the director) consulted or required to agree before a request is approved?
10. Are there works that can never be lent, or works already on loan for the same period?
