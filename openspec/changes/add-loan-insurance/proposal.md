# Proposal

## Why

A lent work leaves the museum's walls. The museum needs to know that it is insured, and that the museum is paid if the work is damaged or lost. Today the declared values and insurance certificates are kept in paper files and email. Nobody checks in one place that each valuable work is covered before it travels. The museum needs each work's declared value and its insurance certificate recorded with the loan. It also needs to see which works of an approved loan can travel.

## What Changes

- For each work of an approved loan, the borrower declares a value in euros.
- The borrower insures each lent work for the value it declares. It sends an insurance certificate that names the Riverside Regional Museum as beneficiary.
- A certificate that does not name the museum as beneficiary is not accepted.
- A certificate that covers a work for less than its declared value is not accepted for that work.
- A work declared at less than ten thousand euros can travel without insurance.
- A work declared at ten thousand euros or more can travel only once an accepted certificate covers it.
- For each work of an approved loan, the registrar's office can see whether it can travel. If it cannot yet travel, the office sees why: value not declared, or certificate missing.

## Capabilities

### New Capabilities
- `loan-insurance`: The value declared for each lent work, the insurance certificates the borrower sends for those works, the rules a certificate must satisfy, and whether each work of an approved loan can travel as far as insurance is concerned.

### Modified Capabilities
<!-- None: the rules in `loan-requests` and `loan-extensions` do not change. Insurance concerns works of a loan whose request has already been approved. -->

## Impact

- Builds on the `loan-requests` capability. Insurance applies to the works, identified by inventory (barcode) number, of a loan whose request has the status "approved".
- Interacts with `loan-extensions`: an approved extension changes the loan's return date, which may affect the insurance period (see Open Question 5). This change does not modify extensions.
- People involved: borrowing institutions, which declare values and send certificates, and the registrar's office, which checks whether works can travel.
- Replaces the paper and email tracking of declared values and insurance certificates.

## Assumptions

The client did not state these points. They are assumed for this proposal and kept out of the specs until confirmed.

- "The value it declares" is read literally: the **borrower** declares the value of each work (see Open Question 1).
- The value is declared after the loan request is approved, for each work of the loan, not in the loan request itself. This leaves `loan-requests` unchanged.
- Values are in euros. The ten-thousand-euro threshold is strict: a work declared at exactly 10,000 € must be insured.
- One certificate may cover several works of the same loan. For each work it covers, it states the insured amount.
- "Insures for the value it declares" means the insured amount must be at least the declared value. A higher insured amount is accepted.
- A work under the threshold may still be covered by a certificate if the borrower chooses. A certificate is never required for it.
- A work with no declared value cannot travel. Without a value, the system cannot tell whether the work is under the threshold. The spec includes this as the only safe reading of the threshold rule.
- "Can travel" is a status the system shows for information. The system does not record the actual departure of works, so it cannot block it.
- Who records the certificate in the system (the borrower or the registrar's office on receipt) is left open. The spec says the borrower sends it.

## Open Questions

To confirm with Elena:

1. Who declares the value of a work: the borrower, or the museum (the usual practice for an agreed value)? Can the museum dispute or correct a value the borrower declares?
2. When must the value be declared and the certificate sent: with the loan request, after approval, or by a set number of days before the works travel? Is a loan request refused, or an approval withdrawn, if no certificate arrives?
3. Is the ten-thousand-euro threshold per work, or for the loan as a whole? For example, three works at 5,000 € each.
4. Must the insurance cover the whole time the work is away ("nail to nail": packing, both journeys and the exhibition), or only the loan period? Must the certificate state its period of cover?
5. When an extension is approved, must the borrower send a new or updated certificate covering the new return date? Can the work stay on loan until it arrives?
6. Must the insurer meet any conditions, such as an approved insurer, or a waiver of the insurer's right to recover from the museum? Is a state indemnity scheme acceptable instead of commercial insurance for public institutions?
7. Does the registrar's office check and accept each certificate, or is it accepted as soon as it is recorded? Can a certificate be rejected for other reasons than those stated?
8. Does a work under ten thousand euros travel at the museum's risk, under the museum's own policy, or entirely at the borrower's risk?
