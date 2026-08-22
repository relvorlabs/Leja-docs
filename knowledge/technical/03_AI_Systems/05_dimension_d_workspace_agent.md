# Workspace Intelligence Agent

> **Product authority:**
> - `.knowledge/product/03_Workspace/05_workspace_intelligence.md`
> - `.knowledge/product/07_Compliance_and_Consent/05_ai_decision_limits.md`
>
> This record implements Workspace assistance without transferring domain authority to AI.

## Scope

Workspace intelligence may summarise scoped records, draft communication and documents, identify missing information, explain anomalies, suggest matches, and propose next actions.

## Context boundary

Every execution receives an authenticated actor, operating mode, firm context where applicable, mandate or assignment, precise Property or Unit scope, purpose, and permitted tools. It cannot query an unrestricted organisation-wide data pool merely because the actor belongs to the organisation.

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
