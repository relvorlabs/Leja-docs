---
title: "AI Governance"
sidebarTitle: "AI Governance"
---

# AI Governance

**Current delivery scope:** Optional assistance for Workspace and governed internal operations, including approved Presence assistance. Resident-specific assistance is retired with no assumed return. These are design and governance requirements, not proof that the model gateway, memory service, or every task is implemented; consult the [source audit](../00_Foundation/03_implementation_status.md).

> **Product authority:**
> - [05 workspace intelligence](../../product/03_Workspace/05_workspace_intelligence.md)
> - [Resident intelligence retirement boundary](../../product/04_Resident/06_resident_intelligence.md)
> - [05 ai decision limits](../../product/07_Compliance_and_Consent/05_ai_decision_limits.md)
> - [Purpose-limited evidence views](../../product/02_Trust_and_Safety/02_contextual_trust_views.md)
> - [Service delivery and external responses](../../product/03_Workspace/07_service_delivery.md)
>
> This record governs model, prompt, tool, memory, evaluation, cost, and human-review behaviour.

## Locked authority boundary

AI may classify, extract, summarise, draft, rank for review, recommend, and surface anomalies.

AI may not by itself finalise:

- ownership or mandate changes;
- Membership, role, or assignment changes;
- Property or Unit truth;
- Payment confirmation, refund, waiver, or payout;
- Application acceptance or rejection;
- Agreement signature;
- Booking, occupancy, check-in, or check-out;
- Listing publication where approval is required;
- deposit deduction;
- fraud outcome;
- dispute resolution;
- formal legal communication;
- witnessed-event correction.

The owning application service and authorised person or verified provider remain responsible for consequential state.

## Registered task requirement

Every production AI operation uses a registered task.

Every AI dimension must identify the source records it reads, the physical and authority scope, the human decision it supports, the professional or internal experience it serves, the action requiring confirmation, and the resulting domain event if approved. Retired consumer tasks are not eligible contexts. These questions cannot be answered by assuming access to every role held by one person.

A task definition includes:

- purpose and participant;
- permitted source records;
- memory scopes;
- output schema;
- permitted tools;
- risk class;
- human-review rule;
- latency and cost budget;
- model policy;
- retry and fallback policy;
- evaluation set;
- owner and review condition.

Unregistered prompts and direct provider calls are not production paths.

## Facts, inference, and proposals

Material outputs distinguish:

```text
source facts
inferences
recommendations
unknowns
proposed actions
```

A schema-valid output is not automatically factually correct. Source records and application invariants remain authoritative.

## Confidence and uncertainty

Confidence belongs to the AI execution or individual extracted field, not as a permanent universal field forced onto every domain record.

Task-specific review policy may consider:

- model confidence where meaningful;
- source coverage;
- evidence conflicts;
- extraction agreement;
- data freshness;
- out-of-distribution signals;
- consequence severity.

Thresholds are task-specific and evaluated. There is no universal confidence ladder that applies to every feature.

## Human review architecture

When human action is required:

1. the AI or workflow produces a proposed action and evidence summary;
2. Leja creates or links an Action Center item;
3. the reviewer sees source records, uncertainty, expected consequence, and available decisions;
4. approval or denial is recorded in Leja;
5. the owning application service revalidates authority, source version, state, and policy;
6. the source transition and audit are recorded;
7. external continuation may resume after the Leja decision.

The model, workflow engine, or external channel cannot approve its own proposal.

The exact claim or terms version, responder identity and authority assurance, covered scope and source must survive review. A provider completion report, inspection, contractual acceptance, payment confirmation, qualified witness and permission to publish are different outcomes. Missing required decisions stay pending; optional corroboration is not a substitute. Forwarded, replayed, expired, superseded, partial or corrected responses follow the [external-response contract](../02_System_Architecture/02_workspace_application.md#professional-workflows-with-external-participants). Non-response is neither agreement nor evidence of misconduct.

## Tool governance

Tools are narrow application operations.

Each tool defines:

- permitted task and caller;
- required actor or service identity;
- source and tenant scope;
- validation and policy;
- idempotency;
- cost or spend limit;
- approval requirement;
- audit and evidence;
- cancellation and rollback where possible.

Generic SQL, unrestricted record mutation, arbitrary payment execution, unrestricted messaging, broad file access, and arbitrary blockchain execution are prohibited.

## Agentic execution

Agentic runs are allowed only when multi-step adaptation is necessary.

They require:

- bounded goal;
- narrow tool allowlist;
- maximum steps, tokens, spend, and runtime;
- clear stop and failure conditions;
- no self-extension of permissions;
- cancellation and replay handling;
- evidence and tool trace;
- escalation on uncertainty or conflict;
- human review at consequential boundaries.

A failed parser, provider timeout, or contradictory result must not cause an unbounded loop.

## Memory governance

### Memory classes

- deterministic current context;
- temporary session or task state;
- explicit personal preference;
- inferred personal preference;
- solo Workspace memory;
- firm Workspace memory;
- relationship or object memory;
- source-linked episodic memory;
- rebuildable retrieval index.

Domain records are not AI memory.

### Required metadata

A durable memory record includes:

- subject and owner;
- scope;
- purpose;
- source and provenance;
- sensitivity;
- confidence and evidence where inferred;
- creation and last-confirmed time;
- effective period and expiry;
- correction, restriction, and deletion behaviour;
- access policy;
- model or rule version that created it.

### Personal and firm separation

Firm memory remains with the firm. It may include brand voice, policies, market focus, campaign strategy, operating procedures, and approved terminology.

A departing professional loses current access to firm memory and credentials. Portable personal preferences and qualified proof of work may remain without exposing private firm records.

### User control

Users can understand, correct, restrict, or remove eligible memory. Sensitive inferred memory requires stronger justification and may require confirmation before use.

A small number of interactions must not silently become permanent truth.

Professional working preferences and relevant source-linked case context must not become consumer reputation. Corrections, disputes, source expiry and access restrictions qualify affected memory, retrieval and generated claims. Leja-controlled publications must reflect applicable qualifications; universal recall of downloaded or independently published copies is not promised.

## Interaction analytics

UI events are structured analytics, not automatic model calls.

Deterministic processing computes funnels, frequency, repeated errors, accepted suggestions, edit distance, and common actions.

Periodic semantic interpretation may produce candidate memory or product insight from aggregated patterns. Candidates pass purpose, privacy, scope, evidence, confidence, expiry, and duplication checks.

## Prompt and context security

External messages, social comments, documents, webpages, attachments, and provider payloads are untrusted data.

Controls include:

- separation of instructions, source data, and retrieved memory;
- content-length and file-type limits;
- sanitisation and structured extraction;
- tool allowlists;
- no automatic side effects from public content;
- schema validation;
- post-tool application validation;
- source citations for material claims;
- human review for high-impact actions.

## Prompt and tool version control

Prompts, output schemas, task definitions, tool policies, retrieval policies, and memory extraction policies are versioned like code.

Changes include:

- reason and intended effect;
- evaluation results;
- reviewer;
- migration or compatibility impact;
- rollout and rollback plan;
- monitoring condition.

## Fairness and thin-data protection

Evaluation is risk-based and use-case-specific.

It examines subgroup and intersectional outcomes, false positives and negatives, ranking exposure, calibration, evidence coverage, thin-data behaviour, location and device effects, payment-channel effects, language performance, appeal, correction, and reviewer consistency.

Missing Leja history, a missing account, refusal to enrol or non-response is not adverse evidence. The [consumer Trust Fingerprint and its dimensions](../../product/09_Trust_Fingerprint/01_trust_fingerprint_overview.md) are retired. They must not survive as renamed professional scores, applicant or guest profiles, requester difficulty, payment or residential trajectories, or cross-role consumer inference. Permitted professional evidence and legitimately supplied current-case information remain qualified by purpose, authority, source, period, uncertainty and correction.

A material fairness issue may pause the affected model, signal, ranking, or workflow while preserving unrelated product activity.

Remediation is truthful and reviewable. Known bias is not disguised as an unrelated routine update.

## Cost governance

Every execution is metered by actor, Workspace, feature, task, workflow, provider, model, tokens or units, latency, retries, estimated provider cost, customer-billable classification, prompt version, and outcome.

Budgets apply by:

- user;
- solo or firm Workspace;
- feature;
- task;
- workflow;
- hour, day, and month;
- agentic run.

Approaching a limit may trigger cache reuse, smaller permitted model, fewer variants, asynchronous processing, deterministic fallback, explicit confirmation, or termination.

Model failure, disabled matching or exhausted budget must leave the supported manual professional workflow usable. Required approvals still apply, and a failed task cannot be reported as completed. AI availability, public history, publication and institutional acceptance are not prerequisites for existing professional work.

A workflow cannot continue calling models merely because its parser or schema handling failed.

## Evaluation and release

Each task or agentic workflow has representative evaluation data and release gates for:

- authorisation and scope;
- source-grounding;
- unsupported claims;
- schema validity;
- forbidden-action avoidance;
- tool selection;
- prompt injection;
- low-confidence escalation;
- fairness and regional language;
- memory leakage;
- cost and latency;
- human edit, override, and acceptance;
- version regression.

A provider, model, prompt, tool, or memory-policy change is reversible and may not silently redefine the product.

## External workflow engines

n8n and other orchestration adapters call registered AI tasks through the ModelGateway.

They do not keep independent production prompts, provider credentials, memory, safety policy, or usage accounting for Leja AI features.

## Incident and audit

AI incidents preserve task, source references, context policy, memory references, provider and model, prompt and tool versions, output, tool calls, human review, consequence, cost, and remediation.

Access to raw prompts, outputs, memory, and source data remains purpose-limited and protected from unrelated internal inspection.
