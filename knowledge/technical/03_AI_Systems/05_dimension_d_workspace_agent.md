# Workspace Intelligence Agent

**Design status:** Current professional-scope target, delivered only through evaluated task contracts. It must work without Resident history, activation, or deployment. Permitted user-supplied information can support drafts and organisation, but must remain labelled and cannot become invented witnessed history. See the [source audit](../00_Foundation/03_implementation_status.md) for what is implemented.

> **Product authority:**
> - [05 workspace intelligence](../../product/03_Workspace/05_workspace_intelligence.md)
> - [05 ai decision limits](../../product/07_Compliance_and_Consent/05_ai_decision_limits.md)
>
> This record implements Workspace assistance without transferring domain authority to AI.

## Scope

Workspace intelligence may summarise scoped records, draft communication and documents, identify missing information, explain anomalies, suggest matches, and propose next actions.

It is optional. Both a provider with an external client and a coordinator with an external provider can use the [professional service workflow](../../product/03_Workspace/07_service_delivery.md) without AI, matching or publication. A failed model or exhausted budget does not remove the supported manual path or satisfy a pending decision.

## Context boundary

Every execution receives an authenticated actor, operating mode, purpose, permitted tools and the record, relationship and authority context required by its task. Property/work authority applies when a task reads protected records or proposes work. Ordinary account and personal-profile operations retain their own permissions and do not grant property access through AI. An execution cannot query an unrestricted organisation-wide data pool merely because the actor belongs to the organisation.

## Tool boundary

Tools expose narrow application operations such as drafting a reminder, preparing an Offer, explaining a payment mismatch, summarising an assigned portfolio, or proposing a maintenance follow-up.

Tools do not expose generic database access, arbitrary payment execution, unrestricted messaging, or arbitrary smart-contract calls.

## Human authority

AI output remains a draft, explanation, recommendation, or anomaly candidate until an authorised person or verified provider confirms the consequential outcome.

Ownership, mandates, assignments, payments, occupancy, applicant decisions, fraud findings, deposit liability, and dispute resolution cannot be finalised by the agent alone.

## Memory and evidence

Conversation memory is scoped to the actor, purpose, and authorised records. Durable business state remains in domain records, not chat history. Every claim shown to a user retains provenance, uncertainty, and correction routes.

## Evaluation

Evaluate authorisation, scope leakage, unsupported claims, tool selection, cost, latency, human-review compliance, and whether the final output remains understandable to the intended Workspace participant.

## Role-specific Workspace assistance

Dimension D operates inside Workspace. It reads authorised records and supports professionals, Principals, organisations, and staff.

---

### Scope-Aware Operations

Before producing an output from protected work records, Dimension D resolves:

- actor Personal RIN;
- the [authority applicable to the task and records](../../product/02_Trust_and_Safety/02_contextual_trust_views.md#mandate-and-assignment-filter): a valid Management or Representation Mandate, verified Ownership Interest with explicit self-management, or permitted participation in the specific service request or engagement;
- for staff work, current BRN Membership and a current Staff Assignment within the firm's valid authority; delegated work remains inside the active mandate;
- the applicable approval boundary;
- relevant Property, Building, Unit, Room, Offer, Listing, Agreement, Booking, Charge, Payment or service scope, retaining unresolved physical identity explicitly;
- purpose and consent;
- source evidence.

These branches are not cumulative: solo professionals do not need firm membership or a Staff Assignment. Service participation does not grant management authority, applicant access or physical-entry permission. Expiry or revocation ends access granted by the affected relationship while preserving legitimate historical attribution. AI cannot infer authority from organisation membership, Portfolio membership, Listing publication or record creation alone, or expand an external participant's supported relationship permissions.

---

### For Solo Professionals and Organisation Staff

Dimension D may:

- organise information and documents legitimately supplied for the current Application, explain source qualifications and outstanding questions, and prepare a shortlist for human review;
- draft Agreements from confirmed Property, Unit, Offer, and party data;
- monitor Offer and Listing lifecycle separately;
- suggest that an accepted Application and confirmed deposit move an Offer to `UNDER_OFFER` and the target Unit to `RESERVED`;
- identify conflicting Agreements, Reservations, or Bookings for the same Unit and period;
- draft communication;
- monitor viewings, tasks, Charges, Payments, maintenance, inspections, and compliance;
- produce Portfolio and revenue summaries within the actor's applicable authority and record scope.

It must not suggest changing the whole multi-unit Property to `UNDER_OFFER`, `OCCUPIED`, or `SHORT_LET_ACTIVE`.

Application support must not reconstruct the retired consumer Fingerprint or use residential stability, payment consistency, market seriousness, unrelated personal history, missing Leja accounts or non-response as adverse signals. The [purpose-limited views](../../product/02_Trust_and_Safety/02_contextual_trust_views.md) define the current-case boundary.

Service assistance preserves scope and quote versions, real spending and access approvals, provider acceptance, partial work, inspection, contractual acceptance, payment and publication permission as distinct. A coordinator's report stays attributed to its source. AI can prepare a response or correction request, but cannot supply missing authority, reinterpret a superseded reply as approval of current terms, or carry old consent into repeat work. Required decisions and recovery follow the [external-response contract](../02_System_Architecture/02_workspace_application.md#professional-workflows-with-external-participants).

---

### For Principals

Dimension D may:

- summarise owned and controlled Properties and Units;
- distinguish self-managed and delegated scope;
- show mandate performance and approval queues;
- aggregate Unit occupancy at Property level;
- identify expiring Agreements, Bookings, Offers, Listings, and mandates;
- prepare deposit or security reconciliation;
- surface maintenance and condition risk by exact physical scope;
- compare professional performance inside each mandate.

---

### For Organisations

Dimension D may:

- analyse firm and staff performance within assignments;
- show active Properties, Units, Offers, Listings, Applications, Bookings, collections, tasks, and approvals by scope;
- detect actions outside mandate or assignment authority;
- monitor regulatory and licence obligations;
- surface anomalies for human review;
- produce organisation, branch, team, mandate, and staff read models.

Staff are active operators, not merely records inside a firm. Their own assigned leads, Listings, collections, tasks, funds, and outcomes remain visible to them.

---

### Human Boundary

Dimension D may classify, draft, recommend, calculate, and surface anomalies.

It may not autonomously:

- create or transfer ownership;
- grant or expand mandates;
- confirm physical Unit identity;
- confirm Payments;
- accept or reject Applications;
- reserve or occupy Units;
- publish where approval is required;
- sign Agreements;
- confirm check-in or check-out;
- deduct deposits;
- resolve disputes;
- set fraud outcomes;
- rewrite witnessed records.

---
