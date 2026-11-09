---
title: "Trust Graph Entities"
sidebarTitle: "Trust Graph Entities"
---

# Trust Graph Evidence Model

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
> - [03 witnessing model](../../product/00_Foundation/03_witnessing_model.md)
> - [Contextual trust views](../../product/02_Trust_and_Safety/02_contextual_trust_views.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

This is a target domain model, not a table definition. The canonical application schema is
`packages/shared-types/prisma/schema.prisma`. The [audited application](../00_Foundation/03_implementation_status.md) has no persisted witnessing pipeline and its witness helper is a no-op. The Trust Graph design is an append-only evidence graph; it is not
a single score record or a generic stream of favourable and adverse events.

## Distinct entities

| Entity | Responsibility |
|---|---|
| GraphSubject | A person, organisation or precise physical subject referenced by verified RIN/BRN/PIN where established, or by an attributed external participation reference with its actual assurance; exact Unit, job and claim scope remains linked |
| ResidentialContext | The bounded tenancy, mandate, employment chapter, service job, stay, or application |
| Obligation | A measurable promise such as a rent charge, deposit return, invoice, or booking balance |
| Assertion | An attributed claim about a real event |
| EvidenceArtefact | Sourced payment report or provider result, agreement, inspection, counterparty response or other support, preserving submitter and intermediary where applicable |
| WitnessConfirmation | Attributable confirmation of the exact assertion and version by an appropriately assured human, organisation or provider source, qualified under the witnessing contract |
| GraphRelationship | Typed edge such as concerns, occurs-within, satisfies, supports, confirms, challenges, or supersedes |
| ReviewCase | Dispute, fraud review, correction, reversal, resolution, and appeal |
| AccessGrant | Recipient, purpose, signal scope, expiry, policy basis, and revocation |
| DerivedSignal | A versioned, purpose-limited interpretation with input coverage and confidence |

## Assertion and witness requirements

An assertion always names its subject, context where applicable, assertion type,
occurred-at time, asserting actor and authority, claim version, evidence class, and idempotency key. It
may reference an obligation but never replaces that obligation. It cannot become
witnessed until the required confirmation is present.

A one-sided operational record is useful without being a witnessed assertion. An external client or provider can remain an attributed participant without an account or verified RIN. Confirmation belongs to the precise claim and authorised confirmer; it does not require Resident enrolment. Silence, declined confirmation, a message delivery receipt, or merely uploading a document cannot satisfy that requirement. External participants retain scoped challenge and correction routes, and an unresolved dispute remains visible to any permitted projection.

Approval of cost or access, a signature, completion report, inspection, contractual acceptance, payment confirmation and permission to publish are distinct decisions or evidence. No one result automatically supplies the others. An ordinary source transition and its audit/outbox records need not create a witnessed event. Required source decisions remain pending when missing; optional corroboration is not a substitute.

The confirmation retains its authority type, actor or provider identity,
verification method, exact covered scope/version, decision time, and evidence reference. A verified provider result links its actual provider record; an external human acknowledgement links its attributed source evidence instead. A free-text reference never becomes a provider confirmation. A later correction, challenge, or reversal creates a linked record; no consuming view may silently rewrite the original history.

Supported external requests follow the [service response contract](06_service_participation_entities.md#external-decisions-confirmation-and-recovery), including action-specific assurance, limited disclosure, expiry, forwarded or wrong responders, duplicate submissions, superseded versions, partial responses and practical support. Repeated submissions are not independent witnesses. These target controls do not assert that an external response endpoint exists.

## Evidence and review state

Evidence classes are explicit: self-asserted, counterparty-confirmed,
organisation-attested, provider-confirmed, independently-corroborated, and
reviewer-resolved. They are not interchangeable. An active dispute, correction,
refund, chargeback, or appeal qualifies a projection and is never silently
collapsed into a boolean score input.

Corrections and restrictions qualify affected derived results and Leja-controlled publications. They do not guarantee deletion, recall or automatic updating of a downloaded or independently published external copy. Immutable provenance does not cancel lawful retention, privacy or correction duties.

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

Payments use the [financial source model](04_financial_entities.md): PaymentObligation, sourced PaymentSignal, reviewed Payment, PaymentAllocation, FinancialLedgerEntry and ReconciliationCase responsibilities remain separate. An assertion points to the actual evidence and its reviewed meaning. PaymentIntent and ProviderTransaction are linked only for an actual supported adapter operation; external payments do not require invented provider records.

The graph can explain which amount was reported or confirmed against which obligation, by what source, at what time, and whether it was partial, unmatched, refunded, reversed or disputed. One value unit cannot satisfy two obligations. Financial confirmation does not itself prove job acceptance or qualified witnessing.

## Qualified views and retired scoring

The consumer Trust Fingerprint, its former dimensions and Leja Score are not current implementation instructions. They must not return as a renamed professional score, cross-case applicant/requester/guest profile or hidden eligibility decision. See the [retirement boundary](../../product/09_Trust_Fingerprint/01_trust_fingerprint_overview.md).

Current views may explain legitimately permitted professional work or current-case evidence with source, scope, period, coverage, uncertainty and correction status. Derived interpretation is separate from source evidence. A missing account, thin history, non-response or dispute is not automatically adverse evidence. Institutional computation has its own product and release gate; ordinary professional work requires neither a score nor third-party recognition.
