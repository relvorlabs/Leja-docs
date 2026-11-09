---
title: "Architecture Overview"
sidebarTitle: "Architecture Overview"
---

# Architecture Overview

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [02 surface model](../../product/00_Foundation/02_surface_model.md)
> - [07 product priorities and release](../../product/00_Foundation/07_product_priorities_and_release.md)
>
> This technical record implements those product truths. It does not redefine participants, rights, page meaning, or release priority.

## Target runtime shape

Leja uses one backend application core for professional operations, approved Presence/public projections, internal operations, and scoped external participation. Workspace and Presence are parts of one product. Neither requires a Resident session, activation, or deployment.

| Entry point | Current delivery boundary | Source ownership |
|---|---|---|
| Workspace | Professional, owner, firm, hospitality, and service operations | Calls shared application services and domain modules |
| Presence/public projection | Approved visibility and enquiry intake supporting that professional work | Publishes scoped projections; does not own identity, property, money, or job truth |
| Admin | Internal support, review, correction, and platform operations | Uses governed operations in the same application core |
| External participant or approved partner | Narrow purpose and relationship access without required Resident enrolment | Acts only through scoped contracts, with identity and evidence qualification |

Resident is retired as a product and acquisition market, with no assumed relaunch. Existing application paths and shared identity names require the [retirement and compatibility boundary](03_resident_application.md); retaining legitimate records does not create a consumer roadmap. An ordinary professional customer is not an institutional data-access partner. Each external capability needs its own defined purpose and supported contract.

The application core owns domain rules and persistence. API, worker, scheduler, and external adapters are target process boundaries. The [source audit](../00_Foundation/03_implementation_status.md) records which code exists and which parts are not implemented; this table is not a deployed-topology inventory.

The surfaces do not maintain separate copies of Property, Unit, Offer, Listing, Application, Agreement, Booking, Occupancy, Charge, Payment, Communication, or evidence truth.

Different surfaces call the same application operations and receive different authorised projections.

## Architectural style

The backend is a NestJS modular monolith with ports and adapters.

- Domain modules own invariants and source lifecycles.
- Application services coordinate commands, policies, transactions, and cross-module workflows.
- Resolvers, controllers, workers, schedulers, AI tools, Admin operations, and workflow callbacks call application services.
- Infrastructure adapters connect databases, queues, object storage, model providers, payment providers, workflow engines, communication channels, and blockchain rails.
- A shared kernel contains only universal primitives such as identifiers, Money, Clock, result/error types, pagination, correlation, and idempotency.

There is no giant Workspace, Resident, or Admin domain module.

## Product pages are not backend modules

Workspace pages are classified by product responsibility:

| Product page type | Technical treatment |
|---|---|
| Source page | Calls the module that owns the source record and lifecycle |
| Workflow page | Coordinates several modules through application services or process state |
| Projection page | Reads composed, scoped read models without owning source truth |
| Contextual section | Reads another module's records filtered to the current source context |
| Admin page | Invokes privileged but governed application operations |

Examples:

- Portfolio is a Property- and Unit-centred read model, not a Portfolio aggregate that owns every child record.
- Listing Studio coordinates Property or Unit, authority, Offer, media, readiness, approval, and publication.
- Action Center owns human-intervention requests, not the records under review.
- Overview is a prioritised projection.
- Activity & Proof projects events, audit, corrections, disputes, and integrity evidence.

## Capability boundaries

The candidate module map is:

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
internal-operations
```

Some capabilities may share a module while the product is small. They may not share ownership of the same invariant.

## Frontends

- `frontend/web`: landing, authentication entry, onboarding, public and partner-facing pages
- `frontend/workspace`: professional and firm operating experience
- `frontend/resident`: existing code for the retired product; removal from active acquisition, activation, build and deployment requires separate implementation and compatibility evidence
- `frontend/admin`: internal support, review, compliance, recovery, and platform operations

Frontends render authorised state and submit commands. They do not call Prisma, own financial calculations, or implement domain transitions.

## Processes

One backend codebase produces separate runtime processes:

```text
api
  first-party GraphQL, REST, webhooks, synchronous commands and queries

worker
  outbox relay, AI jobs, notifications, external workflow dispatch,
  webhook delivery, report generation, media processing, anchoring

scheduler
  recurring workflow triggers, billing aggregation, reconciliation,
  cleanup, expiry, integrity batching, operational checks
```

In local development these processes may run together. Production isolation does not turn them into separate sources of truth.

## API boundaries

### First-party applications

Workspace and Admin may use GraphQL for composed views and commands where the graph shape is useful. Public Presence and external-participant operations use only their scoped contracts. Existing Resident clients and session fields require an explicit compatibility or deprecation decision during retirement; this does not authorise new consumer contracts.

Persisted operations, depth and complexity limits, cursor pagination, batching, response-size limits, timeouts, and per-operation observability apply.

### External systems and developers

REST, OpenAPI, signed webhooks, and provider-specific callbacks serve:

- payment providers;
- communication and social channels;
- public verification;
- file transfer through signed URLs;
- approved external developers and institutions;
- workflow engines;
- operational health and callbacks.

The internal GraphQL graph is not the external developer contract.

## Authorisation

Each application operation resolves the principal and assurance required for its consequence. Ordinary account and personal-profile operations do not inherit professional property-authority requirements:

| Principal | Required context |
|---|---|
| Account or personal-profile participant | Authenticated account and the relevant account/profile permissions; these neither require nor grant property authority |
| Workspace professional | Authenticated account and Personal RIN, active professional context and the [authority applicable to the protected work](../../product/02_Trust_and_Safety/02_contextual_trust_views.md#mandate-and-assignment-filter); staff need current firm membership and assignment within the firm's valid authority |
| Internal operator | Authenticated internal role, named support or operational purpose, exact scope and any elevated approval |
| Service or integration | Authenticated service identity, approved contract, limited credentials, source binding and permitted operation |
| External participant | Source-aware party reference, proportionate responder identity and authority assurance, and access limited to the particular request and relationship |

Professional authority branches include a valid solo mandate, verified Ownership Interest with explicit self-management, or permitted participation in a specific service request or engagement. They are not cumulative requirements. A solo professional needs no firm membership or Staff Assignment. Delegated staff work remains inside the firm's active mandate. Service participation does not grant management authority, applicant access or physical-entry permission; scope, spending, access, acceptance and disclosure remain separate decisions. Expiry or revocation ends the affected permission without erasing legitimate historical attribution.

Protected property and relationship operations also check the exact applicable Property, Unit, Offer, participant, transaction or job scope; required permission and consent; current source and claim version; validity; and the decision or state transition being requested. External clients use the permissions of their supported relationship and action without an ownership, property mandate, firm membership or Staff Assignment prerequisite. A professional session or Personal RIN is not a universal prerequisite for an external client's or provider's scoped response. Recording a contact does not create a verified identity, account, mandate or consent.

Organisation identifiers, actor identifiers, mandate identifiers, and approval claims from request payloads are references to validate, not authority to trust. Possession of an invitation or opening a link does not establish authority. Responses preserve the claim version, responder, source, time and covered scope. Expired, forwarded, duplicate, superseded, partial, disputed and unanswered requests follow the [external-response contract](02_workspace_application.md#professional-workflows-with-external-participants). Required approval stays pending when absent; optional corroboration is not a substitute.

## Data and consistency

PostgreSQL is the operational source of truth.

Persistence models, domain entities, application types, event schemas, API contracts, and presentation models remain separate.

### Transactional outbox

A domain change and its outbox event are written in one database transaction. Workers relay external effects after commit.

### Idempotency

Every externally retryable command or effect carries an idempotency key. A retry must not duplicate money movement, publication, messages, usage, reports, or integrity commitments.

### Reconciliation

Provider acceptance is not final business truth. Payment, external publication, communication delivery, workflow execution, and blockchain results are verified and reconciled. Unresolved mismatches enter explicit review state.

### Redis

Redis may provide:

- queue coordination;
- distributed throttling;
- short-lived cache;
- temporary locks;
- ephemeral task or session coordination.

Redis does not own durable user memory, domain records, financial truth, approvals, witnessed events, or workflow definitions.

### Derived indexes

Search, analytics, and vector indexes are rebuildable projections. A derived index cannot be the only copy of a user fact, firm policy, source record, or consent decision.

## External workflow orchestration

External workflow engines such as n8n may orchestrate integrations, schedules, retries, and external side effects.

```text
Leja domain event
→ transactional outbox
→ integration or workflow gateway
→ approved workflow template
→ external systems
→ signed result or callback
→ Leja validation and reconciliation
```

The workflow engine:

- receives minimal scoped references or projections;
- uses short-lived service credentials;
- cannot access the primary database directly;
- cannot own source records, approval truth, memory, or billing truth;
- cannot silently advance consequential state;
- reports execution and external results back to Leja.

A long-lived business approval belongs in Leja. The workflow may pause briefly or terminate and later continue from a new run after Leja records the approval.

Customer-owned third-party credentials require explicit licensing, security, isolation, and commercial review before n8n becomes a dependency for that capability.

## AI control plane

All production model access goes through the AI module's ModelGateway and task registry.

Callers submit a task with actor, active professional or internal context, source references, purpose, requested output, budget, and correlation identifier. Consumer Resident tasks and consumer reputation profiling are retired. Callers do not supply an unrestricted provider prompt or generic database tool. Optional AI failure or unavailability must leave the supported professional workflow usable through its manual or deterministic path.

The gateway owns:

- provider and model routing;
- prompt and schema versions;
- tool policy;
- source retrieval;
- memory retrieval;
- safety and privacy checks;
- token and cost budget;
- structured-output validation;
- retries and fallback;
- provenance, usage, evaluation, and review state.

Most AI work is bounded classification, extraction, summarisation, drafting, filter generation, or recommendation. Agentic execution is reserved for tasks requiring multi-step adaptation and receives narrow tools, step limits, cancellation, evidence, and approval rules.

## Memory architecture

Leja distinguishes:

- deterministic UI context;
- temporary session and task state;
- explicit personal preferences;
- inferred preferences with evidence, confidence, decay, and expiry;
- solo Workspace memory;
- firm Workspace memory;
- relationship- or object-scoped memory;
- episodic professional memory linked to source records;
- permanent domain truth;
- rebuildable retrieval indexes.

Domain truth remains in source modules. Firm memory remains with the firm. A person's portable preferences and qualified proof of work do not expose firm secrets.

## Payments

The finance module owns obligations, source-attributed external payment evidence, review and reconciliation, Payments, allocations, reversals, refunds and receipt context. A recorded external transfer or cash acknowledgement does not require a fabricated payment intent or provider transaction. Its evidence class and any unresolved amount remain visible under [Financial Entities](../01_Domain_Model/04_financial_entities.md).

Payment intents, verified provider results and settlement operations apply only to a separately supported execution capability. Paystack is the nominated fiat adapter in that design; this does not establish an implemented integration. Leja's professional value is not dependent on collecting or holding money.

Fiat payment, crypto payment, wallet, custody, escrow, settlement, and integrity anchoring remain separate capabilities with separate approval and compliance requirements.

## Witnessing and blockchain

Source changes preserve the required audit and transactional outbox consistency. They do not automatically become witnessed truth. Qualification establishes the exact claim, scope, evidence and authorised confirmation under the [witnessing model](../../product/00_Foundation/03_witnessing_model.md).

```mermaid
flowchart TD
  S["Source action"] --> C["Source, audit and required outbox"]
  C --> Q{"Claim qualifies?"}
  Q -->|No| A["Attributed record; missing confirmation visible"]
  Q -->|Yes| W["Qualified witnessed event"]
  W --> I["Selected integrity treatment"]
```

When qualification is satisfied in the source command, the required source, audit, witness and outbox writes share the appropriate atomic boundary. Later confirmation is a separate attributed operation that revalidates authority and claim version. A provider's completion report, inspection, contractual acceptance, payment confirmation and publication approval establish different facts; none supplies the others. Private work remains useful before a witnessed event exists.

Possible treatments are:

- off-chain record only;
- internally signed evidence;
- inclusion in a periodic integrity batch;
- individual anchoring;
- smart-contract execution for a justified shared rule.

Blockchain does not decide whether a Payment, viewing, mandate, maintenance completion, or dispute outcome is true. It may provide independently verifiable integrity for selected records after the separately approved signing, verification and reconciliation path works. Integrity is not title, consent, acceptance or institutional recognition. Corrections remain linked and qualify affected Leja-controlled views; external downloads and independently published copies cannot be assumed recalled.

## Admin boundary

Admin is a separate frontend over the same backend application core.

Admin roles may invoke privileged support, review, recovery, compliance, and platform operations, but they cannot edit authoritative tables directly or bypass domain invariants. Every privileged action records actor, reason, scope, previous state, resulting state, and audit evidence.

## Service extraction rule

A module becomes an independent service only when measurable evidence shows a need for independent ownership, scaling, runtime, security boundary, failure isolation, data boundary, or deployment cadence.

Technology fashion, sidebar structure, or the existence of an external integration is not sufficient reason.

## Current implementation status

The architecture describes approved direction and boundaries. Each capability must state whether it is implemented, partial, scaffolded, approved, experimental, deferred or retired. A diagram, route, model, or provider account is not proof that the complete product capability is live. The [dated source audit](../00_Foundation/03_implementation_status.md) identifies the current auth/identity schema, no-op witness helper, and existing Resident paths; its retirement and compatibility requirements are application follow-up. Architecture diagrams and this documentation update do not disable those paths. AI, matching, paid distribution, institutional access and payment execution have separate release gates and cannot become prerequisites for useful existing professional work.
