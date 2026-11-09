---
title: "Resident Application Architecture"
sidebarTitle: "Resident Application"
---

# Resident Application Architecture

> **DEFERRED REFERENCE.** This is not a current build, deployment, onboarding, or release requirement. Current professional work and service delivery must succeed without Resident. These flows describe what a later, explicitly approved individual projection could do. The [source audit](../00_Foundation/03_implementation_status.md) separately records existing Resident code and the uncompleted isolation work.

> **Product authority:**
> - [02 surface model](../../product/00_Foundation/02_surface_model.md)
> - [01 resident overview](../../product/04_Resident/01_resident_overview.md)
>
> This record implements those product truths without creating Resident-owned copies of shared records.

## Scope

If reactivated by an explicit product decision, Resident could present individual identity, residential records, property discovery, Applications, stays, payments, communication, consent, correction, and AI-assisted explanation. Current provider operations and market visibility belong to [Workspace service delivery](../../product/03_Workspace/07_service_delivery.md) and Presence.

The Resident frontend renders authorised application operations from the same backend core used by Workspace and Admin.

It does not own identity, Property, Application, Agreement, Booking, Payment, communication, consent, maintenance, dispute, or evidence truth.

## Application boundaries

- Identity operations claim and review Personal RIN and assurance state.
- Residential operations present purpose-limited Agreements, Bookings, occupancy, Charges, Payments, deposits, maintenance, exits, disputes, and resolutions.
- Property-consumer operations handle discovery, saves, viewing requests, Applications, Bookings, and purchase enquiries over Property, Unit, Offer, and Listing truth.
- A future individual service view may expose only the participant's permitted part of existing service requests, quotes, acceptance, completion evidence, Payment context, review, and resolution. It must not replace the current Workspace service owner or become a prerequisite for a provider or requester.
- Consent operations grant, inspect, expire, revoke, and audit purpose-limited access.
- Intelligence operations explain scoped records and prepare actions through governed tools.

## Shared-record flows

### Listing to Application

Resident discovery reads an authorised publication produced from Workspace Offer and Listing records. Submitting an Application creates one Pipeline record. Workspace receives an authorised professional view; Resident receives the applicant view.

### Agreement and occupancy

Resident review or signature acts on the Agreement created through the shared agreement capability. Occupancy starts only through the authorised source workflow and affects the exact Unit and period.

### Maintenance

A Resident maintenance request creates one operations record with exact physical scope. Workspace coordinates assignment, approval, provider work, inspection, and resolution. Resident sees the permitted status and may confirm or dispute the outcome.

### Payment

Resident may initiate payment or submit evidence. A provider result, reconciliation process, or authorised review produces one confirmed Payment. Resident and Workspace read the same financial outcome through different projections.

### Communication

Resident conversation views and Workspace Communications views use one contextual thread. Channel transport does not create a separate canonical conversation.

## API contracts

First-party screens may use GraphQL for composed views. Resolvers call application services and enforce the same identity, relationship, authority, consent, scope, and state rules as every other entry point.

Asynchronous operations expose pending, failed, disputed, corrected, cancelled, and completed states. A request submission, external redirect, message, or workflow result is not confirmation of the source outcome.

## Identity and privacy

Authentication accounts and Personal RIN remain separate.

Queries return the minimum information required for the current participant and purpose. Exact addresses, unrelated Applications, private searches, raw counterparty evidence, internal firm discussion, and sibling Unit records remain outside the response unless explicitly authorised.

A Workspace professional acting through Resident remains one person, but firm authority and firm memory do not automatically enter the individual Resident context.

## Resident intelligence and memory

Ask Leja may use current page context, permitted source records, temporary conversation state, explicit personal preferences, and consented memories.

It must not:

- treat chat history as permanent domain truth;
- expose firm-owned memory or confidential records;
- make missing history adverse evidence;
- turn a private AI conversation into shared communication without deliberate user action;
- perform consequential source transitions without the required human or provider authority.

Personal memory entries retain purpose, provenance, scope, confidence where inferred, correction, expiry, and deletion or restriction behaviour where applicable.

## Trust Fingerprint

Resident receives contextual Trust Fingerprint views with source coverage, evidence depth, freshness, direction, uncertainty, disputes, and correction routes. There is no universal score ladder.

## Booking and service boundaries

Availability is derived from Unit commitments and the requested period. A Booking affects its Unit and date range, not a whole multi-unit Property.

Payments, holds, refunds, payouts, custody, and escrow follow separately approved product and technical capabilities. Resident presentation must not imply a capability that is only planned or represented by a provider redirect.

## Implementation status

The audience and its new capability work remain DEFERRED. This reference is not evidence that Resident isolation has already been implemented, that existing routes have been removed, or that these flows are live. Existing identities, activation records, source history, and participant rights need explicit migration/compatibility treatment as described in the [source audit](../00_Foundation/03_implementation_status.md).
