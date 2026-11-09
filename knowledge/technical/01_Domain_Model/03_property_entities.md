---
title: "Property Domain Entities"
sidebarTitle: "Property Domain Entities"
---

# Property Domain Entities

> **Product authority:**
>
> - [Product Constitution](../../product/00_Foundation/01_product_constitution.md)
> - [Property Domain Constitution](../../product/00_Foundation/06_property_domain_constitution.md)
> - [Contextual authority and assignment filter](../../product/02_Trust_and_Safety/02_contextual_trust_views.md#mandate-and-assignment-filter)
>
> This technical record maps those product rules to conceptual entities. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

## Physical truth, rights, commercial activity, occupancy, records, and projections

Conceptual domain model only. Persistence lives in `backend/prisma`. These definitions do not establish implemented access enforcement. The Property Domain Constitution is authoritative.

## Physical truth

### Property

The root physical asset or site linked to a Property PIN. It holds physical classification, root location evidence, verification tier, Buildings or Blocks, shared areas, and property-wide condition.

A Property is not org-owned by default and is not soft-deleted merely because a Workspace stops managing it. Professional Workspace access to its protected records follows the applicable authority relationship, exact scope, role, approval limits, and purpose-specific consent. Ownership, mandates, and staff assignment are evaluated in their relevant operating contexts rather than imposed as cumulative prerequisites on every actor. External clients retain the permissions of their own supported interactions.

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

Assignment of a current firm member to work within the firm's valid authority and the assignment's exact scope. For delegated work, it remains inside the active mandate. Assignment cannot expand the firm's authority.

## Commercial activity

### Offer

The commercial proposition over a Property or Unit. It records target, intent, tenure, price, currency, frequency, deposits, fees, available dates, duration rules, eligibility, cancellation terms, negotiation rules, and the responsible authority relationship for the operating context.

Canonical intents include long-term residential rent, furnished or serviced residence, short-term stay, commercial lease, sale, land sale or lease, event booking, and workspace booking.

### Listing

A channel-specific publication of an Offer. It records headline, description, selected media, display terms, audience, channel, publication state, publisher, and expiry.

One Offer may have multiple Listings. A Listing never duplicates the physical Property or Unit.

### Availability Calendar

Time-based availability for Units used by stays, hotels, venues, and other bookable inventory. It is derived from blocks, reservations, bookings, maintenance, and Offer rules.

## Occupancy and transactions

### Occupancy

A time-bounded relationship between a person or organisation and a Unit. It records occupancy type, dates, state, and source Agreement or Booking.

A resident or guest describes a person's relationship to the Unit. Recording that relationship does not require or create an account. Resident is retired as a separate product; the Occupancy record remains part of the professional property context.

### Agreement

A tenancy, lease, licence, management, sale, or other formal agreement. It references the exact Property or Unit scope, parties, governing location, terms, documents, signing evidence, status, and witnessed events.

### Application

A person's request to proceed under an Offer. It references Offer, Listing source, target Unit or Property, purpose-specific consent, supplied requirements, document readiness, decision, and timestamps. Any derived view stays within the [current Application's information and authority boundaries](../../product/02_Trust_and_Safety/02_contextual_trust_views.md#principal-or-professional-viewing-an-applicant), retaining source, verification, correction, and dispute status. It does not create a consumer reputation profile or treat missing Leja history as a negative signal.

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

Public or consented projection of professional identity, current authority, represented property classes, witnessed outcomes, response behaviour, and Listings. It cannot exaggerate the scope of that authority or turn historical attribution into current permission.

## Invariants

- Every operational Property has at least one Unit.
- Multi-unit occupancy is derived from Unit states.
- Ownership and management are relationships, not copied fields.
- Offer and Listing are separate.
- Listing and Portfolio do not own physical records.
- Media remains attached to physical scope.
- All events preserve the most precise applicable scope.
- Professional Workspace access to protected scoped records and bounded service participation require the [authority applicable to the actor and action](../../product/02_Trust_and_Safety/02_contextual_trust_views.md#mandate-and-assignment-filter): valid solo mandate, verified Ownership Interest with explicit self-management, staff membership and assignment within the firm's valid authority, or permission for the specific service request or engagement.
- External client interactions use their own relationship-specific record/action permissions, purpose, and appropriate consent. They require no ownership, property mandate, firm membership, or Staff Assignment; they preserve privacy, correction, and dispute rights without granting professional authority, exposing unrelated records, or automatically creating an account. Ordinary account and personal-profile operations likewise do not require property authority or grant it.
- Expiry or revocation ends access granted by the affected relationship while preserving legitimate historical attribution.
- UI category names cannot become persistence entities without a domain reason.
