---
title: "Leja Stay"
sidebarTitle: "Leja Stay"
---

# Leja Stay

## Status: DEFERRED individual experience

This is retained design context for a possible future Resident experience. It is outside the current build, public navigation, release gates, and commercial offering. Current professional work uses Workspace and its Presence publishing capability without requiring Resident activation. The [Workspace-first decision](../00_Foundation/05_product_decision_register.md#workspace-first-scope) governs any reconsideration.

The permission, evidence, privacy, correction, and dispute principles still constrain records about individuals. They do not depend on launching this application.

## The temporary-accommodation booking experience over Leja's shared property model

Leja Stay is not a standalone physical separate source of truth and not a property type.

The guest-side Resident booking journey in this file is deferred. Current host and operator work remains in [Workspace hospitality operations](../05_Hospitality/01_hospitality_operations.md), including operator-entered Bookings and external guest interactions without Resident activation. Both contexts must reuse the same Units and active short-term accommodation Offers.

```text
Property PIN
  Unit PIN
    short-term stay Offer
      published Listing
        Booking
```

A studio, apartment, house, hotel room, or serviced Unit can participate in Stay without changing its physical identity.

## Host and operator contexts

### Individual host

An individual host operates under a Personal RIN and an active ownership, control, or management relationship for the target Unit.

### Organisation operator

A hotel, guesthouse, serviced-apartment operator, or professional host operates under a BRN, active mandates, staff memberships, and Unit assignments.

Both contexts use the same Property, Unit, Offer, Listing, Booking, Payment, Inspection, and witnessed-event entities. Organisation context adds staff, policies, approvals, and operational reporting; it does not create a second property ontology.

## What the guest sees

The guest sees:

- Listing presentation and selected media;
- exact Offer terms, dates, rates, fees, cancellation rules, and security hold;
- Unit facts, amenities, capacity, and availability;
- permitted Property PIN and Unit PIN condition and maintenance evidence;
- host or operator verification and qualified trust signals;
- check-in reliability and Listing accuracy history;
- anonymised stay and resolution summaries where allowed.

The guest must be able to distinguish physical facts from Offer terms and Listing copy.

## Deferred guest application flow

1. Guest searches Stays within Resident.
2. Results are published Listings of active stay Offers.
3. Guest selects dates and target Unit.
4. Availability is checked against reservations, bookings, maintenance blocks, and calendar rules.
5. Guest submits a Booking Request and required consent.
6. Human or policy-authorised acceptance confirms the Booking.
7. Payment and any security hold follow the payment contract.
8. The Unit becomes reserved for the booked period; unrelated Units remain independent.
9. Check-in changes the Booking to Checked In and the Unit to Checked In for that period.
10. Check-out records condition, releases or disputes the security hold, and returns the Unit to its derived next state.
11. Witnessed events update the guest, host or operator, Property PIN, Unit PIN, Booking, and payment records.

## Booking state

- REQUESTED
- PENDING_PAYMENT
- CONFIRMED
- CHECKED_IN
- CHECKED_OUT
- CANCELLED
- NO_SHOW
- DISPUTED

Booking state is not Property lifecycle and not Listing publication state.

## Unit and time-range availability

Stay availability is time-based. A Unit can be booked for one period and available for another.

Availability derives from:

- Unit operational state;
- active stay Offer;
- reservation and Booking ranges;
- maintenance or compliance blocks;
- minimum and maximum stay rules;
- turnover and cleaning buffers;
- operator calendar policy.

Short Let Active is retired as a Property status. Checked-in occupancy belongs to the Unit and Booking period.

## Check-in and check-out witnessing

Check-in records guest, Unit, Booking, operator or host, confirmation actors, time, and payment-release evidence.

Check-out records Unit and Room condition, damage claims where applicable, cleaning or turnover state, security-hold outcome, disputes, and both-party confirmation.

Condition events attach to the Unit or Room. They may roll up to Property history without contaminating sibling Units.

## Transitional and extended stays

A stay of seven nights or more can create stronger residential-stability evidence, but it remains a Booking unless the parties create a tenancy or licence Agreement.

Duration changes evidence weight; it does not silently change the legal transaction type.

## Repeat booking and trust matching

Repeat booking can be a strong qualified signal for both guest and host. Matching can consider identity verification, relevant witnessed history, budget fit, Unit condition, operator reliability, and consented Trust Fingerprint projections.

AI may rank compatibility and explain trade-offs. It cannot secretly reject a guest, confirm a Booking, release money, decide damage liability, or alter durable records.

## Revenue

Possible future Stay revenue may derive from disclosed booking transaction fees, payment or security-hold processing where separately approved, operator subscriptions, and optional intelligence capabilities. This is not a current Resident pricing offer.

Revenue attaches to Bookings and payment obligations, not to a separate Stay property record.

## Hard rules

- Stay is an experience and Offer family, not a physical entity.
- Every Stay target has a Property PIN and Unit PIN.
- Hotel rooms and individual-host apartments use the same Unit model.
- Listing expiration does not delete Unit history.
- Booking affects the exact Unit and dates, not the entire multi-unit Property.
- Media belongs to Property, Building, Unit, or Room scope and is selected by Listings.
