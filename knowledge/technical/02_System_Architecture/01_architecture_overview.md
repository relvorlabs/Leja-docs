---
title: "Architecture Overview"
sidebarTitle: "Architecture Overview"
---

# Architecture Overview

> **Product authority:**
> - `.knowledge/product/00_Foundation/01_product_constitution.md`
> - `.knowledge/product/00_Foundation/02_surface_model.md`
> - `.knowledge/product/00_Foundation/07_product_priorities_and_release.md`
>
> This technical record implements those product truths. It does not redefine participants, rights, page meaning, or release priority.

## Runtime shape

Leja uses one backend application core for Workspace, Resident, Admin, public projections, and approved partner access.

```text
Workspace frontend ─┐
Resident frontend  ─┼─> NestJS application core
Admin frontend     ─┤        │
Public/partner APIs ┘        ├─ domain modules
                              ├─ application services and policy
                              ├─ PostgreSQL
                              ├─ API, worker, scheduler
                              └─ external adapters
```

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
- `frontend/resident`: individual residential and property participation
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

Workspace, Resident, and Admin may use GraphQL for composed views and commands where the graph shape is useful.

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

Every application operation resolves:

- authenticated account and Personal RIN;
- active professional operating mode;
- Organisation BRN and Membership where applicable;
- Ownership Interest, Management Mandate, or Representation Mandate;
- Staff Assignment;
- role and approval boundary;
- exact Property, Unit, Offer, participant, transaction, or service scope;
- purpose and consent;
- current source-record version and state.

Organisation identifiers, actor identifiers, mandate identifiers, and approval claims from request payloads are references to validate, not authority to trust.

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

Callers submit a task with actor, Workspace or Resident context, source references, purpose, requested output, budget, and correlation identifier. They do not supply an unrestricted provider prompt or generic database tool.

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

The finance module owns obligations, payment intents, payment signals, confirmed Payments, allocations, refunds, reconciliation, receipts, and settlement context.

Paystack is the current fiat adapter, not Leja's product identity.

Fiat payment, crypto payment, wallet, custody, escrow, settlement, and integrity anchoring remain separate capabilities with separate approval and compliance requirements.

## Witnessing and blockchain

Leja qualifies and records a witnessed event before any blockchain action.

```text
source action
→ Leja validates and commits domain outcome
→ witnessed event and outbox record
→ integrity policy selects treatment
→ optional signing, batching, anchoring, or smart-contract action
→ verification and reconciliation
→ linked integrity proof
```

Possible treatments are:

- off-chain record only;
- internally signed evidence;
- inclusion in a periodic integrity batch;
- individual anchoring;
- smart-contract execution for a justified shared rule.

Blockchain does not decide whether a Payment, viewing, mandate, maintenance completion, or dispute outcome is true. It may provide independently verifiable integrity for selected final records.

## Admin boundary

Admin is a separate frontend over the same backend application core.

Admin roles may invoke privileged support, review, recovery, compliance, and platform operations, but they cannot edit authoritative tables directly or bypass domain invariants. Every privileged action records actor, reason, scope, previous state, resulting state, and audit evidence.

## Service extraction rule

A module becomes an independent service only when measurable evidence shows a need for independent ownership, scaling, runtime, security boundary, failure isolation, data boundary, or deployment cadence.

Technology fashion, sidebar structure, or the existence of an external integration is not sufficient reason.

## Current implementation status

The architecture describes approved direction and boundaries. Each capability must state whether it is implemented, partial, scaffolded, approved, experimental, or deferred. A diagram, route, model, or provider account is not proof that the complete product capability is live.
