---
title: "Property and Unit Identity Liability"
sidebarTitle: "Property Identity Liability"
---

# Property PIN and Unit PIN Liability
## What Leja witnesses, what Leja may verify, and what Leja must never imply

Read the Property Domain Constitution before this file.

---

## Core Distinction

**Witnessing** records that an identified actor made a claim, supplied evidence, accepted authority, performed an action, or confirmed an outcome.

**Verification** independently confirms a defined claim using an authorised method or provider.

Leja may verify identity, payment-provider results, document integrity, inspection outcomes, licences, or other bounded claims where the method and authority are explicit. Leja does not become a land registry or guarantee title simply because it witnesses ownership evidence.

---

## Property PIN Issuance

Property PIN identifies the root physical Property or site.

Issuance records:

1. claimant identity;
2. root Property location and description;
3. ownership or control claim;
4. submitted evidence and integrity hash;
5. initial Ownership Interest claim;
6. verification tier;
7. actor, timestamp, and witnessed issuance event;
8. optional mandate request or acceptance.

Agent initiation does not create durable ownership, management, or representation authority.

Leja does not, by default:

- certify title authenticity;
- guarantee that the claimant owns the Property;
- confirm freedom from encumbrances;
- resolve competing ownership claims;
- replace state land registries;
- provide title insurance;
- confirm that every described Unit legally exists as a cadastral parcel.

---

## Unit PIN Issuance

Unit PIN identifies independently operable inventory beneath Property PIN.

Issuance records:

- parent Property PIN;
- optional Building, Block, and Floor;
- Unit code, form, use, size, and boundaries;
- evidence that the Unit exists and is independently occupiable, rentable, bookable, sellable, or managed;
- initial condition and media evidence;
- creating actor and authority;
- verification state.

Unit PIN does not independently prove legal subdivision, strata title, planning approval, hotel-room licensing, or saleability unless an authorised source verifies that specific claim.

The former hotel-only hotel-only room identity migrates to Unit PIN. Ordinary internal rooms use Room or Area IDs.

---

## Required Notice

```text
LEJA PROPERTY AND UNIT IDENTITY — IMPORTANT NOTICE

A Leja Property PIN or Unit PIN records a physical identity and the claims,
evidence, authority, transactions, condition records, and witnessed events
associated with it.

Unless an authorised verification result explicitly states otherwise, Leja does not:

• certify legal title;
• guarantee ownership;
• confirm that title is free from encumbrances or competing claims;
• replace a State Land Registry, survey authority, planning authority, court,
  hospitality regulator, or licensed legal professional;
• provide title insurance;
• guarantee that Listing or Offer information remains current.

Prospective buyers, residents, guests, lenders, and institutions must perform
appropriate legal, physical, financial, planning, licensing, and transaction
due diligence for their purpose.

A Property PIN is not a Listing. A Unit PIN is not proof of title. An Offer is
not ownership. A Listing Publication is not verification.
```

---

## Ownership Claims and Fraud

If a claimant submits false evidence, Leja preserves:

- claimant identity;
- actor and organisation context;
- Property and Unit scope;
- document or evidence hash;
- submission time;
- verification attempts;
- mandate or representation context;
- dispute, correction, and outcome.

This creates an attributable evidence trail. It does not shift the claimant’s fraud liability to Leja, but Leja remains responsible for its own representations, controls, negligence, data handling, and any verification service it explicitly promises.

Leja must not use absolute language such as “the fraud liability is theirs, not Leja’s” in customer-facing legal terms. Liability allocation depends on law, contract, facts, negligence, statutory duty, and provider conduct.

---

## Title, Ownership, and Control

The knowledge model distinguishes:

- **title evidence**, such as deed, certificate, survey, allocation, probate, or registry output;
- **Ownership Interest**, the claimed or verified relationship between an actor and Property or Unit scope;
- **control**, a broader legal or operational authority;
- **Management Mandate**;
- **Representation Mandate**;
- **Staff Assignment**.

A Listing, payment, occupancy, Property record creation, or organisation membership must not be presented as title or full management authority.

---

## What Property PIN Provides

Property PIN can provide a durable root for:

- existence and location evidence;
- ownership-claim and ownership-transition history;
- Buildings, Blocks, shared Areas, and Facilities;
- Property-wide condition, inspection, maintenance, and disputes;
- Unit structure;
- scoped representation and management history;
- explicitly labelled aggregates derived from Unit records;
- witnessed events with original scope preserved.

Property PIN does not carry one universal commercial or occupancy state for a multi-unit Property.

Correct presentation:

- “18 of 20 Units occupied”;
- “2 Units have active rental Offers”;
- “1 Unit is reserved”;
- “Listing LST-4 is published for Unit A2”;
- “the Building roof has an unresolved maintenance event.”

Incorrect presentation:

- “the Property is OCCUPIED” when child Units differ;
- “the Property is UNDER_OFFER” because one Unit has a holding deposit;
- “the Property is SHORT_LET_ACTIVE” because one hotel room is checked in.

---

## What Unit PIN Provides

Unit PIN can provide durable Unit-scoped history for:

- occupancy;
- Agreements and Bookings;
- Reservations;
- Offers and Listings;
- condition and inspections;
- Unit and Room maintenance;
- media;
- cleaning;
- Charges, Payments, deposits, and disputes through source obligations;
- witnessed outcomes.

A Unit’s history may contribute to Property aggregates while remaining distinguishable from sibling Units.

---

## Public and Consented Presentation

Public or generally discoverable views may show only purpose-appropriate, qualified information such as:

- verification tier;
- physical form and broad location;
- current Offer terms and Listing claims, clearly labelled;
- derived availability;
- aggregate or anonymised condition and maintenance signals;
- mandate and representative attribution;
- evidence depth.

They must not expose exact addresses prematurely, ownership documents, private owner details, previous resident or guest identities, internal management terms, unrelated sibling Unit records, or unrestricted financial data.

---

## Integrity Anchoring

Cryptographic signing or blockchain anchoring proves that a recorded payload existed and was not secretly altered after commitment. It does not prove that the underlying ownership, condition, payment, or transaction claim was true.

Public-chain data must not contain personal data, exact addresses, ownership documents, or other sensitive evidence. Use hashes, commitments, and revocable consent-controlled access to off-chain records.

---

## Positioning

Safe positioning:

> The Land Registry and qualified professionals address legal title. Leja preserves the witnessed physical, operational, commercial, and relationship history around a Property and its Units. Each system answers a different question.

Unsafe positioning:

> The PIN proves who owns the property.

---

## Invariants

- Property PIN is physical identity, not title certification.
- Unit PIN is operational physical identity, not automatic legal subdivision.
- Offer and Listing do not prove ownership or authority.
- Verification claims must name verifier, method, scope, date, and limitation.
- Property aggregates preserve Unit source scope.
- Leja’s legal language must not disclaim liability more broadly than law allows.
