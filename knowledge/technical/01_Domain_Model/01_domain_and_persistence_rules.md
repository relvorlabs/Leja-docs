---
title: "Data Model Doctrine"
sidebarTitle: "Data Model Doctrine"
---

# Data Model Doctrine

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.
## Principles governing every Leja entity and projection

This folder describes target domain entities, relationships, and invariants. The application's canonical persisted schema is `packages/shared-types/prisma/schema.prisma`; `backend/prisma/schema.prisma` is an explanatory placeholder in the [audited snapshot](../00_Foundation/03_implementation_status.md). That snapshot is auth and identity only. Describing Property, financial, service, or evidence entities here does not establish that their tables, modules, or contracts exist. The Property Domain Constitution governs property-related modelling.

The current delivery scope is Workspace with Presence and approved external-participant access. Domain records must not require a Resident activation row, a Resident session, or a second identity. A future Resident projection may reuse them only under its own relationship, purpose, and access rules.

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

Workspace access is resolved through:

- authenticated actor;
- BRN Membership where applicable;
- Ownership Interest, Management Mandate or Representation Mandate;
- exact Property, Building, Unit, Offer or service scope;
- Staff Assignment;
- role, approval, purpose and consent.

Records may carry organisation attribution for indexing, billing or audit without making the organisation their universal owner. Organisation isolation must not erase cross-organisation physical identity or lawful shared relationships.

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

The flow is candidate/review → authorised confirmation or verified provider result → atomic domain update and witnessed event.

## Rule 11: Atomic Financial Operations

A confirmed financial operation commits its Payment, allocations, Charge effects, audit entry, witnessed event and outbox event consistently.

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
