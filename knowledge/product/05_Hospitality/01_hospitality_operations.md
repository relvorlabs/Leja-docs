---
title: "Hospitality and Commercial Operators"
sidebarTitle: "Hospitality Operators"
---

# Hospitality Organisation Operations
## Hotels, guesthouses, serviced apartments, and formal operators on the shared property model

Hospitality operators use Workspace within the same Leja product. Their public showcase is a permitted projection of operator activity and inventory.

Operator work must remain useful without a separate consumer application or guest subscription. Staff may record authorised external enquiries, Bookings, guest communication, check-in, cleaning, and service work, while preserving the source and confirmation status. Resident and its consumer booking experience are retired. This does not remove professional hospitality operations or the rights of external guests.

An operator may keep existing booking channels, website, brand, and providers. A recorded external Booking or calendar import is not automatic synchronization with those channels. Each supported integration must disclose its direction, update limits, failure state, and reconciliation responsibility.

A registered operator has a BRN, staff memberships, mandates, policies, and operational reporting. An individual host may operate under a Personal RIN. Both use the same Property, Unit, Offer, Listing, Booking, Payment, Inspection, and witnessed-event entities.

## Physical model

```text
Property PIN
  Building or Wing, optional
    Unit PIN
      Room or Area
```

For hospitality inventory, the independently bookable hotel room or suite is a Unit. The older hotel-only `hotel-only room identity` term is replaced by Unit PIN.

A bathroom, bedroom zone, kitchenette, or sitting area inside a suite remains a Room or Area unless independently bookable.

Unit PIN accumulates Unit-scoped condition, maintenance, inspections, cleaning, bookings, check-in and check-out, disputes, media, and witnessed outcomes.

## Organisation authority

A hospitality Organisation operates through:

- BRN and verification;
- Ownership Interests or Management Mandates;
- Unit-scoped hospitality authority;
- staff memberships and assignments;
- approval and financial permissions;
- opereview and cancellation policies.

An operator may manage selected Units in a mixed-use Property without managing every Unit or owning the Property.

## Hospitality Offer

A hospitality Offer defines:

- target Unit;
- nightly, weekly, or extended-stay terms;
- occupancy capacity;
- rate and included services;
- taxes and fees;
- minimum and maximum stay;
- cancellation and refund rules;
- security hold;
- check-in and check-out windows;
- disclosed eligibility and access requirements;
- availability calendar;
- responsible mandate.

The Unit remains physically the same if the operator later offers it for a monthly serviced residence or pauses it for maintenance.

## Listing and branded showcase

A Listing publishes an Offer. A hotel or operator showcase is a branded presentation projection over:

- Organisation identity and verification;
- Property and Building context;
- active Offers;
- published Listings;
- Unit media and specifications;
- allowed Unit PIN condition and maintenance evidence;
- availability calendars;
- operator response and resolution patterns.

The showcase is not a duplicate inventory store. Listings select Property, Building, Unit, and Room media by reference.

## Booking and availability

Bookings target a Unit and time range.

Availability derives from:

- Unit operational state;
- reservation and Booking ranges;
- maintenance or out-of-service blocks;
- cleaning and turnover buffers;
- active Offer rules;
- operator calendar policies.

A Booking reserves only the target Unit and dates. Other Units remain independent.

## Check-in and check-out

Check-in records Booking, Unit, the guest or external participant reference, an existing Personal RIN where legitimately linked, operator BRN or host RIN, confirming staff member, timestamp, and the relevant payment evidence. A guest without a Leja account is not silently activated as a Resident. A recorded payment status is not proof that Leja holds or releases money.

Check-out records Unit and Room condition, cleaning state, damage claim where applicable, security-hold outcome, dispute status, and confirmation actors.

The resulting events attach to the precise Unit and can be summarised at Property or Organisation level without erasing source scope.

## Cleaning, inspection, and maintenance

- Property or Building records cover common areas, roofs, lifts, utility systems, entrances, and shared facilities.
- Unit records cover room readiness, appliances, Unit entrance, meters, and whole-Unit condition.
- Room records cover walls, fixtures, bathrooms, sleeping areas, and defects.

Cleaning records belong to Unit, Room, or shared-area scope. They are not one generic hotel score.

## Hospitality dashboard

The operator dashboard is a derived view over authorised Units, Offers, Listings, Bookings, payments, cleaning, maintenance, staff assignments, and alerts.

Useful views include:

- current, seven-day, and thirty-day occupancy;
- availability and out-of-service inventory;
- revenue by Unit, Unit type, Offer, and period;
- check-in and check-out work list;
- cleaning and turnover readiness;
- condition and maintenance trends;
- Booking and cancellation patterns;
- outstanding guest information, approvals, or unresolved Booking matters within the operator's authority;
- staff activity and approval work list;
- Unit-level anomalies and repeated disputes.

The dashboard must not imply authority over Units outside the Organisation's mandate.

## Guest requirements and decision support

Operators may state appropriate requirements for specific Offers. The product must distinguish a disclosed term, operational requirement, decision policy, and applicable legal restriction. Recording a preference does not establish that it is lawful or justify collecting unrelated personal history.

The former consumer Trust Fingerprint, residential-stability dimensions, and guest reputation scoring are retired. Current work uses the information needed for the Booking, its source and status, and relevant operational evidence. A missing account or thin history is not adverse evidence.

Optional, separately supported AI may organise permitted Booking information or identify conflicts for human review. It cannot silently reject a guest, confirm a Booking, release funds, or decide a dispute. The ordinary operator workflow does not require AI or a new consumer audience.

## Transitional and extended stays

Extended stays remain Bookings unless a separate tenancy or licence Agreement is created. Duration can affect applicable terms and operational policy without silently changing the transaction type or generating a consumer stability score.

## Relationship graph

```text
BRN -> Management Mandate -> Property or Units
BRN -> Membership -> Staff Assignment
Property PIN -> Unit PINs
Unit PIN -> Offers -> Listings
Unit PIN -> Bookings -> Guest reference (Personal RIN when legitimately linked)
Booking -> Charge -> Payment
Unit PIN -> Inspection, Cleaning, Maintenance, Dispute
Showcase -> derived presentation of Organisation, Property, Units, Offers, and Listings
```

## Revenue

Professional packaging may include operator subscriptions, approved showcase capabilities, and authorised intelligence. Booking fees or payment-processing economics require separately supported and disclosed transaction capabilities; merely logging an external booking or payment does not establish that service. Revenue attaches to the relevant released capability and usage records.

## Hard rules

- Hotel room and apartment inventory share Unit PIN.
- Hospitality is an opereview context, not a new Property type hierarchy.
- Showcase is a projection, not an inventory separate source of truth.
- Booking state is separate from Unit state, Offer state, and Listing state.
- Organisation authority comes from ownership or mandate.
- All metrics and events preserve Unit and mandate scope.
