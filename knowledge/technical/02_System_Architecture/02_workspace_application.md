---
title: "Workspace Application Architecture"
sidebarTitle: "Workspace Application"
---

# Workspace Application Architecture

> **Product authority:**
> - [02 surface model](../../product/00_Foundation/02_surface_model.md)
> - [01 workspace overview](../../product/03_Workspace/01_workspace_overview.md)
> - [02 professional capabilities](../../product/03_Workspace/02_professional_capabilities.md)
> - [04 organisation features](../../product/03_Workspace/04_organisation_features.md)
>
> This record implements those product truths without turning the sidebar into a domain model.

## Scope

Workspace is a frontend and application composition over shared Leja source records.

It uses the same backend application core as Admin, approved Presence/public projections, and scoped external access. It does not own separate Workspace copies of Property, Application, Agreement, Booking, Payment, Communication, maintenance, or evidence records. These are target contracts; implementation status is recorded in the [source audit](../00_Foundation/03_implementation_status.md).

The current release must work without Resident accounts, activation, sessions, or deployment. Resident is retired with no assumed relaunch. External clients, providers and other participants can remain scoped contacts or counterparties. Shared identity and source records serve present professional continuity and participant rights; they are not a future consumer-product commitment.

One professional customer must be able to use their existing work, instructions, clients, providers and channels. Private coordination, a clear next action or an authorised handover is useful before publication, new enquiries, completed history, AI or matching. Supported links, manual entry, imports and integrations retain different guarantees; this architecture does not promise automatic synchronization or an audience.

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

### Maintenance and service delivery

The `operations` module includes the service capability: requests, exact physical scope, urgency, quote versions, required approvals, provider engagement, access, work progress, inspection, acceptance, unresolved items, dispute and supported condition updates. [Service Entities](../01_Domain_Model/06_service_participation_entities.md) define these source contracts. This is one ownership boundary; references to the service domain do not create another copy of the job.

It serves both a provider managing an existing external client's work and a coordinator engaging an existing external provider. Maintenance and inspections are examples within broader property services, including media, moving, installation and other agreed work. An account or verified provider profile is not manufactured for an external party. The responsible professional still needs the relevant authority, approvals and evidence.

### Communications

The `communication` capability owns shared threads, participants, relationship context, messages, attachments, notices, delivery evidence, acknowledgement, scheduling, templates, and channel state.

Workspace quick chat, full Communications, contextual panels, and approved external-channel access use the same source thread, with participant-specific permissions. A manually entered account of a conversation and a directly received external message retain their different sources.

Channel adapters may deliver or ingest messages, but they cannot own thread meaning or source-state transitions.

### Workflows

The `workflow` capability owns Leja's domain-facing workflow definitions, versions, scope, trigger, conditions, actions, approval requirements, run state, failure state, owner, and result references.

A workflow may run natively or through an external orchestration adapter. The product record remains Leja-owned.

A workflow that reaches a human-decision boundary creates or links an Action Center item. It cannot mark the human decision complete itself.

### Collections

The `finance` capability owns Charges, due state, deposit obligations, external payment evidence, review, Payments, allocations, reversals, refunds and obligation balances. Deposit obligations and externally paid deposits use the ordinary recording and reconciliation path without Leja collecting or holding funds.

Payment intents, provider transactions and provider-executed deposit or hold operations apply only where the relevant execution capability is supported. External payment records must not invent those provider records or imply Leja custody.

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

Presence is part of the professional experience, not a separate product or the owner of its supporting domain records. It can present approved service capability or an opportunity before a participant has an extensive history. An outcome claim retains its evidence class, source, period, uncertainty, and dispute/correction state. Operational logging alone cannot create a witnessed claim; publication must never upgrade that status. An enquiry routes back to the existing Pipeline or service request with provenance.

Current [service delivery](../../product/03_Workspace/07_service_delivery.md) uses Workspace for the operational lifecycle and Presence for approved visibility. The service capability within operations owns requests, quotes, jobs and outcome states. Both clients and providers can remain external. Missing required approval or acceptance stays pending for the affected action; optional corroboration is not required to retain attributed work or use the rest of Workspace.

Publication preserves the actual contribution, source version, audience and permissions. A coordinator cannot claim to have performed the provider's work. A correction, dispute, expiry or withdrawal qualifies affected Leja-controlled publications and derived claims; editing content does not change the source job. Downloaded or independently published external copies cannot be assumed recalled or synchronized.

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

## Professional workflows with external participants

### Listing and Application

Workspace prepares an Offer and approves its Listing. Presence or an external channel can originate an enquiry; Pipeline retains source, contact, assigned professional, follow-up, and decision state. An Application may be recorded or submitted through the approved contract without Resident activation. Submission is not acceptance, and an unverified contact is not a verified identity.

### Agreement and occupancy

Workspace prepares the Agreement using scoped party and property records. Review and signature follow the approved transaction channel and retain attributable evidence. A draft or sent document is not a signed Agreement. Occupancy starts only through the authorised source transition for the exact Unit and period, without a Resident account prerequisite.

### Maintenance and service work

A provider can manage an existing external client's request; a coordinator can engage an existing external provider. Workspace connects the source enquiry, exact or unresolved physical context, quote version, authorised scope and cost approval, provider acceptance, access, work report, inspection, required acceptance and follow-up. An invitation is not provider acceptance, an occupant's report is not spending authority, and quote acceptance does not grant unrestricted access.

A coordinator's entry of an external provider's report keeps the intermediary and actual source visible. Provider-reported completion, partial work, inspection, contractual acceptance, payment, qualified witnessing, feedback and publication permission stay distinct. Unsupported conditions or unapproved work are recorded as exceptions rather than retrospectively authorised. A repeat job needs its own applicable approval, access and permission, even when the relationship continues.

### Payment records

A professional may record off-platform payment evidence or receive a supported provider signal. Finance keeps reported, human-acknowledged, unmatched, partial, provider-confirmed, reversed and disputed outcomes explicit. Review records the evidence supporting the amount and allocation; human acknowledgement cannot be relabelled provider confirmation. A reference or screenshot alone does not establish verified value. Recording or exporting a payment does not mean Leja collects rent, holds funds, guarantees payment or provides settlement, and does not by itself create a marketplace success fee.

### Communication and rights

One thread serves the relationship, with participant-specific visibility and appropriate channel evidence. Delivery or opening a link is not agreement or confirmation. External participants retain the approved correction, dispute, privacy, and support channels. Silence, refusal, expired access, or lack of a Resident account cannot silently approve an action or become adverse evidence.

An offered external route follows the complete [service response and recovery contract](../../product/03_Workspace/07_service_delivery.md#5-obtain-required-decisions-and-offer-scoped-confirmation-or-challenge), adapted to the source workflow. It must preserve:

- responsible professional and relevant parties, exact request or claim version, requested action, purpose and minimum disclosure;
- proportionate assurance of responder identity and authority, without requiring a professional account or Resident enrolment;
- responder, source, time, covered scope, limited validity, withdrawal and access evidence where appropriate;
- idempotency and linked revisions, so replayed responses do not become independent witnesses;
- explicit failure and recovery for unavailable delivery, expired or withdrawn access, forwarded or wrong-recipient responses, superseded terms, partial or disputed outcomes and non-response;
- an accessible alternative, correction or support path, preserving any manual intermediary and the actual evidence source.

The source service revalidates current authority and terms before accepting a consequential response. A response to superseded terms is retained against that version and does not approve new terms. Missing decisions stay pending; an open link, silence or inability to respond cannot supply approval, satisfaction or misconduct. Feedback is attributed to the job and cannot create requester, occupant or guest reputation across unrelated work. These are implementation requirements, not a claim that a guest-link endpoint already exists.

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

AI may prepare, classify, summarise, recommend, and identify anomalies. Consequential application services revalidate authority, source state, and approval synchronously before accepting a proposed command. AI and matching are optional: model failure, exhausted budget or absent recommendations must leave the supported manual workflow usable. Current-case and professional evidence cannot be turned into retired consumer Fingerprint dimensions or a renamed consumer score.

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
- One backend application core serves Workspace, Presence/public access, Admin and appropriately scoped external interactions; Resident is retired and legitimate identity/history remain continuous.
- Sidebar routes do not define domain modules.
- Staff capability is preserved inside assignment scope.
- Membership alone does not grant Property or participant authority.
- Action Center owns human-intervention requests, not source truth.
- Workflows automate rules and integrations, not human decisions.
- Communication threads are shared source records with participant-specific projections.
- AI and external workflow engines cannot bypass application-service invariants.
- Every consequential write leaves audit and evidence and emits its required outbox effects.
