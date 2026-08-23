---
title: "Workspace Application Architecture"
sidebarTitle: "Workspace Application"
---

# Workspace Application Architecture

> **Product authority:**
> - `.knowledge/product/00_Foundation/02_surface_model.md`
> - `.knowledge/product/03_Workspace/01_workspace_overview.md`
> - `.knowledge/product/03_Workspace/02_professional_capabilities.md`
> - `.knowledge/product/03_Workspace/04_organisation_features.md`
>
> This record implements those product truths without turning the sidebar into a domain model.

## Scope

Workspace is a frontend and application composition over shared Leja source records.

It uses the same backend application core as Resident, Admin, public projections, and partner access. It does not own separate Workspace copies of Property, Application, Agreement, Booking, Payment, Communication, maintenance, or evidence records.

## Candidate capability modules

```text
identity
organisation
authority
property
commercial
pipeline
agreement
booking
occupancy
operations
communication
finance
settlement
human-action
workflow
presence
evidence-and-trust
reporting
ai
integration-platform
billing-and-entitlements
```

These are capability boundaries, not mandatory service boundaries. Several may share one deployable module while preserving distinct invariants.

## Page-to-capability mapping

### Overview

Overview is a read model composed by reporting and scoped queries over source modules.

It may include current operating context, Action Center preview, authorised Property and Unit position, Pipeline movement, collections, maintenance, communication, Presence attribution, recent changes, and product-value measures.

Overview writes no source state.

### Action Center

The `human-action` capability owns:

- action request;
- type such as review, approval, decision, exception, confirmation, reminder, or task;
- source record reference and version;
- actor or role required;
- authority and approval policy;
- evidence summary;
- proposed consequence;
- status, expiry, reassignment, and outcome reference.

An Action Center decision calls the source application service, which revalidates current authority and source state before changing anything.

### Portfolio

Portfolio is a Property-centred read model over:

- Property and Unit structure;
- authority summaries;
- occupancy;
- condition;
- documents and media;
- related people;
- Agreements or Bookings;
- finance summaries;
- maintenance;
- linked Offers and Listings;
- evidence and history.

Property remains the source owner. Portfolio does not own child copies.

### People

People is a relationship projection over identity, authority, pipeline, agreement, booking, occupancy, service, communication, and evidence records.

Employment membership and permission administration remain in organisation and Team & Access operations.

### Clients & Mandates

The `authority` capability owns Principal and client relationships, Ownership Interests, Management Mandates, Representation Mandates, scope, services, limits, commercial terms, evidence, effective dates, disputes, and lifecycle.

### Agreements

The `agreement` capability owns tenancy, lease, licence, amendment, signature, renewal, notice, exit, termination, deposit terms, and contractual lifecycle.

Occupancy is linked but remains its own state.

### Bookings & Stays

The `booking` capability owns reservation, Booking, cancellation, check-in, in-stay, check-out, no-show, and guest issue lifecycle.

The module is enabled only where hospitality capability is active. It reuses Property, Unit, Offer, Listing, communication, finance, operations, and evidence modules.

### Maintenance

The `operations` capability owns maintenance and inspection requests, exact physical scope, urgency, provider selection, quote, approval, job lifecycle, evidence, inspection, completion, dispute, and condition outcome.

### Communications

The `communication` capability owns shared threads, participants, relationship context, messages, attachments, notices, delivery evidence, acknowledgement, scheduling, templates, and channel state.

Workspace quick chat, full Communications, Resident conversation view, and contextual thread panels use the same source thread.

Channel adapters may deliver or ingest messages, but they cannot own thread meaning or source-state transitions.

### Workflows

The `workflow` capability owns Leja's domain-facing workflow definitions, versions, scope, trigger, conditions, actions, approval requirements, run state, failure state, owner, and result references.

A workflow may run natively or through an external orchestration adapter. The product record remains Leja-owned.

A workflow that reaches a human-decision boundary creates or links an Action Center item. It cannot mark the human decision complete itself.

### Collections

The `finance` capability owns Charges, due state, payment intents, payment signals, confirmed Payments, allocations, refunds, deposits or holds where supported, and obligation balances.

### Reconciliation

Reconciliation is a finance workflow over provider results, user evidence, transfer references, Charges, Payments, allocations, reversals, duplicates, partials, and unmatched value.

Rules or AI may propose candidate matches. An authorised human or verified provider result confirms uncertain truth.

### Statements & Documents

Reporting and document-generation operations produce receipts, statements, reports, exports, and scheduled outputs from source financial and operational records.

Generated documents retain source references, version, scope, and delivery state.

### Funds & Settlement

The `settlement` capability owns settlement instructions, destinations, pending and completed payouts, failures, fees, beneficiary context, and reconciliation where the approved payment product supports them.

It does not imply a general wallet, custody, escrow, or crypto capability.

### Pipeline

The `pipeline` capability owns leads, enquiries, source attribution, viewing requests, Applications, follow-up, negotiation, responsible staff, stage, decision request, and outcome references.

Presence and external channels may originate a lead. Communications owns the thread. Agreement or Booking owns the resulting transaction.

### Listing Studio

Listing Studio is an application workflow coordinating:

- Property or Unit selection;
- current authority;
- Offer terms;
- source media;
- readiness checks;
- AI-prepared improvements;
- human approval;
- Listing publication;
- external distribution;
- performance and Pipeline attribution.

The `commercial` capability owns Offer and Listing lifecycle. Property owns the physical record. Operations owns maintenance. Presence owns campaign distribution.

### Presence

The `presence` capability owns profile configuration, record-backed claims, content drafts, story candidates, channel connections, campaigns, publication attempts, external identifiers, engagement aggregates, lead attribution, and source linkage.

External workflow orchestration may publish, retry, and collect analytics. Leja stores the canonical content, campaign, approval, channel state, and result.

### Activity & Proof

The `evidence-and-trust` capability projects audit events, witnessed events, evidence references, corrections, disputes, qualified signals, signatures, and integrity proofs.

It does not duplicate operational source records.

### Organisation

Organisation queries expose the current staff-to-firm context: firm, branch, colleagues, role, assignments, approval boundaries, policies, membership, and transition requirements.

### Team & Access

The `organisation` capability owns memberships, invitations, roles, branches, assignments, access reviews, transitions, and former-member attribution.

### Settings & Billing

Configuration and billing operations own Workspace preferences, plan, usage, billing account, payout configuration, integration registration, security policy, and external developer access.

## Professional operating-context enforcement

A Personal RIN may have at most one active professional operating context.

```text
solo active XOR firm membership active
```

A firm-context professional may have at most one active firm membership.

Activation checks unresolved solo or prior-firm responsibilities. Transition operations coordinate handover across Pipeline, Portfolio, Agreements, maintenance, finance, Communications, Presence, Workflows, and Action Center before current access ends or new access begins.

Current access and historical attribution are stored and evaluated separately.

## Navigation composition

Navigation is generated from a capability snapshot rather than a persona string alone.

Conceptually:

```ts
getWorkspaceNavigation({
  professionalOperatingMode,
  activeWorkspaceContext,
  activeFirmMembership,
  jobFunction,
  permissions,
  staffAssignments,
  approvalAuthority,
  enabledCapabilities,
  planEntitlements
})
```

The snapshot is derived server-side from current records and policy. The frontend may hide or arrange routes, but route visibility is not authorisation.

## Shared Workspace and Resident flows

### Listing and Application

Workspace publishes an Offer and Listing. Resident discovery reads the publication. Resident submits an Application. Pipeline stores one Application and exposes authorised projections to both surfaces.

### Agreement and occupancy

Workspace prepares the Agreement. Resident reviews or signs. The Agreement application service records the transition, and occupancy starts only for the exact Unit and period.

### Maintenance

Resident or staff creates one maintenance request. Workspace coordinates assignment and resolution. Resident receives the permitted progress and confirmation view.

### Payment

Resident or a provider supplies a payment signal. Finance and reconciliation produce one confirmed Payment result. Both surfaces read the same result within their scopes.

### Communication

One thread serves the relationship. Each surface receives the projection appropriate to its participant and purpose.

## AI integration

AI tasks receive:

- actor and operating context;
- source references and versions;
- exact physical and relationship scope;
- purpose;
- permitted tools;
- memory scopes;
- budget and step limits;
- human-review requirement;
- correlation and idempotency identifiers.

AI may prepare, classify, summarise, recommend, and identify anomalies. Consequential application services revalidate authority, source state, and approval synchronously before accepting a proposed command.

## Workflow and n8n integration

A workflow adapter maps an approved Leja workflow or domain event to an external template.

n8n may handle Presence distribution, social and messaging channels, CRM handoffs, schedules, notifications, analytics import, media-processing coordination, and low-risk external side effects.

It must not:

- access the primary database directly;
- own canonical workflow or campaign state;
- confirm Payments;
- change ownership, mandates, membership, occupancy, or Agreements;
- resolve disputes;
- approve publication;
- become the durable memory store;
- use unrestricted firm credentials or data.

Callbacks submit result evidence to scoped Leja endpoints. Leja validates actor or service identity, workflow template, source version, idempotency, and permitted state transition before updating source records.

## Observability

Monitor:

- command success and denial by policy reason;
- operating-context and assignment failures;
- stale approval attempts;
- source-version conflicts;
- read-model freshness;
- Action Center age and reassignment;
- workflow run success, retry, pause, failure, and callback rejection;
- external channel and credential failures;
- payment matching and reconciliation;
- AI cost, latency, tool choice, human override, and policy rejection;
- cross-surface privacy violations;
- correction and dispute turnaround.

## Invariants

- Workspace is a surface, not the owner of every record it displays.
- One backend application core serves Workspace, Resident, and Admin.
- Sidebar routes do not define domain modules.
- Staff capability is preserved inside assignment scope.
- Membership alone does not grant Property or participant authority.
- Action Center owns human-intervention requests, not source truth.
- Workflows automate rules and integrations, not human decisions.
- Communication threads are shared source records with participant-specific projections.
- AI and external workflow engines cannot bypass application-service invariants.
- Every consequential write leaves audit and evidence and emits its required outbox effects.
