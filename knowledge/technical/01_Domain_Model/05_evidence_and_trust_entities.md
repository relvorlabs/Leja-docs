---
title: "Trust Graph Entities"
sidebarTitle: "Trust Graph Entities"
---

# Trust Graph Evidence Model

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

This is a target domain model, not a table definition. The canonical application schema is
`packages/shared-types/prisma/schema.prisma`. The [audited application](../00_Foundation/03_implementation_status.md) has no persisted witnessing pipeline and its witness helper is a no-op. The Trust Graph design is an append-only evidence graph; it is not
a single score record or a generic stream of favourable and adverse events.

## Distinct entities

| Entity | Responsibility |
|---|---|
| GraphSubject | RIN, BRN, or Property PIN to which evidence may relate |
| ResidentialContext | The bounded tenancy, mandate, employment chapter, service job, stay, or application |
| Obligation | A measurable promise such as a rent charge, deposit return, invoice, or booking balance |
| Assertion | An attributed claim about a real event |
| EvidenceArtefact | Paystack transaction, agreement, inspection, counterparty confirmation, or other support |
| WitnessConfirmation | The human, organisation, or provider authority that makes an assertion witnessed |
| GraphRelationship | Typed edge such as concerns, occurs-within, satisfies, supports, confirms, challenges, or supersedes |
| ReviewCase | Dispute, fraud review, correction, reversal, resolution, and appeal |
| AccessGrant | Recipient, purpose, signal scope, expiry, policy basis, and revocation |
| DerivedSignal | A versioned, purpose-limited interpretation with input coverage and confidence |

## Assertion and witness requirements

An assertion always names its subject, context where applicable, assertion type,
occurred-at time, asserting authority, evidence class, and idempotency key. It
may reference an obligation but never replaces that obligation. It cannot become
witnessed until the required confirmation is present.

A one-sided operational record is useful without being a witnessed assertion. Confirmation belongs to the precise claim and authorised confirmer; it does not require Resident enrolment. Silence, declined confirmation, a message delivery receipt, or merely uploading a document cannot satisfy that requirement. External participants retain scoped challenge and correction routes, and an unresolved dispute remains visible to any permitted projection.

The confirmation retains its authority type, actor or provider identity,
verification method, decision time, and evidence reference. Provider-confirmed
payment evidence is linked to the unique Paystack provider transaction, not to a
free-text reference. A later correction, challenge, or reversal creates a new
record linked to the assertion; no consumer may mutate the original history.

## Evidence and review state

Evidence classes are explicit: self-asserted, counterparty-confirmed,
organisation-attested, provider-confirmed, independently-corroborated, and
reviewer-resolved. They are not interchangeable. An active dispute, correction,
refund, chargeback, or appeal qualifies a projection and is never silently
collapsed into a boolean score input.

A ReviewCase records the complainant, affected subjects, jurisdiction, notice,
evidence set, reviewer authority, decision, reason, appeal window, outcome, and
links to every assertion it qualifies. Fraud flags are derived only from a
reviewed case; anomaly detection alone is not a fraud finding.

## Derived signals and consent

A DerivedSignal is not source evidence. It contains a named purpose, lens,
model or policy version, input set or query scope, coverage period, confidence,
missing-data statement, reviewer status, and expiration or refresh rule. It can
be shown only where an active AccessGrant and policy permit it.

An AccessGrant is purpose-specific and records the subject, recipient, allowed
signal families, expiry, revocation, access log, and policy basis. It never
grants raw graph export by implication. Revocation blocks future reads while
preserving the audit record of past authorised access.

## Financial graph linkage

Payments use separate PaymentObligation, PaymentIntent, ProviderTransaction,
Allocation, FinancialLedgerEntry, and ReconciliationCase records. A payment
assertion points to those facts. The graph can therefore express that a specific
amount settled a specific obligation at a specific time, or that it was refunded,
reversed, partial, unmatched, or disputed. One value unit cannot satisfy two
obligations.

## Advisory projection

A Leja Score, if later offered, is only a versioned advisory projection over
qualified evidence. It stores its purpose, lens, input coverage, methodology
version, confidence, and explanation. It cannot gate witnessing, replace an
evidence record, or become an unchallengeable universal eligibility decision.
