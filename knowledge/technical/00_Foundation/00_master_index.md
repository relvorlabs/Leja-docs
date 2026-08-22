# Leja Technical Knowledge Index

## Purpose

Technical knowledge explains how Leja is engineered to deliver the product truth defined in `.knowledge/product/**`.

It owns architecture, domain implementation, APIs, integrations, AI systems, payment mechanics, billing mechanics, security controls, integrity proofs, internal operations, migrations, testing, observability, and rollback.

## One-way dependency

Technical knowledge depends on product knowledge.

Before changing implementation, read the relevant product owner. A technical document may explain how a promise is delivered. It may not redefine the promise, audience, product meaning, domain language, user rights, or release priority.

Start with the Product Constitution, Surface Model, Witnessing Model, Property Domain Constitution, Product Priorities, and the exact product capability being implemented.

If implementation cannot satisfy product truth, implementation is incomplete. Product truth is not weakened to match current code.

## Decision states

- **LOCKED BOUNDARY**: an engineering invariant required for product meaning, security, correctness, privacy, or recoverability.
- **ACTIVE CHOICE**: the current selected technology or architecture, replaceable through a deliberate decision.
- **PROVISIONAL**: under evaluation or dependent on evidence, scale, provider capability, or legal review.
- **DEFERRED**: outside the current implementation plan.

## Implementation status

- **IMPLEMENTED**: operating in the relevant environment with tests and ownership.
- **PARTIAL**: some paths operate, but the capability contract is incomplete.
- **SCAFFOLD**: structure or placeholder exists without the complete capability.
- **APPROVED**: accepted design that is not yet implemented.
- **EXPERIMENTAL**: reversible trial.
- **DEFERRED**: not being built now.

A detailed design is not proof that working code exists. Every technical record must distinguish decision state from implementation status.

## Authority map

1. `01_engineering_decisions.md` owns major architecture choices, reasons, constraints, and review conditions.
2. `02_delivery_and_release.md` maps product priorities to implementation capabilities and release gates.
3. `../01_Domain_Model/` owns domain, persistence, event, and migration structures.
4. `../02_System_Architecture/` owns application, process, frontend, module, and integration boundaries.
5. `../03_AI_Systems/` owns model access, tools, agents, evaluation, cost, memory, and AI governance.
6. `../04_Payments_Billing_and_External_Access/` owns provider integration, financial records, usage, entitlements, invoicing, APIs, and external developer access.
7. `../05_Trust_Integrity_and_Blockchain/` owns evidence lifecycle, signing, integrity commitments, anchoring, and reconciliation.
8. `../06_Privacy_Compliance_and_Security/` owns consent enforcement, sensitive-data controls, security, bias review, and compliance operations.
9. `../07_Product_Surface_Contracts/` owns technical readiness contracts for product surfaces and capability families.
10. `../08_Internal_Operations/` owns Admin, support, review, and platform-operations tooling.

A scoped file may expand its owner. It may not create a second global authority.

## Technical map

- `00_Foundation/`: engineering decisions and delivery model
- `01_Domain_Model/`: domain entities, persistence, events, migrations, and consistency rules
- `02_System_Architecture/`: application boundaries, processes, shared services, frontends, and module interaction
- `03_AI_Systems/`: model gateway, tools, agents, evaluation, memory, and derived intelligence
- `04_Payments_Billing_and_External_Access/`: payment providers, accounting, usage billing, APIs, webhooks, and independent developer access
- `05_Trust_Integrity_and_Blockchain/`: witness lifecycle, integrity proofs, blockchain intents, retries, and reconciliation
- `06_Privacy_Compliance_and_Security/`: consent enforcement, security, data protection, payment compliance, and bias audits
- `07_Product_Surface_Contracts/`: implementation contracts tied to product outcomes
- `08_Internal_Operations/`: Admin, support, fraud review, compliance review, and operational resolution

Technical numbering restarts independently from product numbering.

## Claim ownership

Every important technical claim has one owner. Other documents reference the owner rather than restating a competing version.

Product meaning remains in product knowledge. Technical knowledge owns only the implementation needed to preserve it.

## Change protocol

A major technical change records the affected product truth, decision state, implementation status, problem, selected approach, operating constraints, migration effects, observability, rollback, ownership, and review condition.

Git and pull-request history preserve discarded approaches. Obsolete architecture debates do not remain in active technical knowledge.
