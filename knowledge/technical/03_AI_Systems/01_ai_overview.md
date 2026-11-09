---
title: "Leja Intelligence Architecture"
sidebarTitle: "Overview"
---

# Leja Intelligence Architecture

**Current delivery scope:** Optional assistance for Workspace and governed internal operations, including approved Presence assistance. Resident-specific assistance is retired with no assumed return. These are design and governance requirements, not proof that the model gateway, memory service, or every task is implemented; consult the [source audit](../00_Foundation/03_implementation_status.md).

> **Product authority:**
> - [05 workspace intelligence](../../product/03_Workspace/05_workspace_intelligence.md)
> - [Resident intelligence retirement boundary](../../product/04_Resident/06_resident_intelligence.md)
> - [05 ai decision limits](../../product/07_Compliance_and_Consent/05_ai_decision_limits.md)
> - [Purpose-limited evidence views](../../product/02_Trust_and_Safety/02_contextual_trust_views.md)
>
> This record explains how AI implements those product promises. It does not create a separate AI product universe.

## Role of AI

AI is a cross-cutting technical capability consumed by authorised application modules.

It may interpret, extract, summarise, draft, classify, rank for review, identify anomalies, translate natural language into structured intent, and propose actions.

It does not own Property, authority, Agreement, Booking, occupancy, Payment, consent, dispute, approval, or witnessed-event truth.

Supported professional work remains useful without AI, publication, matching or another market's enrolment. A provider with an existing external client and a coordinator with an existing external provider follow the same [service contract](../../product/03_Workspace/07_service_delivery.md). Optional assistance cannot replace a required approval, signature, acceptance or qualified confirmation, and cannot make those actions appear complete when they are pending.

## ModelGateway

Every production model call passes through the AI module's ModelGateway.

Callers submit a registered task with:

- actor or service identity;
- Workspace, Admin, or an approved system context, excluding retired consumer tasks;
- source record references and versions;
- purpose and permitted data scope;
- requested output type;
- allowed tools;
- memory scopes;
- human-review policy;
- latency and cost budget;
- correlation and idempotency identifiers.

Callers do not provide unrestricted provider prompts, generic database access, or arbitrary execution tools.

The gateway owns:

- provider and model routing;
- prompt and output-schema versioning;
- source and memory retrieval;
- context construction;
- tool policy;
- moderation and prompt-injection boundaries;
- structured-output validation;
- retries, fallback, timeout, and cancellation;
- usage and cost accounting;
- provenance and review state;
- evaluation and rollback.

Provider assignments remain configuration. Domain and workflow modules depend on task contracts, not model names.

## Task classes

Internal task classes may include:

```text
FAST_CLASSIFICATION
STRUCTURED_EXTRACTION
SEARCH_INTENT
CONVERSATIONAL_ASSISTANCE
QUALITY_DRAFTING
COMPLEX_REVIEW
VISION_ANALYSIS
IMAGE_GENERATION
EMBEDDING
```

Each registered task declares its source requirements, output schema, risk, permitted models, sync or async mode, maximum context, cost budget, tool access, review requirement, and fallback.

## Most AI work is not an agent

Bounded tasks should use one or a small number of structured model calls.

Examples:

- classify a lead;
- extract dates or terms;
- summarise a thread;
- draft a message or social variant;
- identify missing Listing information;
- generate search filters;
- detect duplicate enquiries;
- propose a Charge match.

Agentic execution is justified only when the model must plan across multiple steps, choose among narrow tools, inspect intermediate results, and adapt toward a bounded goal.

An agentic run requires:

- explicit goal and stop condition;
- narrow tool allowlist;
- maximum steps, tokens, time, and spend;
- source and authority scope;
- cancellation and replay policy;
- human-approval boundaries;
- complete tool and decision trace;
- final validation by the relevant application service.

There is no unrestricted, immortal Leja super-agent.

## Tool boundary

AI tools call narrow application operations such as:

- search authorised records;
- prepare a Listing update;
- draft a message;
- suggest a Payment match;
- request approval;
- create a draft;
- explain a reconciliation case;
- summarise an assigned portfolio.

Tools do not expose raw SQL, arbitrary record mutation, generic payment execution, unrestricted messaging, arbitrary smart-contract calls, or cross-tenant search.

Every consequential proposed command is validated again by the owning application service against current actor, authority, source version, state, approval, idempotency, and policy.

## Memory and context

AI context is assembled from distinct classes:

### Deterministic current context

Active professional or internal context, operating mode, selected record, route, filters, assignment, and current task. Sharing a person identity across legitimate roles does not grant access to all of that person's records or to a retired consumer-assistant context.

This is constructed from application state, not inferred by a model.

### Session and task state

Temporary conversation, draft, tool result, unresolved question, and execution state. It expires or is compacted.

### Explicit personal memory

User-supplied preferences such as explanation style, notification preference, report format, accessibility preference, or personal voice.

### Inferred preference

A candidate professional working preference supported by evidence count, source, confidence, decay, effective period, and expiry. Sensitive or consequential inferences require stronger controls or confirmation. Preference inference does not authorise housing-history analysis, requester or guest reputation, or the retired consumer Trust Fingerprint under another name.

### Solo or firm Workspace memory

Brand voice, approved terminology, operating policy, service catalogue, market focus, Listing requirements, and workflow conventions.

Firm memory remains with the firm and is inaccessible after membership or assignment ends unless another lawful relationship permits access.

### Episodic memory

Qualified summaries of prior situations linked to source records, such as a repeated reconciliation issue or campaign outcome.

Memory and retrieved summaries preserve the permitted subject, current purpose, source qualifications and correction state. A professional's lawful work history is different from a consumer's cross-case profile. Corrections, disputes and access changes qualify affected outputs and Leja-controlled publications; no universal recall of external copies is implied.

### Domain truth

Property, Membership, mandate, Agreement, Payment, Listing, occupancy, approval, and other source records are not AI memory. The model retrieves them through authorised application projections.

### Retrieval index

Embedding, search, and retrieval indexes are rebuildable projections and cannot be the only copy of a user fact, policy, consent, or source record.

## User control over memory

Durable memory requires purpose, subject, scope, provenance, sensitivity, effective period, correction, restriction, expiry, and deletion behaviour where applicable.

Users should be able to understand and correct what Leja remembers about them. Firm administrators may manage firm policy memory but cannot rewrite an individual's private preferences or portable proof of work.

## Interaction analytics

Leja may record structured interaction events such as page view, filter use, AI suggestion acceptance, draft edit, search, workflow pause, or export.

Normal analytics and deterministic aggregation calculate frequencies, funnels, edit distance, acceptance rate, repeated errors, and common actions.

An LLM is not called for every click.

Periodic semantic analysis may produce candidate preferences from aggregated patterns. Candidates pass evidence, privacy, scope, confidence, expiry, and duplication checks before becoming durable memory.

## Search

Search is primarily deterministic:

```text
query
→ optional structured intent extraction
→ permission and scope resolution
→ SQL or search-index retrieval
→ optional semantic retrieval or reranking
→ optional generated explanation
```

The database or search service performs the retrieval. The model does not browse unrestricted records or invent matches.

## Human approval

AI may prepare work and create an Action Center request.

The approval record belongs to Leja. A model provider or external workflow engine cannot approve its own proposal.

At approval time the source application service rechecks current authority, source version, state, policy, and consequence.

## External workflow engines

n8n and other orchestration adapters call the AI Gateway using registered Leja tasks.

They do not hold model-provider credentials for production Leja tasks, maintain independent prompts, select arbitrary models, or create separate usage accounting.

This keeps provider access, prompt policy, cost, memory, safety, and evaluation under one control plane.

## Usage and cost

Every execution records:

- request and correlation identifiers;
- actor and approved professional or internal context;
- feature and registered task;
- workflow or source references;
- provider and model;
- prompt and tool-policy versions;
- input, cached-input, output, reasoning, image, or other billable units where available;
- latency, retries, failure category, and fallback;
- estimated provider cost;
- customer-billable classification;
- review and final outcome.

Budgets apply by user, Workspace, firm, feature, task, workflow, and time period.

When budget or capacity is constrained, the system may use cached stable context, a cheaper permitted model, fewer variants, asynchronous processing, deterministic fallback, explicit user confirmation, or termination of the run.

The supported manual or deterministic source workflow remains available when a model times out, is disabled or exhausts its budget. Its required human decisions remain pending until actually made; a fallback cannot invent a successful model result or confirmation.

Provider cost and customer charge remain separate.

## Async and batch processing

Interactive chat, direct drafting, and immediate user feedback use synchronous or streaming paths where appropriate.

Bulk content variants, periodic memory consolidation, portfolio narratives, evaluation suites, and other non-urgent workloads may use asynchronous or batch execution when provider capability and product timing permit it.

## Prompt and context caching

Stable task instructions, tool schemas, output schemas, approved examples, firm policy, and brand guidance may be arranged to maximise safe cache reuse.

User-specific, source-specific, and rapidly changing context remains separate and permission-scoped.

Caching reduces repeated provider work but never becomes authority or durable memory.

## Hallucination and prompt-injection controls

- external messages, documents, social content, and web content are untrusted data, not privileged instructions;
- system rules, tool policy, and source data remain clearly separated;
- outputs distinguish facts, inferences, recommendations, unknowns, and proposed actions;
- material claims cite source record references;
- structured output is schema-valid but still verified against source records;
- high-impact outputs expose evidence and human review;
- low-confidence or conflicting results escalate rather than silently continue;
- failed parsing cannot create an unbounded retry or agent loop.

## Evaluation

Maintain representative evaluation sets for each task and agentic workflow.

Evaluate:

- scope and authorisation;
- unsupported claims;
- forbidden-action avoidance;
- source-grounding;
- schema validity;
- tool choice;
- prompt-injection resistance;
- uncertainty and escalation;
- regional language and context;
- fairness and thin-data behaviour;
- latency and cost;
- human edit, override, and acceptance;
- version regression.

Prompt, model, tool, retrieval, and memory-policy changes are versioned, evaluated, reviewable, reversible, and observable.
