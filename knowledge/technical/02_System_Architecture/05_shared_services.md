---
title: "Shared Services"
sidebarTitle: "Shared Services"
---

# Shared Services

**Design status:** Target shared capabilities for the professional release. This is not an implemented-service inventory; see the [source audit](../00_Foundation/03_implementation_status.md). These capabilities must not require Resident activation or deployment, and must preserve scoped external-participant access and correction rights.

> **Product authority:**
> - [02 surface model](../../product/00_Foundation/02_surface_model.md)
> - [05 workspace intelligence](../../product/03_Workspace/05_workspace_intelligence.md)
> - [01 communication and reviews](../../product/08_Communication/01_communication_and_reviews.md)
>
> Shared services support multiple capability modules. They do not become alternate owners of product truth.

## AI control plane

All production model access passes through the AI module's ModelGateway and task registry.

The gateway owns provider selection, prompt and schema versioning, tool policy, source retrieval, memory retrieval, structured-output validation, retries, fallback, cost and usage metering, evaluation, provenance, and review state.

Domain modules and external workflow engines do not call model providers directly.

## Memory service

Leja memory is a governed application capability, not provider chat history and not an n8n memory node.

It distinguishes:

- deterministic current UI and object context;
- short-lived session and task state;
- explicit personal preferences;
- inferred preferences with evidence, confidence, decay, and expiry;
- solo Workspace memory;
- firm Workspace memory;
- relationship and object memory;
- episodic professional memory linked to source records;
- permanent domain truth;
- rebuildable retrieval indexes.

Every durable memory entry records subject, scope, purpose, source, provenance, sensitivity, confidence where inferred, effective period, expiry, correction, restriction, and deletion behavior.

Firm memory remains with the firm. Portable personal preferences and proof of work cannot reveal private firm records.

Permitted working preferences and scoped professional or current-case context do not authorise consumer reputation. The retired Trust Fingerprint and its dimensions must not be reconstructed as memory, a trajectory, requester difficulty or guest reliability. Source corrections and restrictions qualify affected retrieval and generated outputs under [AI Governance](../03_AI_Systems/09_ai_governance.md).

## Workflow service

Leja's workflow capability owns product-facing definitions, versions, triggers, conditions, scope, actions, approval requirements, run state, failure handling, ownership, and result references.

A workflow may execute natively or through an external workflow adapter.

The workflow service:

- validates definition and scope;
- creates durable run state;
- emits dispatch events through the outbox;
- creates Action Center items at human-decision boundaries;
- records continuation and result references;
- reconciles external execution outcomes;
- keeps business state independent from external execution retention.

## Integration and workflow gateway

The integration platform maps Leja events or workflow runs to approved external templates.

It issues short-lived scoped service credentials and exposes purpose-specific projection and callback endpoints.

External orchestration receives an envelope containing references such as event ID, event type, Workspace context, actor or service identity, authority snapshot, subject references, workflow template, correlation ID, idempotency key, classification, and callback reference.

The gateway never supplies unrestricted database credentials or a permanent token with cross-tenant access.

## n8n boundary

An isolated n8n deployment may support:

- Presence publishing and channel analytics;
- social, email, CRM, and messaging integrations;
- schedules and recurring external jobs;
- media-processing coordination;
- external lead and event ingestion;
- delivery retries and provider-specific branching;
- low-risk notifications and operational synchronisation.

n8n does not own:

- Personal RIN, BRN, Membership, or Staff Assignment;
- Property, Unit, authority, Agreement, Booking, or occupancy truth;
- Payment confirmation or financial ledger state;
- Action Center approval;
- canonical Communication threads;
- durable user or firm memory;
- qualified evidence views, witnessed events, or integrity policy;
- Leja's canonical workflow definition or run result.

The editor is not exposed to ordinary Leja users. Product users configure Leja-domain workflows, not raw nodes, credentials, code, or webhook URLs.

Customer-owned third-party credentials require a separate licensing, security, isolation, support, and commercial decision before production dependence.

## Messaging and notification

Communication source records live in the communication capability.

Shared delivery adapters may support in-app, email, SMS, push, messaging platforms, social direct messages, or partner webhooks.

Delivery state remains explicit: queued, sent, delivered, failed, retrying, expired, or cancelled as appropriate.

A delivery result cannot change Payment, Agreement, Booking, Application, mandate, or dispute state by itself.

Manual entry, imported evidence, directly received messages and supported synchronized channels retain their different sources and delivery guarantees. A coordinator's account of an external provider's response is not a direct provider submission. Supported response handling binds the exact request and version, action, purpose, responder assurance and covered scope under the [external-response contract](02_workspace_application.md#professional-workflows-with-external-participants). Expiry, withdrawal, forwarding, replay, superseded terms, partial responses, failed delivery and non-response require explicit pending/failure state and a supported recovery or human alternative. A shared adapter never creates authority or acceptance.

## Audit and evidence

Audit records who invoked which operation, under which context, against which source version, and with what result.

Qualified witnessed events and integrity records remain in the evidence-and-trust capability. An audit event, message, source update, model output or uploaded file is not automatically a witnessed outcome. Qualification preserves the exact source claim, version, authority, confirmation and correction state; it does not collapse report, inspection, contractual acceptance, money and publication permission into one status.

Audit failure handling follows risk:

- a consequential write must not become silently unaudited;
- non-critical telemetry failure may not block the source operation but must create visible operational debt;
- retry and manual recovery preserve correlation and source references.

## Object storage

Object storage holds authorised files and binary evidence behind short-lived signed access.

Metadata, ownership, scope, hash, classification, retention, and source relationship remain in PostgreSQL.

External workflow engines and model providers receive only the exact authorised file or derived projection required for the task.

## Redis and queueing

Redis may support queues, throttling, cache, short-lived locks, session coordination, and transient job state.

Durable workflow state, approvals, memory, finance, identity, consent, and evidence remain in PostgreSQL.

Queue delivery is at-least-once where applicable. Consumers are idempotent, observable, cancellable where supported, and able to route terminal failures to dead-letter and operator review.

## Search and retrieval

Structured filters and relational queries remain the default for exact search.

Semantic retrieval is a derived aid. Search or vector indexes are permission-filtered, versioned, and rebuildable from source records.

A model may extract query intent or filters, but the source system executes the search and returns authorised results.

## Observability

Shared-service monitoring includes:

- queue depth, wait time, attempts, cancellation, and dead letters;
- workflow dispatch, external run, callback, and reconciliation;
- provider and channel rate limits, credential expiry, and failure;
- model task, tokens, cost, latency, schema validity, and fallback;
- memory writes, retrieval, correction, expiry, and access denial;
- notification and webhook delivery;
- object-storage access and processing;
- audit and integrity backlog;
- tenant and scope policy violations.

## Failure isolation

If n8n, a model provider, a channel, Redis, or blockchain is unavailable:

- source Property, Agreement, Booking, Payment, Communication, consent, and evidence records remain available;
- new external effects remain queued or explicitly failed;
- users see honest pending or failed state;
- retries resume through Leja-controlled state;
- an adapter outage does not rewrite source truth.

The supported manual or deterministic professional workflow must remain useful without optional AI, matching, publication or anchoring. This does not remove a real approval, signature or acceptance requirement: the affected action remains pending until its source contract is satisfied. A degraded route must state its actual delivery and evidence limits.
