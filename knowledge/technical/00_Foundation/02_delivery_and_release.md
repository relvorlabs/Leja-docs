# Technical Delivery and Release Model

## Product dependency

This record implements [Product Priorities](../../product/00_Foundation/07_product_priorities_and_release.md). It is a delivery contract, not a statement of shipped capability. Compare it with the [pinned implementation audit](03_implementation_status.md).

Product priority is authoritative. Technical sequencing may refine dependencies but may not invent a different product order or claim that a scaffold is a released outcome.

## Delivery principle

A capability is implementation-ready only when its product job, participant, authority, scope, records, states, failure behaviour, privacy, evidence, and operating owner are explicit.

A route, component, table, provider integration, prompt, or queue is not a complete capability by itself.

## Priority mapping

### Product Priority 0: Identity, authority, and property truth

Technical capabilities include authentication separated from product identity, verification and duplicate resolution, exclusive professional operating mode, authority enforcement, product-domain structures, tenant isolation, correction and consent foundations, and legacy-data migration.

### Product Priority 1: The first complete professional-side workflow

Deliver one repeatable professional workflow with scoped commands and queries, source records, visible pending/failure states, contextual communication, accessibility, correction, and operator support. Include the basic approved Presence publication and enquiry-follow-up path needed by that workflow. It must provide value when counterparties have no Resident account and never activate or deploy Resident as a prerequisite.

External confirmation remains required where a specific contract or evidence label needs it. Unanswered or refused confirmation leaves the operational record usable with its actual status; it must not be upgraded to witnessed truth.

### Product Priority 2: Obligations, payment records, receipts, and financial continuity

Technical capabilities include obligations, recorded payment evidence, financial entries, allocation, reconciliation, receipt generation, correction/dispute states, and fee separation. Any provider adapter, callback, payment intent, refund, or settlement path requires its own approved capability and verification. Recording off-platform payments does not imply Leja collects or holds rent.

### Product Priority 3: Team, hospitality, service, communication, and repeatable work

Technical capabilities include firm policy, assignment, approval and handover; historical attribution; hospitality calendars and conflicts; service requests and completion evidence; contextual threads and reviews; and scoped reporting.

### Product Priority 4: Deeper trust, intelligence, Presence, and external access

Technical capabilities include richer evidence projections, evaluated Trust Fingerprint interpretation, governed AI, advanced Presence distribution, external API controls, versioning, sandbox support, and abuse monitoring. Basic evidence qualification, privacy, approval, and Presence safeguards belong to the first delivered workflow; they must not be postponed to this priority.

### Product Priority 5: Advanced financial and institutional capabilities

Technical work remains DEFERRED until legal authority, partner capability, evidence depth, support, and product protection gates are met.

### Resident reconsideration: deferred

Preserve shared identity and domain boundaries without adding current Resident work. Reconsideration requires repeatable professional value, a specific documented need or pull mechanism, support/privacy readiness, and an explicit product decision. Technical dependency alone cannot reactivate this audience.

## Capability contract

Every implementation contract states:

- product owner and priority;
- participant and user-visible job;
- command and authority;
- physical and relationship scope;
- source records and state owners;
- evidence and validation rules;
- consent and access policy;
- durable external intent;
- retry and reconciliation behaviour;
- usage and billing effect where applicable;
- success, pending, failure, dispute, correction, and retirement states;
- tests, migrations, observability, alerts, rollback, and operational owner;
- implementation status.

## Release gates

A capability is not released until it has:

1. an authorised success path;
2. invalid-scope and unauthorised-path tests;
3. retry-safe external effects;
4. visible pending and failure states;
5. migration and compatibility handling;
6. proportionate privacy and security review;
7. observability and alerts;
8. a named manual-resolution owner;
9. a rollback or disable path;
10. product acceptance against the governing product record.

The current release also proves that the chosen professional workflow works with no Resident session, activation, or deployment. Test an external counterparty who does not enrol, refuses confirmation, challenges a record, or does not respond. Their rights and record status remain intact. Verify publication corrections and denied access as well as the happy path.

Existing Resident paths require the compatibility, migration, deployment, and rollback work described in the [implementation audit](03_implementation_status.md). Docs-only approval cannot stand in for that release evidence.

## Parallel work

Independent capabilities may proceed in parallel. A dependent capability waits for its actual prerequisites.

Broad labels such as AI, blockchain, Marketplace, billing, or communication do not define build order. The complete user outcome and dependency graph do.
