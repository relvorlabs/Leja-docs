---
title: "Workspace Overview"
sidebarTitle: "Overview"
---

# Leja Workspace

## Status: ACTIVE product scope

Workspace is where Leja's professional customers carry out property work.

It helps authorised professionals, firms, principals, owners, hospitality operators, and staff carry out work while preserving the correct person, organisation, authority, Property, Unit, transaction, and evidence context.

The immediate purpose is to help a professional progress an existing opportunity or client instruction, coordinate delivery, handle changes, and explain the outcome. Property context, authority, responsibility, and evidence remain connected throughout the work. Records support these outcomes; logging an event is not the whole product.

[Presence](06_presence.md) is the market-facing part of this same Leja product. Professionals can present an existing opportunity or service capability, bring enquiries into their working context, carry out the work, and publish eligible outcomes. Presence is not a separate product, identity, inventory, or source of operational truth.

Resident is retired as a separate product and acquisition market, with no assumed relaunch. The professional experience must deliver useful value without Resident accounts, activation, or participation. Clients, occupants, guests, owners, payers, and service providers or requesters may remain external participants in a professional's authorised work. Their records and rights do not depend on enrolling them in an application.

ACTIVE describes the intended product scope. It is not evidence that all pages or integrations below are implemented or released.

## Start with existing professional work

A customer brings a property, relationship, instruction, opportunity, or service responsibility they already have. Leja should help them:

1. Establish the relevant Property or Unit, source information, authority, and responsible professional.
2. Understand the agreed scope, current state, next action, and required decisions.
3. Coordinate their existing team and providers while keeping changes and exceptions visible.
4. Complete a useful handover or client output, including unresolved obligations and the evidence behind the outcome.
5. Present eligible capabilities, opportunities, or outcomes through Presence and their existing channels.

One professional customer must obtain useful results without Leja first recruiting a separate audience, client population, or provider network. This does not remove a real requirement for an approval, signature, inspection, or confirmation: an unmet requirement remains outstanding while the professional can continue managing the work.

A business may retain its website, brand, acquisition channels, and suitable existing tools. Adoption should start with a bounded piece of work and make responsibility for current information clear. Supported imports retain their source, date, and evidence status; migration does not verify their contents. Integrations must state which information they can read or update, and staff must be able to see unresolved conflicts instead of reconciling hidden duplicate states.

The professional audience model does not establish the strongest buying segment, a proven improvement over existing software, or a price. Choosing an example for a demonstration does not limit Leja to that property business or service category.

## Who uses Workspace

### Solo professionals

Solo professionals operate independently through their Personal RIN and valid authority. They manage their own pipeline, Properties and Units, Offers and Listings, Agreements or Bookings, collections, maintenance, communication, workflows, Presence, outcomes, and proof of work.

### Staff professionals

Staff professionals perform the same core property work under one active firm. The firm's authority, their assignment, role, and approval policy define scope. Staff retain visibility into their own assigned pipeline, funds, work, approvals, performance, and outcomes.

### Firms

Firms coordinate identity, staff, branches, policies, approvals, mandates, assignments, shared operations, continuity, and authorised performance summaries.

### Principals and owners

Principals and owners may self-manage, delegate selected work, approve actions, monitor outcomes, and retain appropriate visibility.

### Hospitality operators

Hospitality operators manage bookable Units, reservations, stays, guests, cleaning, maintenance, payments, staff, and disputes using the shared Property and Unit model.

### Property service professionals

Providers who use Workspace organise enquiries, quotes, assigned jobs, work evidence, payment references, follow-up, and repeat work in their authorised professional context. They describe their services and publish eligible outcomes through Presence. A customer may also coordinate an existing external provider without requiring that provider to subscribe or activate a Leja account. Service delivery and market representation are connected capabilities within Leja; a separate Resident provider identity or open provider marketplace is not required. See [Service Delivery in Workspace](07_service_delivery.md) for the detailed request, authority, quote, assignment, delivery, acceptance, evidence, payment, and dispute lifecycle.

## One active professional operating context

A professional operates either:

```text
SOLO_PRACTICE
or
FIRM_CONTEXT
```

They may be active staff of only one firm at a time and may not continue solo professional operation while that firm membership is active.

Real-world roles may coexist on the same Personal RIN. Acting as an owner, buyer, guest, payer, or requester does not automatically grant professional authority or create another product identity. Workspace onboarding must not silently enrol clients or counterparties into a consumer product. Professional service provision belongs to Workspace; limited external participation follows the actual relationship and purpose.

Joining or leaving a firm changes current operating authority. It does not erase valid personal proof of work or valid firm attribution.

## Workspace navigation

The shared operating structure is:

```text
Overview

Work
  Action Center
  Portfolio
  People
  Clients & Mandates
  Agreements
  Maintenance
  Communications
  Workflows
  Bookings & Stays        when hospitality is enabled

Money
  Collections
  Reconciliation
  Statements & Documents
  Funds & Settlement

Growth
  Pipeline
  Listing Studio
  Presence

Records
  Activity & Proof
```

Solo professionals receive personal Workspace settings. Staff receive an Organisation context page. Firm owners and authorised administrators additionally receive Team & Access and Settings & Billing.

The navigation remains recognisable across participants, but page visibility follows current operating mode, role, assignment, approval authority, enabled capability, and plan entitlement.

The map is a capability model, not a claim that every item ships together. Collections means tracking obligations and external payment evidence in the current professional scope. Funds, settlement, provider integrations, and other gated capabilities appear only after their own release conditions are met. Leja does not collect or hold rent simply because Workspace records it.

## Page responsibility map

### Overview

Answers:

1. What is my current situation?
2. What changed recently?
3. What needs my attention?
4. What value is Leja creating?

It is a prioritised projection, not a second copy of every source page.

### Action Center

Owns human intervention requests:

- task;
- review;
- approval;
- decision;
- exception;
- confirmation;
- reminder.

It does not own the Listing, Payment, Agreement, maintenance job, or other source record being reviewed. After a person acts, the source workflow records the outcome.

### Portfolio

Is the operational home of Property and Unit context. It presents physical structure, occupancy, condition, documents, authority summaries, and contextual links to people, Agreements, money, maintenance, and Listings.

Portfolio does not own Offer or Listing publication lifecycle.

### People

Presents authorised relationship contexts such as Principal, owner, resident, applicant, guest, buyer, provider, guarantor, payer, or contact.

Internal employment and permissions remain in Organisation or Team & Access.

A contact is not automatically a Leja user or a new Personal RIN. Any later identity link must be established safely, preserve the original source and attribution, and grant only the access appropriate to that relationship.

### Clients & Mandates

Owns Principal and client relationships, Management Mandates, Representation Mandates, scope, permitted actions, approval limits, commercial terms, evidence, and effective dates.

A client is not always an owner. Representation is not management. A Listing does not prove authority.

### Agreements

Owns contractual occupancy and related Agreement lifecycle, including drafts, signatures, amendments, renewals, notices, exits, termination, deposit terms, and linked occupancy.

Mandates remain separate.

### Bookings & Stays

Appears for hospitality capability and owns reservation, Booking, arrival, stay, departure, cancellation, and guest-issue workflow. Units remain Portfolio inventory; short-duration Offers and Listings remain in Listing Studio.

### Maintenance

Owns condition issues, exact physical scope, urgency, provider work, quote, approval, evidence, inspection, completion, dispute, and condition outcome.

The same maintenance record may appear contextually from Portfolio, a staff task, or a request received through a supported external channel without being duplicated. Handling the request does not require Resident activation.

### Communications

Owns relationship-aware threads, messages, formal notices, delivery evidence, templates, and supported channels.

The quick chat and full Communications page are two entrances into the same threads. A message does not silently confirm Payment, sign an Agreement, accept an Application, or change availability.

### Workflows

Owns repeatable automation definitions and run history. A workflow may prepare or route work, but a required human decision appears in Action Center.

### Collections

Owns Charges, due state, confirmed Payments, partial payment, overdue state, refund, deposit, and collection responsibility.

### Reconciliation

Owns the matching and exception workflow between payment signals and source obligations. Rules or intelligence may suggest a match; an authorised human or verified provider confirms uncertain truth.

### Statements & Documents

Generates and manages receipts, statements, reports, scheduled outputs, shared documents, and exports from authorised source records. It does not own Payment truth.

### Funds & Settlement

Shows operational balances, pending settlement, payouts, destinations, failures, fees, and settlement history where those capabilities are supported.

It must not use “Wallet” as a catch-all for provider balance, resident funds, campaign budget, crypto, or settlement.

### Pipeline

Owns leads, enquiries, viewing requests, Applications, follow-up, negotiation, progression, responsible staff, source attribution, and human decision status.

### Listing Studio

Coordinates selected Property or Unit inventory, authority, Offer terms, media, readiness, approval, publication, and performance.

It does not own physical asset truth, maintenance history, or Presence campaigns.

### Presence

Owns brand presentation, approved content, public profile, contact routes, and market-facing follow-up context. Connected-channel operations, campaigns, distribution, and analytics appear only where supported. Existing websites, referrals, and communication channels can supply enquiries without a Leja-owned audience.

Paid visibility does not change verification, evidence, or Trust.

Presence derives claims from authorised source records and labelled professional content. It does not convert a draft, self-reported completion, or payment reference into a confirmed outcome. See the [one-sided value loop](06_presence.md#one-sided-value-loop).

### Activity & Proof

Presents scoped events, audit, verification, corrections, disputes, and integrity evidence. It does not duplicate every operational catalogue.

### Organisation

Shows a staff member their current firm, colleagues, role, assignments, approval boundaries, policies, membership, and transition state.

### Team & Access

Owns firm memberships, invitations, roles, assignments, branches, access reviews, transitions, and former-member records.

### Settings & Billing

Owns Workspace configuration, plan, usage, billing, payout configuration, integrations, security, and developer access. Daily operational records remain in their source pages.

## Canonical interconnections

### Property to market

```text
Portfolio
→ Clients & Mandates
→ Listing Studio
→ Action Center when approval is required
→ approved Presence view or Listing publication
→ existing website, referral, or supported distribution channel
```

Marketplace discovery is an optional route where supported. Publishing an authorised opportunity and handling existing demand must remain useful without marketplace density or paid promotion.

### Lead to occupancy

```text
Existing client, referral, website, Presence, or another supported enquiry route
→ Pipeline
→ Communications
→ Action Center
→ Agreement or Booking
→ Collections
→ Portfolio occupancy
→ Activity & Proof
```

### Service or maintenance request without a Resident account

```text
Professional-created job or external requester contact
→ shared Communications thread
→ Maintenance
→ Action Center when approval is required
→ reported completion and inspection where applicable
→ Portfolio condition
→ scoped requester acceptance or dispute where applicable
```

The professional can track and follow up the work before a requester responds and can work with a provider who remains external to Leja. Provider-reported completion, inspection, requester acceptance, payment, and dispute remain separate facts. Required acceptance stays pending when missing; no response does not confirm satisfaction. A participant's limited response must not unlock unrelated property, client, or firm records. The [service response and recovery rules](07_service_delivery.md#5-obtain-required-decisions-and-offer-scoped-confirmation-or-challenge) govern offered external routes, including failed delivery, expired access, and superseded terms.

### Work to visibility to follow-up

1. A professional begins with an existing opportunity, capability, instruction, or work record in its relevant context.
2. Presence accepts a clearly labelled professional statement or prepares eligible content from appropriately supported records.
3. The authorised publisher checks scope, privacy, wording, and audience before publication.
4. A public visitor can make an enquiry through an approved contact route without a Resident account.
5. Pipeline and Communications retain the enquiry, source, responsible person, and follow-up in the same professional context.
6. Delivery, changes, and the outcome remain connected to the instruction. Only eligible information is considered for later public representation.

This loop is useful with one professional and their existing contacts. More confirmed history can improve the quality of evidence available for publication; it is not required to use the operational tools or describe services honestly.

AI story generation, paid campaigns, and institutional access remain optional, separately gated capabilities and must not become prerequisites for basic professional publication or follow-up. Consumer reputation scoring is outside the current professional experience. See the [Presence acceptance scenarios](06_presence.md#acceptance-scenarios) for the required ordinary and failure cases.

### AI-prepared work

```text
Leja Intelligence identifies a need
→ Workflow prepares a draft or recommendation
→ Action Center requests human review where required
→ source page records the approved outcome
→ Activity & Proof preserves attribution
```

## Core boundaries

Workspace does not:

- turn a Listing into the Property;
- give one occupancy state to a multi-unit Property;
- treat firm membership as universal authority;
- hide a staff member's assigned professional work;
- let a firm own a person's Personal RIN;
- expose unrelated Unit, resident, client, or staff information;
- allow AI or automation to decide consequential outcomes alone;
- create separate inventories for homes, stays, hospitality rooms, venues, and commercial spaces;
- turn every sidebar page into a separate source of truth.

## What users should always understand

Every Workspace experience should answer:

- Which operating context am I in?
- Which Property, Unit, client, mandate, assignment, or transaction am I acting under?
- What is the current status?
- What changed recently?
- What needs my attention?
- What can I do next?
- Which action needs approval?
- What happens after I act?
- What evidence or outcome will remain?
- What value is Leja creating for me or my firm?
