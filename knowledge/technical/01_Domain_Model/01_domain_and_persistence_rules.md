---
title: "Data Model Doctrine"
sidebarTitle: "Data Model Doctrine"
---

# Data Model Doctrine

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
> - [03 witnessing model](../../product/00_Foundation/03_witnessing_model.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.
## Principles governing every Leja entity and projection

This folder describes target domain entities, relationships, and invariants. The application's canonical persisted schema is `packages/shared-types/prisma/schema.prisma`; `backend/prisma/schema.prisma` is an explanatory placeholder in the [audited snapshot](../00_Foundation/03_implementation_status.md). That snapshot is auth and identity only. Describing Property, financial, service, or evidence entities here does not establish that their tables, modules, or contracts exist. The Property Domain Constitution governs property-related modelling.

The current delivery scope is professional work in Workspace with Presence and approved external-participant access. Resident is retired with no assumed relaunch. Shared source records support current work and participant rights; they must not require a Resident activation row, a Resident session or a second identity. One professional can work with existing external clients and providers without publication, AI, matching or an established witnessed history.

## Rule 0: Separate Model Boundaries

Keep these models distinct and map deliberately:

1. persistence records;
2. domain entities and value objects;
3. application commands and queries;
4. API contract types;
5. presentation read models.

Never expose database rows directly as API or UI truth. A Portfolio card, Marketplace result, dashboard metric or Room Showcase record is a projection, not a persistence parent.

## Rule 1: Property Truth Precedes Organisation Scope

Property, Unit, Room, ownership, mandate, Offer, Listing, Agreement, Booking and Payment are separate records.

A Property is not owned by an organisation merely because an organisation created, manages, represents or can view it.

Professional Workspace access to protected property and relationship records follows the [contextual authority filter](../../product/02_Trust_and_Safety/02_contextual_trust_views.md#mandate-and-assignment-filter), resolving:

- authenticated actor;
- the applicable authority: a valid Management or Representation Mandate, verified Ownership Interest with explicit self-management, or permitted participation in the specific service request or engagement;
- exact Property, Building, Unit, Offer or service scope;
- for staff work, current BRN Membership and a current Staff Assignment within the firm's valid authority; delegated work remains inside its active mandate;
- role, approval, purpose and consent.

These are applicable authority branches, not cumulative prerequisites. A solo professional needs no firm membership or Staff Assignment. Service participation does not grant management authority, applicant access or physical-entry permission; scope, spending, access, acceptance and disclosure remain separate decisions. Expiry or revocation ends the affected current permission while preserving legitimate historical attribution.

Ordinary account and personal-profile operations use their own account permissions. They do not require property authority or grant access to protected records.

Records may carry organisation attribution for indexing, billing or audit without making the organisation their universal owner. Organisation isolation must not erase cross-organisation physical identity or lawful shared relationships.

An external response is not a Workspace session. It uses the appropriate scoped participant reference and proportionate identity and authority assurance for the exact action, source version and purpose. A recorded contact need not have a Personal RIN or subscription. Recording a name, opening a link or knowing a property address does not establish authority, identity verification or consent. See [Identity Entities](02_identity_entities.md) and the [service response contract](06_service_participation_entities.md#external-decisions-confirmation-and-recovery).

## Rule 2: Canonical Physical Hierarchy

```text
Property
  Building or Block, optional
    Floor, optional
      Unit
        Room or Area
  Shared Area or Facility
```

Every operational Property has at least one Unit. Undeveloped land may exist without a Unit until independently transactable inventory is defined.

Unit PIN identifies independently operable inventory. Room or Area normally describes composition. Do not create hotel-only physical identity classes.

## Rule 3: Status Ownership

Status fields live on the entity whose reality they describe:

- Property: physical lifecycle;
- Unit: operational and occupancy state;
- Offer: commercial availability and negotiation;
- Listing: publication;
- Application: Application lifecycle;
- Reservation: hold lifecycle;
- Agreement: contractual lifecycle;
- Booking: guest/time-based transaction;
- Charge and Payment: financial lifecycle;
- mandate and assignment: authority lifecycle.

Never use one generic Property status to represent child Unit occupancy, Offer negotiation, Listing publication or Booking activity.

## Rule 4: Relationships, Not Copied Authority Fields

Ownership, management, representation, Membership and assignment are dated relationships with evidence and scope.

Do not treat `ownerId`, `managerId`, `listingAgentId` or `organisationId` on Property as complete truth.

Historical relationships remain queryable after authority ends. Current access is derived from active relationships.

## Rule 5: Standard Time and Effective Dating

Mutable business records include creation and update timestamps. Relationships, occupancy, Offers, Listings, Agreements, Bookings, pricing and authority also record effective dates or valid periods where required.

Event time, recorded time, provider time and effective time are separate where their difference matters.

## Rule 6: Correction, Supersession and Immutability

Identity issuance, financial entries, witnessed events, signatures, proofs and audit entries are append-only or correction-based.

Incorrect records use correction, supersession, reversal, dispute or migration-provenance records. They are not silently overwritten or deleted.

Physical and business records may be archived or deactivated. A Workspace ending a mandate must not soft-delete the shared Property or Unit identity.

## Rule 7: Location and Safety

The system may securely store exact Property and Unit addresses where operations require them.

Public, list, search, analytics and broadly queryable outputs use approximate location unless a valid transaction, service, inspection, legal or consented purpose justifies more detail.

Apply encryption, access policy, logging, minimisation and staged disclosure. “Not public” does not mean operational systems cannot store the address necessary to manage the Property.

## Rule 8: Media Scope

Media references the physical entity it depicts:

- Property;
- Building;
- Unit;
- Room or Area;
- shared Facility.

Listings select and order source media but do not own it. Inspection or condition media must not disappear when a Listing is unpublished.

## Rule 9: AI Provenance

Any AI-touched review or draft records:

- model/provider and version;
- prompt or task class where permitted;
- structured output;
- evidence references;
- confidence and limitations;
- human reviewer and decision;
- resulting command or event.

AI provenance must not be copied onto a final record in a way that implies AI had legal authority.

## Rule 10: Human or Verified-Provider Confirmation

AI cannot directly create or change consequential truth such as:

- ownership;
- mandate authority;
- final Unit identity;
- Payment confirmation;
- applicant acceptance or rejection;
- reservation or occupancy;
- signed Agreement;
- check-in/check-out;
- deposit deduction;
- fraud or dispute outcome.

The owning application service validates the source version, current authority and the decision required for that operation before accepting a transition. A provider result can establish only the facts covered by that provider's verified contract; it cannot supply unrelated human approval, signature or acceptance.

A source transition commits its applicable domain changes, audit and required outbox effects consistently. Qualified witnessed evidence is additional: it is created only when the precise claim, confirmer, scope and evidence meet the [witnessing contract](../../product/00_Foundation/03_witnessing_model.md). Recording a report, confirming a Payment, inspecting a job, accepting work or approving publication does not automatically establish the other outcomes. Ordinary attributed work remains useful before qualified witnessing; missing required decisions remain pending.

## Rule 11: Atomic Financial Operations

A confirmed financial operation commits its applicable Payment, allocations, Charge effects, audit and required outbox records consistently. It preserves whether its evidence is an authorised human acknowledgement or a verified provider result. Witness qualification is separate; only an eligible qualified assertion adds its witness records and associated effects. No required financial write depends on inventing a witness or a provider transaction for an external payment.

Do not mutate a historical Payment to correct it. Create reversal, refund, reallocation or correction entries.

## Rule 12: Transactional Outbox

External effects such as notifications, webhooks, anchoring, receipts, analytics and billing are emitted through an outbox committed with the source domain transaction.

Consumers are idempotent and reconciled.

## Rule 13: Immutable Usage Ledger

Billing usage is append-only and records meter, quantity, unit, idempotency key, event time, billable flag, cost basis, pricing version, customer context and source capability.

Meter, entitlement, quota, rate limit, provider cost, customer charge and invoice remain separate.

## Rule 14: Blockchain Actions Are Intents

On-chain actions use an idempotent intent state machine and reconciliation against chain state.

Only opaque references, hashes or commitments are anchored. Never put personal data, exact addresses, ownership documents, private media or full business records on-chain.

Anchoring proves integrity, not truth.

## Rule 15: Jurisdiction Awareness

Property location, transaction type and participant context determine applicable templates and rules.

All Nigerian states and FCT must be representable. Future country expansion must not require changing the core Property, Unit, rights, Offer, Listing and transaction ontology.

## Rule 16: Projection and Aggregate Labelling

Every aggregate or read model records or exposes:

- entity and relationship scope;
- period;
- currency where relevant;
- freshness;
- source class;
- correction behaviour.

Examples:

- `18 of 20 Units occupied` is a Property aggregate;
- `Unit A2 is RESERVED` is Unit state;
- `Offer OFF-2 is UNDER_OFFER` is Offer state;
- `Listing LST-5 is PUBLISHED` is Listing state.

## Rule 17: Conflict Prevention

The schema and application invariants must prevent or detect:

- duplicate Property or Unit identity;
- overlapping Agreements or Bookings for the same Unit and period;
- conflicting Reservations;
- Offers that exceed mandate authority;
- Listings without valid Offers;
- staff actions outside assignment scope;
- one child Unit state mutating sibling Units;
- duplicate provider or webhook effects.

## Conventions

- identifiers are collision-resistant, URL-safe and non-enumerable;
- external identifiers are separate from internal primary keys;
- receipt numbers follow the configured organisation and jurisdiction rule;
- enums include only meaningful states and preserve migration strategy;
- status transitions use domain commands, not arbitrary field updates;
- existing hotel-room identifiers, whole-Property occupancy shortcuts, and current-listing-agent fields require explicit migration provenance;
- readiness metadata does not dictate execution order.
