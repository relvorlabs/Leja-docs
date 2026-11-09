# Leja Product Surface Model

## Status: LOCKED audience model

## Why surfaces exist

Surfaces organise the experience around what a person is trying to do. They do not create separate versions of the same person, Property, Unit, Offer, Listing, Agreement, Booking, Payment, communication, or history.

Leja has two audience-facing surfaces and one internal operations surface:

- **Workspace** for authorised property-side work;
- **Resident** for individual residential and property participation;
- **Admin** for internal support, review, compliance, recovery, and platform operations.

Admin is not a third marketed product. Public pages, Marketplace, Presence, partner access, and developer access are purpose-built projections or access products, not additional sources of truth.

## Shared-record rule

Workspace and Resident may show the same underlying relationship or transaction differently because the participants have different jobs, rights, and visibility.

Examples:

- a Workspace professional manages an Application while the applicant follows it in Resident;
- Workspace prepares an Agreement while Resident reviews or signs it;
- Resident reports maintenance while Workspace coordinates its resolution;
- Resident pays an obligation while Workspace reviews collection and reconciliation;
- both sides communicate through the same relationship-aware thread;
- both sides may contribute qualified evidence without seeing each other's unrelated history.

The presentation may differ. The meaning and source record must not.

## Workspace

Workspace is where authorised property-side participants operate.

### Solo professional

A solo professional manages their own mandates, leads, Offers, Listings, Applications, Agreements, Bookings, collections, maintenance, communication, workflows, performance, Presence, and proof of work.

### Staff professional

A staff professional performs the same core work inside one firm's authority and their own assignment. Firm oversight adds policy, approval, supervision, reporting, and continuity. It must not hide the staff member's own assigned pipeline, funds, outcomes, or proof of work.

### Firm owner or supervisor

A firm owner or authorised supervisor manages the organisation's identity, staff, policies, approvals, assignments, authorised portfolio, and aggregate performance. Leaders may also carry out ordinary professional work inside valid authority.

### Principal or owner

A principal or owner may self-manage, delegate selected services, approve actions, monitor outcomes, and retain visibility within their relationship and consent boundaries.

### Hospitality operator

A hotel, guesthouse, or serviced-apartment operator uses the same Property and Unit truth as the rest of Leja, with Booking, stay, cleaning, maintenance, guest, payment, and hospitality-team experiences added.

## Resident

**Workspace-first status:** The Resident audience surface is currently deferred (see active decision in the product decision register). The underlying identity (Personal RIN), relationship, and evidence model remains a single unified domain. A Workspace professional may later participate in an individual role using the same identity without creating a second person record or forking any source record. Cut the surface, not the record. No Resident-specific code paths are required for the current professional-side build.

Resident is where individuals understand and use their records and participate in the ecosystem.

### Residential Identity

People understand and manage housing or stay history, Agreements or Bookings, occupancy, payments, deposits, maintenance, exits, disputes, and sharing.

### Service Provider Identity

Property-adjacent service providers build a work record from completed jobs, repeat engagement, communication, payment outcomes, evidence, and dispute resolution.

### Property Consumer Identity

Property seekers, applicants, guests, and buyers discover, compare, view, apply, book, enquire, communicate, and build evidence of responsible participation.

The three tracks belong to one Personal RIN and remain purpose-limited when shared.

## Workspace page classes

Every Workspace page must be classified before it becomes navigation.

### Source page

Owns a product record and its lifecycle. Examples include Clients & Mandates, Agreements, Maintenance, Collections, and Team & Access.

### Workflow page

Coordinates several source records to complete an outcome. Examples include Action Center, Workflows, Pipeline, Listing Studio, Reconciliation, and Bookings & Stays.

### Projection page

Presents authorised records for a purpose without becoming their owner. Examples include Overview, Portfolio summaries, Presence, reports, Marketplace, and Activity & Proof.

### Contextual section

Shows related records inside a precise scope. A Property page may show Agreements, money, maintenance, people, and Listings without owning those records.

The governing rule is:

> Do not duplicate record ownership, but allow useful contextual entrances into the same authorised record.

## Navigation rule

Workspace navigation is recognisable across participants but assembled from current operating mode, firm membership, role, assignment, approval authority, enabled capability, and plan entitlement.

A specialised staff member must not see unrelated financial, applicant, Property-edit, or publication capabilities merely because they are staff. Equally, staff must not lose the professional tools required for their assigned work.

## Shared capability families

The following capabilities connect Workspace and Resident but are not additional customer-facing audiences:

- identity and verification;
- property and authority records;
- payments and obligations;
- trust and evidence;
- communication and reviews;
- hospitality operations;
- intelligence and assistance;
- workflows and human approvals;
- partner and independent developer access.

## External partners and independent developers

An independent developer, institution, or business may consume approved Leja capabilities as an external product user. They are not part of Leja's engineering team and do not receive internal system access.

Their experience may include testing access, production access, verification, reports, consented checks, or integrations. The product promise remains scoped access, clear purpose, explainable outputs, and respect for consent.

## Assignment rules

1. Every capability serves a named participant and valuable outcome.
2. Workspace and Resident may present the same underlying truth differently without changing its meaning.
3. A role does not become a new product merely because it has dedicated tools.
4. A sidebar page does not automatically become a new source record.
5. A shared capability does not become a separate physical inventory or identity system.
6. Product names such as Marketplace, Portfolio, Stay, Presence, and Room Showcase describe experiences or views, not new sources of truth.
7. Visibility follows relationship, authority, purpose, and consent.
8. Human approval remains visible wherever an action may materially affect another participant or source record.
