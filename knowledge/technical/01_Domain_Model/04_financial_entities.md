---
title: "Financial Entities"
sidebarTitle: "Financial Entities"
---

# Financial Evidence and Ledger Entities

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
> - [Payment responsibility](../../product/07_Compliance_and_Consent/02_payment_responsibility.md)
> - [Transaction and service fees](../../product/06_Revenue_and_Pricing/03_transaction_and_service_fees.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

Target model only. The canonical application schema is `packages/shared-types/prisma/schema.prisma`; these financial models are not present in the [audited snapshot](../00_Foundation/03_implementation_status.md). Money does not
live in UI state, a GraphQL resolver, or a generic payment status. The financial
model is the source of truth for obligations, sourced payment evidence and its reviewed status,
allocations, fees, refunds, and reconciliation.

Professional payment logging and reconciliation must work for off-platform payments without Resident enrolment or Leja holding funds. Reported value, evidence, review, confirmed value, and reversals remain distinct. Paystack and other provider-specific entities below describe optional approved adapter contracts, not a prerequisite for every record or a claim that collection, settlement, custody, escrow, or provider integration is live.

## Core entities

| Entity | Essential responsibility |
|---|---|
| PaymentObligation | Defines who owes what, to whom, in which property, agreement, booking or service context, under which due and amendment rules |
| PaymentSignal | Sourced report or evidence of a payment, including professional-entered cash acknowledgement, supplied transfer evidence, imported record or verified provider signal; retains submitter, intermediary where applicable, asserted parties, amount, currency, time, source reference and review status |
| Payment | Finance-owned payment record linked to its evidence, parties or scoped participant references, review and confirmation basis; distinguishes authorised human acknowledgement from a verified provider result and retains matching, reversal and dispute state |
| PaymentIntent | Idempotent Leja request for an execution supported by an approved payment adapter; absent when Leja did not initiate that operation |
| ProviderTransaction | Actual provider/account reference, channel, amount, currency, verification result and provider-event history for a supported adapter operation; not fabricated for external cash or transfer evidence |
| PaymentAllocation | Immutable attribution of confirmed net value to one obligation |
| FinancialLedgerEntry | Append-only movement, fee, tax, adjustment, refund, reversal, or provider-cost entry |
| ReconciliationCase | Owned resolution record for unmatched, partial, duplicate, delayed, disputed, or inconsistent activity |
| ReceiptRecord | Numbered representation of reconciled allocations and their verification context |
| UsageLedgerEntry | Append-only customer charge or provider-cost metering with pricing version and idempotency key |

These are conceptual responsibilities, not a mandated table layout or a claim that the application has these models. The financial service owns review and confirmation. A reported payment remains useful for follow-up without changing the obligation balance or becoming a provider-confirmed fact.

## External evidence and optional execution

A professional can record a client's transfer report, receipt or cash acknowledgement against the relevant obligation or job. Preserve whether the record was entered by the professional, supplied by another party or received directly from a verified provider. Retain the original evidence, the recording actor, actual source and any uncertainty; contact entry does not require or create a verified RIN.

An authorised finance operation reviews and reconciles the supported amount, parties and obligation before confirming or allocating value. Human acknowledgement remains human-supplied evidence after review. A screenshot or free-text bank reference does not become provider verification. Unmatched, duplicate, partial, unsupported or disputed value stays explicit. A receipt represents the underlying reviewed allocations and their evidence status; it cannot supply missing confirmation.

Paystack is the selected adapter in the target design, with availability governed by its separately verified execution capability. A PaymentIntent records only an operation Leja actually initiates through that supported adapter; a ProviderTransaction records actual provider evidence received through its verified contract. Neither is a prerequisite for an external payment record. Recording, importing or publishing an existing transaction does not itself move money, establish custody/escrow/settlement, or create a Leja-originated success fee.

## Invariants

- Every monetary amount uses a currency, integer minor-unit representation, and
  explicit rounding policy.
- An obligation has one authoritative outstanding balance derived from immutable
  allocations and permitted adjustments; it is never hand-edited.
- A PaymentIntent may not create more than one active adapter execution request
  for the same idempotency key and economic purpose.
- A ProviderTransaction reference is unique within its provider/account scope;
  repeated callbacks or imports cannot create another allocation of the same value.
- An allocation names one obligation and may not exceed confirmed net value after
  refunds, reversals, and chargebacks. The same value cannot settle two debts.
- Human acknowledgement, provider confirmation, reconciliation, receipt issuance, beneficiary
  entitlement, and merchant settlement are distinct states and timestamps.
- A receipt may be voided or superseded only by linked ledger and audit records;
  its number and historical presentation remain traceable.
- Provider cost and Leja customer charge remain separate from the underlying
  money movement and from each other.
- Every externally retryable evidence submission, provider callback, refund request, reconciliation action, and billable
  usage entry carries an idempotency key and audit attribution.

## Adjustments and reversals

A waiver, approved reschedule, credit note, deposit deduction, refund,
chargeback, provider reversal, or correction is an explicit financial fact with
authority, reason, timestamp, links to its affected entries, and any review
case. It does not overwrite the original obligation, human evidence or provider result. Recording an approved remedy or refund request is not evidence that money was returned; the actual result retains its source and reconciliation state.

## Trust Graph linkage

Financial source records can support attributed assertions before qualified witnessing. Confirmation and reconciliation establish only the financial facts their evidence supports; a qualified witnessed assertion requires its own claim, scope, confirmer and evidence contract. The [evidence graph](05_evidence_and_trust_entities.md) references the source Payment, PaymentSignal, allocation and review records. Provider-specific records are linked only when present.

Permitted views may explain the relevant obligation, outstanding amount, reviewed payment and correction history. They must not reconstruct the retired consumer payment-consistency dimension, a Leja Score, or cross-case applicant, requester or guest reputation. Qualified financial evidence remains useful without a score or institutional acceptance.
