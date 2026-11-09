---
title: "Admin Application Architecture"
sidebarTitle: "Admin Application"
---

# Admin Application Architecture

> **Product authority:**
> - [02 surface model](../../product/00_Foundation/02_surface_model.md)
> - [04 fraud and disputes](../../product/02_Trust_and_Safety/04_fraud_and_disputes.md)
> - [01 consent and data rights](../../product/07_Compliance_and_Consent/01_consent_and_data_rights.md)
>
> Admin implements internal support and review. It does not create a second product truth or a privileged path around domain rules.

## Scope

Leja Admin is an internal frontend over the same NestJS application core used by Workspace and approved Presence/public access. The target capabilities below do not depend on a Resident deployment. Their actual source status and outstanding implementation are recorded in the [source audit](../00_Foundation/03_implementation_status.md).

It supports:

- platform health and operational status;
- identity and organisation review;
- fraud and anomaly review;
- dispute and correction handling;
- payment and reconciliation exceptions;
- consent, privacy, and user-rights operations;
- partner and integration governance;
- workflow and external-channel failure recovery;
- integrity and anchoring reconciliation;
- support and audit investigation.

Admin is not marketed as a customer-facing surface.

## Authentication and roles

Admin users authenticate through the approved authentication foundation and receive explicit internal roles such as operations, technical support, compliance, finance review, or super administration.

Admin role assignment is not available through customer or external-participant self-service.

Every Admin operation enforces:

- authenticated internal actor;
- assigned internal role;
- named purpose;
- exact record scope;
- reason for access or intervention;
- required dual or elevated approval;
- source version and current state;
- audit and evidence requirements.

## No database bypass

Admin does not edit authoritative tables directly.

All interventions call the same application services and domain policies used by other entry points, with explicit privileged operations where needed.

A privileged operation records:

- actor;
- reason;
- source record and version;
- previous state;
- requested action;
- resulting state;
- approval or escalation;
- audit and correction path.

A support convenience is not sufficient reason to bypass invariants.

## Platform health

The Admin dashboard reads operational telemetry such as:

- API latency and error rate;
- worker and scheduler health;
- queue backlog and dead letters;
- database and object-storage health;
- AI task latency, cost, and failure;
- workflow-engine and external-channel failures;
- payment-provider and reconciliation health;
- webhook and callback failures;
- integrity backlog and last successful anchor where enabled.

These are operational projections, not domain truth.

## Identity and organisation operations

Admin may support duplicate identity resolution, verification review, organisation review, membership or invitation exceptions, and restricted recovery procedures.

Admin does not create ownership, mandate, staff assignment, or Property authority merely because an internal actor can view the record.

Retirement work must preserve the shared identity used by professionals and existing legitimate records. A source model called `ResidentIdentity` is not permission to delete, copy or silently rename those identities. Support must distinguish account access, identity assurance, professional authority and an external contact's relationship. Linking or correcting identities requires attributable evidence and a reviewable history under [Identity Entities](../01_Domain_Model/02_identity_entities.md).

## Fraud, dispute, and correction

AI or rules may surface candidates. An authorised reviewer records the decision.

Resolution must preserve:

- source evidence;
- participant rights;
- uncertainty;
- related corrections;
- resulting restrictions or release;
- communication and notification duties;
- appeal or further review where applicable.

A fraud or dispute flag under investigation is not a final fact. People affected by a professional's record retain an appropriate correction, dispute, privacy, and support path even if they have no Leja account. Internal review must verify their relationship and identity proportionately without requiring Resident activation.

Review identifies the exact claim and terms version, actor or intermediary, authority at the time, affected scope and subsequent changes. Partial completion, inspection, acceptance, payment and publication decisions remain distinct. A remedy decision does not establish that a refund or remedial work occurred. Corrected or cleared allegations must qualify affected source projections, AI retrieval and Leja-controlled publications; external copies cannot be assumed recalled. Support may not manufacture a witness confirmation or rebuild consumer Fingerprint, requester or guest reputation from case history.

## Payment and reconciliation operations

Admin may inspect source-attributed external payment evidence, human acknowledgements, supported provider events, allocations, reversals, duplicates, partials, chargebacks, and reconciliation cases. The review path preserves the source class and never fabricates provider execution for an external payment.

Resolution uses finance application services. Support tooling cannot directly edit balances, mark a Payment confirmed without evidence, or issue a receipt from unresolved value.

## Workflow and integration operations

Admin may inspect:

- Leja workflow definition and run;
- external orchestration run reference;
- dispatch and callback evidence;
- channel credential state;
- publication or delivery result;
- retry, cancellation, and dead-letter state.

Admin may retry or terminate an approved external effect within policy. It cannot use n8n or another adapter to bypass Action Center, authority, source version, or idempotency checks.

Recovery for failed delivery, expired or withdrawn invitations, wrong recipients, forwarded links, duplicate replies and superseded terms follows the [scoped external-response contract](02_workspace_application.md#professional-workflows-with-external-participants). A replacement request uses current authority and the current version. Historical replies stay attributable to what the responder saw. Non-response leaves the actual decision pending and is not agreement, satisfaction or evidence of wrongdoing.

## AI and memory operations

Admin access to prompts, evaluations, AI executions, memory entries, and retrieval indexes is purpose-limited.

Support and compliance tools must distinguish:

- source domain fact;
- explicit user memory;
- inferred preference;
- firm memory;
- session state;
- derived retrieval index;
- AI output or proposed action.

Internal users cannot silently rewrite a person's memory or use private firm memory outside the approved purpose.

## Break-glass access

Any break-glass procedure must be separately approved, time-bound, strongly authenticated, narrowly scoped, visibly logged, and reviewed afterward.

Break-glass access does not allow destructive correction of financial, evidence, identity, or consent history.

## Implementation status

Admin capabilities may be scaffolded before activation. Each capability must state its implementation and operational readiness, including owner, runbook, audit evidence, escalation, and rollback.
