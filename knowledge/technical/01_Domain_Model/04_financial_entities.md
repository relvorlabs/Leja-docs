---
title: "Financial Entities"
sidebarTitle: "Financial Entities"
---

# Financial Evidence and Ledger Entities

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

Target model only. The canonical application schema is `packages/shared-types/prisma/schema.prisma`; these financial models are not present in the [audited snapshot](../00_Foundation/03_implementation_status.md). Money does not
live in UI state, a GraphQL resolver, or a generic payment status. The financial
model is the source of truth for obligations, Paystack-confirmed value,
allocations, fees, refunds, and reconciliation.

Professional payment logging and reconciliation must work for off-platform payments without Resident enrolment or Leja holding funds. Reported value, evidence, review, confirmed value, and reversals remain distinct. Paystack and other provider-specific entities below describe optional approved adapter contracts, not a prerequisite for every record or a claim that collection, settlement, custody, escrow, or provider integration is live.

## Core entities

| Entity | Essential responsibility |
|---|---|
| PaymentObligation | Defines who owes what, to whom, in which residential context, under which due and amendment rules |
| PaymentIntent | Idempotent Leja request to collect a defined value through Paystack |
| ProviderTransaction | Immutable Paystack reference, channel, amount, currency, verification result, and provider-event history |
| PaymentAllocation | Immutable attribution of confirmed net value to one obligation |
| FinancialLedgerEntry | Append-only movement, fee, tax, adjustment, refund, reversal, or provider-cost entry |
| ReconciliationCase | Owned resolution record for unmatched, partial, duplicate, delayed, disputed, or inconsistent activity |
| ReceiptRecord | Numbered representation of reconciled allocations and their verification context |
| UsageLedgerEntry | Append-only customer charge or provider-cost metering with pricing version and idempotency key |

## Invariants

- Every monetary amount uses a currency, integer minor-unit representation, and
  explicit rounding policy.
- An obligation has one authoritative outstanding balance derived from immutable
  allocations and permitted adjustments; it is never hand-edited.
- A PaymentIntent may not create more than one active Paystack collection request
  for the same idempotency key and economic purpose.
- ProviderTransaction reference is unique across Leja.
- An allocation names one obligation and may not exceed confirmed net value after
  refunds, reversals, and chargebacks. The same value cannot settle two debts.
- Provider confirmation, reconciliation, receipt issuance, beneficiary
  entitlement, and merchant settlement are distinct states and timestamps.
- A receipt may be voided or superseded only by linked ledger and audit records;
  its number and historical presentation remain traceable.
- Provider cost and Leja customer charge remain separate from the underlying
  money movement and from each other.
- Every provider callback, refund request, reconciliation action, and billable
  usage entry carries an idempotency key and audit attribution.

## Adjustments and reversals

A waiver, approved reschedule, credit note, deposit deduction, refund,
chargeback, provider reversal, or correction is an explicit financial fact with
authority, reason, timestamp, links to its affected entries, and any review
case. It does not overwrite the original obligation or provider result.

## Trust Graph linkage

Financial records generate witnessed assertions only after the relevant
confirmation and reconciliation criteria are met. The graph stores the
qualified facts and their evidence, while a consented lens may later interpret
payment consistency or another narrow pattern. No financial entity writes a
universal reputation score.
