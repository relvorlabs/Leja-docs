# Leja Technical Knowledge Index

## Purpose

Technical knowledge explains how Leja is engineered to deliver the product truth defined in `knowledge/product/**`.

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

A detailed design is not proof that working code exists. Every technical record must distinguish decision state from implementation status. Start with the [pinned application source audit](03_implementation_status.md), which records source presence, placeholders, missing domains, existing Resident paths, and the application isolation work still required. Source inspection alone does not meet the IMPLEMENTED definition above.

The active delivery scope is Workspace with Presence in one Leja product. Resident-specific architecture and individual AI are deferred references. Their documents do not add current build, API, deployment, or acceptance prerequisites. The April 2026 files in `system-design/` are superseded historical material; use the current architecture and source audit for implementation decisions.

## Authority map

1. `01_engineering_decisions.md` owns major architecture choices, reasons, constraints, and review conditions.
2. `02_delivery_and_release.md` maps product priorities to implementation capabilities and release gates.
3. [Application source status](03_implementation_status.md) owns the dated source inventory and release-isolation handoff.
4. `../01_Domain_Model/` owns target domain, persistence, event, and migration structures.
5. `../02_System_Architecture/` owns application, process, frontend, module, and integration boundaries.
6. `../03_AI_Systems/` owns model access, tools, agents, evaluation, cost, memory, and AI governance.

Financial, integrity, consent, surface-contract, and internal-operations boundaries are currently described in the existing domain, architecture, governance, and delivery records. Dedicated folders for those topics have not been established in this repository; planned folder names are not available implementation references.

A scoped file may expand its owner. It may not create a second global authority.

## Technical map

- `00_Foundation/`: engineering decisions, delivery model, and pinned implementation status
- `01_Domain_Model/`: domain entities, persistence, events, migrations, and consistency rules
- `02_System_Architecture/`: application boundaries, processes, shared services, frontends, and module interaction
- `03_AI_Systems/`: model gateway, tools, agents, evaluation, memory, and derived intelligence

Technical numbering restarts independently from product numbering.

## Claim ownership

Every important technical claim has one owner. Other documents reference the owner rather than restating a competing version.

Product meaning remains in product knowledge. Technical knowledge owns only the implementation needed to preserve it.

## Change protocol

A major technical change records the affected product truth, decision state, implementation status, problem, selected approach, operating constraints, migration effects, observability, rollback, ownership, and review condition.

Git and pull-request history preserve discarded approaches. Obsolete architecture debates do not remain in active technical knowledge.
