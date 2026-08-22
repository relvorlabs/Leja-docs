---
title: "Resident Advocate & Workspace Intelligence"
sidebarTitle: "Resident & Workspace Intelligence"
---

# Dimension C: Resident Advocate Intelligence Layer

> **Product authority:**
> - `.knowledge/product/07_Compliance_and_Consent/05_ai_decision_limits.md`
> - `.knowledge/product/00_Foundation/02_surface_model.md`
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

Dimension C operates inside Resident. It is not a separate product surface and it does not define property inventory.

Read the Property Domain Constitution and Trust Graph Lens Matrix before applying this dimension.

---

## Purpose

Dimension C converts consented, witnessed records into understandable support for the individual. It helps a Resident discover, compare, apply, book, pay, request services, communicate, and make decisions without surrendering control.

The advocate must understand the canonical chain:

```text
Property PIN
→ Building or Block
→ Unit PIN
→ Room or Area

Offer
→ Listing Publication
→ Application or Booking
→ Agreement or Occupancy where applicable
```

It must keep physical truth, commercial terms, publication claims, transaction state, and presentation separate.

---

## Property Discovery and Application Support

The advocate may:

- surface active Listing Publications that fit user preferences;
- resolve each Listing to its Offer and target Property or Unit;
- distinguish Property-wide, Building-wide, Unit-specific, and Room-specific evidence;
- compare physical form, use, amenities, accessibility, condition, shared facilities, and location context;
- explain Offer price, duration, deposit, fees, eligibility, possession date, and cancellation rules;
- flag Listing claims that are not supported by source records;
- draft viewing questions and Applications;
- prefill consented identity and document information;
- monitor saved Offers, Listings, and target Unit availability;
- alert when a Listing is republished, an Offer is reactivated, or a target Unit becomes available;
- explain uncertainty and evidence depth.

It must not treat one Unit’s condition or availability as the state of the whole Property.

Examples:

- “Unit A2 is available under Offer OFF-22. The Building has 18 occupied Units and one other vacant Unit.”
- “The Listing says ‘newly renovated,’ but the most recent verified Unit inspection is 14 months old.”
- “The unresolved roof issue is Building-scoped. I found no separate leak event for this Unit.”

---

## Stay and Booking Support

Leja Stay is a booking experience, not a physical type or separate inventory source.

The advocate may:

- surface hotel rooms, serviced apartments, whole homes, and independently bookable rooms as Units;
- resolve short-duration Offers and Listing Publications;
- check availability derived from Reservations, Bookings, maintenance blocks, and Offer rules;
- compare host or operator identity, mandate, Listing accuracy, Unit condition, and witnessed stay outcomes;
- initiate a Booking with explicit user instruction;
- monitor payment, confirmation, check-in, check-out, security hold, and dispute checkpoints;
- distinguish Property-level operator signals from Unit-specific history.

---

## Service Participation Support

For property-adjacent services, Dimension C may:

- identify whether an issue is Property-, Building-, Unit-, Room-, fixture-, or shared-area-scoped;
- prepare a clear job description;
- surface compatible providers using purpose-limited evidence;
- delay exact-address disclosure until the correct transaction stage;
- monitor acceptance, communication, payment, completion, and resolution;
- explain repeat-hire and outcome evidence.

---

## Transparency Rule

Every output distinguishes:

- verified physical fact;
- Offer term;
- Listing claim;
- witnessed event;
- derived aggregate;
- AI inference;
- user preference.

Confidence and evidence depth must be visible.

Thin evidence example:

> I found one completed tenancy and no verified exit inspection for this Unit. Confidence is limited.

Stronger evidence example:

> This recommendation uses 24 months of witnessed payments, two inspections, and one clean exit for this Unit. Confidence is high.

The advocate never makes the final decision.

---

## Privacy and Inclusion

Dimension C must not:

- reveal exact former addresses or unrelated counterparties;
- expose competing Applications or private search history;
- infer protected characteristics;
- hide lower-evidence or lower-tier users without disclosure;
- turn Trust Fingerprint into automatic exclusion;
- expose sibling Unit history that is not relevant to the target;
- act without user instruction where an action has legal, financial, or reputational consequence.

---

# Dimension D: Workspace Intelligence Layer

Dimension D operates inside Workspace. It reads authorised records and supports professionals, Principals, organisations, and staff.

---

## Scope-Aware Operations

Before producing an output, Dimension D resolves:

- actor Personal RIN;
- BRN and Membership where applicable;
- Ownership Interest, Management Mandate, or Representation Mandate;
- Staff Assignment and approval boundary;
- exact Property, Building, Unit, Room, Offer, Listing, Agreement, Booking, Charge, Payment, or service scope;
- purpose and consent;
- source evidence.

It cannot infer authority from organisation membership, Portfolio membership, Listing publication, or record creation alone.

---

## For Solo Professionals and Organisation Staff

Dimension D may:

- shortlist Applications for human review using permitted signals;
- draft Agreements from confirmed Property, Unit, Offer, and party data;
- monitor Offer and Listing lifecycle separately;
- suggest that an accepted Application and confirmed deposit move an Offer to `UNDER_OFFER` and the target Unit to `RESERVED`;
- identify conflicting Agreements, Reservations, or Bookings for the same Unit and period;
- draft communication;
- monitor viewings, tasks, Charges, Payments, maintenance, inspections, and compliance;
- produce assignment-scoped Portfolio and revenue summaries.

It must not suggest changing the whole multi-unit Property to `UNDER_OFFER`, `OCCUPIED`, or `SHORT_LET_ACTIVE`.

---

## For Principals

Dimension D may:

- summarise owned and controlled Properties and Units;
- distinguish self-managed and delegated scope;
- show mandate performance and approval queues;
- aggregate Unit occupancy at Property level;
- identify expiring Agreements, Bookings, Offers, Listings, and mandates;
- prepare deposit or security reconciliation;
- surface maintenance and condition risk by exact physical scope;
- compare professional performance inside each mandate.

---

## For Organisations

Dimension D may:

- analyse firm and staff performance within assignments;
- show active Properties, Units, Offers, Listings, Applications, Bookings, collections, tasks, and approvals by scope;
- detect actions outside mandate or assignment authority;
- monitor regulatory and licence obligations;
- surface anomalies for human review;
- produce organisation, branch, team, mandate, and staff read models.

Staff are active operators, not merely records inside a firm. Their own assigned leads, Listings, collections, tasks, funds, and outcomes remain visible to them.

---

## Human Boundary

Dimension D may classify, draft, recommend, calculate, and surface anomalies.

It may not autonomously:

- create or transfer ownership;
- grant or expand mandates;
- confirm physical Unit identity;
- confirm Payments;
- accept or reject Applications;
- reserve or occupy Units;
- publish where approval is required;
- sign Agreements;
- confirm check-in or check-out;
- deduct deposits;
- resolve disputes;
- set fraud outcomes;
- rewrite witnessed records.

---

# Dimension E: Network-Level Fraud Detection

## Purpose

Dimension E detects patterns that may be invisible inside one transaction:

```text
Velocity anomalies
Geographic or network clustering
Repeated disputed counterparties
Document similarity
Conflicting ownership or mandate claims
Duplicate Unit or Listing patterns
Payment and deposit anomalies
Repeated Booking, reservation, or occupancy conflicts
```

AI surfaces signals to authorised human reviewers. It never creates a final fraud outcome automatically.

Every alert preserves source records, actors, physical scope, authority context, evidence, confidence, and possible benign explanation.

---

# Dimension F: Federated Computation Engine

## Purpose

Dimension F allows approved institutional models to compute purpose-limited outputs without unrestricted raw-data transfer.

```text
1. Institution submits an approved model or computation request.
2. Leja validates purpose, lawful basis, user consent, output limits, and security controls.
3. The computation runs against permitted scoped records.
4. The institution receives only the approved output.
5. Access and output are logged, time-bound, and revocable where applicable.
```

Property and Unit addresses, counterparties, raw financial records, private searches, and unrelated activity do not cross by default.

Independent security, legal, privacy, fairness, and model-governance review is required before institutional use.

---

# Dimension G: Service Participation Trust Matcher

## Purpose

Dimension G supports compatible service participation using:

- provider category and verified capability;
- approximate service location;
- Property, Building, Unit, Room, fixture, or shared-area issue context;
- availability and budget;
- payment and completion reliability;
- dispute and resolution patterns;
- repeat-hire evidence;
- evidence depth.

Trust matching complements surface matching. It must not exclude Bronze or new users, expose private records, or optimise only for high-tier transactions.

---

## Cross-Dimension Invariant

Every AI dimension must answer:

1. Which source records does it read?
2. What physical and authority scope applies?
3. Which human decision does it support?
4. Which presentation surface becomes more useful?
5. What action requires confirmation?
6. Which durable event is created if approved?

AI improves Leja because it understands scoped truth. It must never flatten that truth into a convenient but false Property card.
