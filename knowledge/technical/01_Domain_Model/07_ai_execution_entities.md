---
title: "AI Execution and Memory Entities"
sidebarTitle: "AI Execution & Memory"
---

# AI Execution and Memory Entities

**Scope and status:** Target structures for optional professional assistance in Workspace and governed internal operations; see the [source audit](../00_Foundation/03_implementation_status.md) for implementation limits. Resident-specific assistance and consumer task/memory contexts are retired, with no assumed return. The professional source workflow remains useful without AI, matching, publication or witnessed history.

> **Product authority:**
> - [05 workspace intelligence](../../product/03_Workspace/05_workspace_intelligence.md)
> - [Workspace service delivery](../../product/03_Workspace/07_service_delivery.md)
> - [05 ai decision limits](../../product/07_Compliance_and_Consent/05_ai_decision_limits.md)
>
> This record models AI operations and memory without turning model output into domain truth.

## AI task definition

A registered AI task defines:

- stable task key and version;
- product purpose and owning capability;
- permitted participant and surface contexts;
- allowed source-record types;
- allowed memory scopes;
- input and output schema versions;
- model policy;
- permitted tools;
- review and escalation policy;
- latency, token, step, and cost budgets;
- evaluation set and release state.

## AI execution

An AI Execution records one bounded task or agentic run.

It includes:

- request and correlation identifiers;
- responsible professional/internal actor reference, including Personal RIN where established, or scoped service principal;
- Workspace, Admin, or system context and its permitted task purpose;
- firm or solo operating context where applicable;
- task definition and version;
- source references and versions;
- retrieved memory references;
- provider, model, and region where relevant;
- prompt, output-schema, tool-policy, and retrieval-policy versions;
- input, cached-input, output, reasoning, image, or other usage units where available;
- estimated provider cost and billable classification;
- latency, attempts, fallback, timeout, cancellation, and failure category;
- structured output and validation state;
- human review requirement and outcome;
- final source-operation reference if an authorised command is later accepted.

The execution does not own the resulting Property, Listing, Payment, Agreement, or other domain state.

## AI field evidence

An extracted or inferred field may record:

- proposed value;
- source location or evidence reference;
- task-specific confidence;
- conflicts and alternatives;
- validation result;
- reviewer decision.

Confidence belongs to the execution or field. It is not a permanent universal field forced onto every domain record.

## Tool invocation

A Tool Invocation records:

- AI execution;
- registered tool and version;
- proposed parameters;
- actor and authority context;
- source versions;
- idempotency key;
- policy decision;
- approval requirement;
- execution status;
- response or error;
- resulting source-operation reference.

Generic SQL, unrestricted record mutation, arbitrary payment execution, and broad cross-tenant search are not valid tools.

## Action proposal

An Action Proposal connects AI output to a potential source transition.

It includes:

- target application operation;
- source record and version;
- expected consequence;
- supporting evidence and uncertainty;
- required reviewer or approval policy;
- expiry;
- Action Center reference;
- approval, denial, cancellation, or stale outcome.

Approval does not directly mutate the source. The owning application service revalidates the current state.

A task cannot substitute a completion report, inspection, payment result or publication approval for a different required decision. For external participants, the owning workflow preserves responder assurance, the exact claim/version, actual source and supported recovery. No model output, silence, repeated response or forwarded link supplies missing authority or qualified witnessing.

## Conversation session

A Conversation Session stores temporary Ask Leja context:

- participant and surface;
- current operating context;
- purpose;
- selected record references;
- message references or compacted summary;
- temporary tool results;
- expiry and deletion state.

It is not the permanent record of Property, Agreement, Payment, membership, or user identity.

## Memory record

A Memory Record represents a durable, purpose-limited item used to personalise or continue assistance.

Required fields include:

- subject Personal RIN, BRN, Workspace, relationship, or object;
- memory class;
- owner and scope;
- purpose;
- content or structured value;
- source references and provenance;
- explicit or inferred origin;
- sensitivity;
- confidence and evidence count where inferred;
- creation, last confirmation, effective, and expiry times;
- access policy;
- correction, restriction, and deletion state;
- extraction rule or model version.

Memory classes include:

```text
PERSONAL_EXPLICIT
PERSONAL_INFERRED
SOLO_WORKSPACE
FIRM_WORKSPACE
RELATIONSHIP
OBJECT
EPISODIC
```

Firm memory cannot be read after the actor's firm access ends unless another valid relationship and purpose permit it.

Personal memory here supports permitted professional working preferences, not a revived household assistant or a consumer reputation profile. Current-Application assistance uses legitimately supplied evidence for that Application. Neither memory nor derived analysis reconstructs retired Trust Fingerprint dimensions or unrelated applicant, requester or guest history. A contact or response does not grant consent to broader inference.

## Memory candidate

A Memory Candidate is an unaccepted proposal produced from user input or aggregated interaction patterns.

It records source events, evidence count, proposed scope, confidence, sensitivity, expiry, and whether user confirmation is required.

A candidate does not become durable memory until policy accepts it.

## Interaction event

An Interaction Event records structured product use such as page view, filter application, AI suggestion acceptance, draft edit, search, workflow pause, or report export.

These events support deterministic analytics. They do not trigger an LLM call individually and do not automatically become user memory.

## Retrieval index reference

A Retrieval Index Reference points from a rebuildable search or vector representation to its source record, version, classification, tenant, scope, and expiry.

Deleting, restricting, correcting, or reclassifying the source record invalidates or rebuilds the derived index entry.

The index is never the only copy of the fact.

## Payment review

A Payment Review is an AI- or rule-assisted analysis of a payment signal before confirmation.

It stores source evidence, extracted fields, candidate Charges, task execution, uncertainty, and reviewer outcome.

The Payment is created or confirmed only through the finance application service after the relevant authorised human review or verified provider result. Human acknowledgement and provider confirmation retain distinct source qualifications under [Financial Entities](04_financial_entities.md); an external report does not require a fabricated provider transaction. AI analysis is optional and does not move funds or confer witnessed status.

## Document parse result

A Document Parse Result stores source-file reference and hash, extracted candidate fields, evidence locations, conflicts, task execution, validation, and import outcome.

Import is a separate authorised operation. Parsing does not create Property, Unit, ownership, mandate, Agreement, Charge, or occupancy truth automatically.

## Anomaly signal

An Anomaly Signal is advisory. It stores signal type, relevant source records, period, severity, explanation, uncertainty, suggested review, task execution, and resolution.

A signal does not become a fraud fact, risk label, or source-state transition without the governed human process.

## Invariants

- AI execution, memory, interaction analytics, retrieval indexes, and domain truth remain separate.
- Every AI execution is attributable, metered, versioned, and reviewable.
- Every durable memory item has subject, scope, purpose, provenance, access, and lifecycle.
- Firm memory stays with the firm.
- Conversation history is not permanent truth.
- A model output cannot mutate a source record without an authorised application operation.
- Derived indexes are rebuildable and follow source correction, restriction, and deletion.
- Model timeout, budget exhaustion or unavailable matching leaves the supported manual workflow and pending decisions usable.
- Retired consumer contexts and dimensions do not become professional scores, hidden eligibility labels or cross-case participant profiles.
