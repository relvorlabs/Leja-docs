---
title: "Property Domain Entities"
sidebarTitle: "Property Domain Entities"
---

# Property Domain Entities

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.
## Physical truth, rights, commercial activity, occupancy, records, and projections

Target domain model only. The canonical application schema is `packages/shared-types/prisma/schema.prisma`; property and business-domain models are absent from the [audited snapshot](../00_Foundation/03_implementation_status.md). The Property Domain Constitution is authoritative. Occupants, applicants, guests, and counterparties can be represented through appropriately scoped participation/contact records without Resident enrolment. Contact information is not proof of identity or authority.

## Physical truth

### Property

The root physical asset or site linked to a Property PIN. It holds physical classification, root location evidence, verification tier, Buildings or Blocks, shared areas, and property-wide condition.

A Property is not org-owned by default and is not soft-deleted merely because a Workspace stops managing it. Workspace visibility comes through ownership, mandates, assignments, and consent.

### Building or Block

An optional structural child of a Property. It groups floors, Units, shared entrances, roofs, lifts, stairs, corridors, utilities, inspections, and maintenance.

### Floor

An optional navigation and structural grouping beneath a Building. Floor is not independently transactable unless a whole floor is represented by a Unit.

### Unit

The atomic independently operable inventory linked to a Unit PIN. Every operational Property has at least one Unit.

A Unit holds physical form, use class, code, size, floor, Rooms, amenities, meters, condition, media, and operational state. It is the normal target for occupancy, agreements, bookings, Offers, Listings, and Unit-specific maintenance.

Unit type describes physical form or use, for example studio apartment, two-bedroom flat, detached-house Unit, hotel room, shop, office, warehouse bay, or event hall. `Short-let` and `Stay` are not Unit types.

### Room or Area

Internal composition of a Unit or shared Property or Building area. It supports dimensions, fixtures, condition, defects, cleaning, inspection, maintenance, and media.

A Room becomes a Unit only when independently operated or transacted.

### Shared Area or Facility

A Property- or Building-scoped area such as compound, gate, roof, pool, lift, corridor, garden, shared parking, or utility plant.

### Property Media

Media references physical scope:

- Property media;
- Building media;
- Unit media;
- Room or Area media.

A Listing selects media but does not own the source record.

## Rights and responsibility

### Ownership Interest

Time-bound relationship between a Personal RIN or BRN and a Property or Unit scope. Supports co-ownership, corporate ownership, unit ownership, ownership shares, and transfers.

### Management Mandate

Time-bound grant of authority from a principal to a Workspace actor. Scope may be Property, Building, selected Units, or named services.

A mandate records authority for management, collection, maintenance, resident administration, sourcing, listing, hospitality, sales, or reporting.

### Representation Mandate

Authority to create or negotiate an Offer, publish Listings, conduct viewings, receive applications, or facilitate a transaction for a precise scope.

### Staff Assignment

Assignment of a Workspace member to work inside an active mandate. Assignment cannot expand mandate authority.

## Commercial activity

### Offer

The commercial proposition over a Property or Unit. It records target, intent, tenure, price, currency, frequency, deposits, fees, available dates, duration rules, eligibility, cancellation terms, negotiation rules, and responsible mandate.

Canonical intents include long-term residential rent, furnished or serviced residence, short-term stay, commercial lease, sale, land sale or lease, event booking, and workspace booking.

### Listing

A channel-specific publication of an Offer. It records headline, description, selected media, display terms, audience, channel, publication state, publisher, and expiry.

One Offer may have multiple Listings. A Listing never duplicates the physical Property or Unit.

### Availability Calendar

Time-based availability for Units used by stays, hotels, venues, and other bookable inventory. It is derived from blocks, reservations, bookings, maintenance, and Offer rules.

## Occupancy and transactions

### Occupancy

A time-bounded relationship between a person or organisation and a Unit. It records occupancy type, dates, state, and source Agreement or Booking.

The deferred Resident audience is not the occupancy relationship. The current application's `Resident` Prisma model is an activation record, not the target Occupancy entity; an occupant does not need that activation record for a professional to manage a valid relationship.

### Agreement

A tenancy, lease, licence, management, sale, or other formal agreement. It references the exact Property or Unit scope, parties, governing location, terms, documents, signing evidence, status, and witnessed events.

### Application

A person's request to proceed under an Offer. It references Offer, Listing source, target Unit or Property, consent, document readiness, derived signals, decision, and timestamps.

### Reservation

A temporary hold on a Unit or bookable time range. It may be linked to a holding deposit and causes the Unit or time range to become unavailable for conflicting commitments.

### Booking

A time-bounded transaction under a short-term stay, hospitality, event, or workspace Offer. It owns booking state, guest or customer, dates, price, security hold, check-in or fulfilment evidence, cancellation, and dispute state.

### Charge and Payment

Charges arise from Agreements, Bookings, deposits, services, or other obligations. Payments satisfy or partially satisfy Charges. They inherit Property and Unit scope through the source obligation.

## Condition and operations

### Inspection

Condition assessment scoped to Property, Building, Unit, Room, or shared area. It records inspector authority, observations, media, outcome, and verification level.

### Maintenance Event

Issue and resolution record at the most precise physical scope. Child events can be aggregated to Property history without contaminating sibling Units.

### Cleaning Event

Operational record for hospitality or managed facilities, scoped to a Unit, Room, or shared area.

### Dispute

Dispute links parties, source Agreement, Booking, Payment, mandate, or service record and the applicable physical scope. Outcomes remain permanent and feed qualified trust signals.

## Status ownership

### Property lifecycle

ACTIVE, UNDER_CONSTRUCTION, INACTIVE, RESTRICTED, DISPUTED, DEMOLISHED, ARCHIVED.

### Unit operational state

VACANT, RESERVED, OCCUPIED, NOTICE_GIVEN, UNDER_MAINTENANCE, BLOCKED, CHECKED_IN, OUT_OF_SERVICE.

### Offer status

DRAFT, ACTIVE, PAUSED, UNDER_OFFER, WITHDRAWN, EXPIRED, COMPLETED.

### Listing status

DRAFT, PENDING_APPROVAL, PUBLISHED, PAUSED, UNPUBLISHED, EXPIRED.

### Application status

STARTED, SUBMITTED, UNDER_REVIEW, ACCEPTED, REJECTED, WITHDRAWN, EXPIRED.

### Booking status

REQUESTED, PENDING_PAYMENT, CONFIRMED, CHECKED_IN, CHECKED_OUT, CANCELLED, NO_SHOW, DISPUTED.

## Presentation projections

### Portfolio

Saved or computed collection of Properties, Units, mandates, ownership interests, assignments, Offers, or records. Portfolio is not a physical parent and does not duplicate source entities.

### Marketplace result

Read model over active Offers and published Listings. Families such as Homes, Stays, Commercial, Events, and Land are presentation filters, not domain entities.

### Overview and reports

Read models derived from source records. Every aggregate declares its scope, period, currency, and source relationship.

### Presence profile

Public or consented projection of professional identity, active mandates, represented property classes, witnessed outcomes, response behaviour, and Listings. It cannot exaggerate mandate scope.

## Invariants

- Every operational Property has at least one Unit.
- Multi-unit occupancy is derived from Unit states.
- Ownership and management are relationships, not copied fields.
- Offer and Listing are separate.
- Listing and Portfolio do not own physical records.
- Media remains attached to physical scope.
- All events preserve the most precise applicable scope.
- Workspace access requires mandate and assignment authority.
- UI category names cannot become persistence entities without a domain reason.
