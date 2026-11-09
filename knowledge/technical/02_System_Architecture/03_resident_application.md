---
title: "Resident Retirement and Compatibility"
sidebarTitle: "Resident Retirement"
---

# Resident retirement and compatibility

## Status: RETIRED product; application retirement requires separate implementation

Resident is retired as a separate product and acquisition market, with no assumed relaunch. This path records the technical boundary so earlier links cannot be mistaken for a consumer feature backlog. Previous discovery, individual housing-history, booking, household-service, consumer AI and Trust Fingerprint designs remain in Git history.

The [professional scope decision](../../product/00_Foundation/05_product_decision_register.md#workspace-first-scope), [surface model](../../product/00_Foundation/02_surface_model.md) and [Resident retirement record](../../product/04_Resident/01_resident_overview.md) own the product decision. The [pinned source audit](../00_Foundation/03_implementation_status.md) owns observations about existing application code and unfinished retirement work. This documentation does not disable routes, change a database or prove a deployed service has been retired.

## Shared identity and records continue

Professional work, private handovers and affected participants' rights still need legitimate person, property, authority, agreement, booking, occupancy, service, money, communication and evidence records. Their domain owners remain authoritative. Retiring a presentation or activation path does not transfer that ownership to Workspace, Presence or a universal activity log.

The audited application uses the source name `ResidentIdentity` for shared RIN and professional activation data, and a separate `Resident` activation record. A product label does not authorise deleting, duplicating or silently renaming those identities. Account access, person identity, professional activation and case participation are different facts. Any necessary migration, association or deprecation must preserve provenance, reconcile legitimate records and have a tested compatibility and rollback plan under [Identity Entities](../01_Domain_Model/02_identity_entities.md).

An external contact is not automatically a verified identity, activated account, mandate or consent. Similar names or phone numbers do not justify identity merges. Historical attribution remains valid within the appropriate retention and permission rules even when current professional access or an invitation ends.

## Current external participation

A client, applicant, occupant, guest, principal, payer or provider can take part in a professional relationship without a Resident product. [Workspace Architecture](02_workspace_application.md#professional-workflows-with-external-participants) defines supported, purpose-limited interactions with those people. A provider with an existing client and a coordinator with an existing provider must both obtain useful professional value without recruiting another market or requiring a second subscription.

Required authority, cost and scope approval, signature, access permission and contractual acceptance remain real. A missing response stays pending. The responsible professional may still organise and follow up attributed work; optional corroboration cannot manufacture the missing decision or a witnessed outcome. Exact terms, claim version, responder assurance, source, time, covered scope and recovery remain explicit.

Retirement does not remove practical access to relevant information, correction, challenge, privacy or human support. Those rights do not depend on consumer signup, an AI feature or a paid plan. [Admin](04_admin_application.md) supports proportionate relationship and identity checks without inventing authority or exposing unrelated records.

## Application retirement acceptance

The source audit identifies the actual callers, schema, frontend and build consumers that need a separate implementation change. That work must demonstrate:

- acquisition and onboarding no longer offer or silently activate Resident, and server-side activation policy enforces the decision;
- existing sessions, profile fields, clients, callbacks and deep links have a deliberate compatibility or deprecation path rather than a hidden frontend-only restriction;
- professional identity, valid history and attribution survive with reconciled data and access, while obsolete consumer tasks and scoring do not remain active under new labels;
- build, CI, deployment and operational configuration no longer make retired consumer delivery a dependency of the professional release;
- offered external responses and participant-rights routes work with proportionate assurance, honest pending/failure states and practical recovery;
- observability, support ownership, rollout and rollback protect legitimate records and rights without silently restoring consumer acquisition.

These are acceptance requirements, not completed migration or runtime results. Retained code, filenames and history do not schedule a Resident return. New professional assistance belongs to [Workspace Intelligence](../03_AI_Systems/05_dimension_d_workspace_agent.md); the [retired Advocate boundary](../03_AI_Systems/04_dimension_c_resident_advocate.md) does not authorise replacement consumer profiling.
