---
title: "Service Entities"
sidebarTitle: "Service Entities"
---

# Service Participation Entities

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
> - [Workspace service delivery](../../product/03_Workspace/07_service_delivery.md)
>
> This technical record implements those product truths.

## Service provider, certification, service request, quote, and job

Target domain model for professional service delivery through Workspace and approved visibility through Presence. The service domain owns requests, quotes, jobs, and lifecycle invariants; neither the Workspace UI nor a Presence publication owns duplicate source truth.

The canonical application schema is `packages/shared-types/prisma/schema.prisma`; service-domain persistence is absent from the [audited snapshot](../00_Foundation/03_implementation_status.md). These definitions do not imply a live marketplace or matching API. No request, job, or publication may require Resident activation or a Resident session.

## Service provider

A person's service-provider profile is keyed to one Personal RIN, with organisation attribution and authority where appropriate. It records service categories, operating areas, availability, assurance claims, and derived signals with source and period. Presence projects approved capability claims from these records; it does not create another provider identity.

## Certification

A certification record stores the provider's claim, issuing body, document reference, integrity digest, expiry where applicable, confirmation source, status, and correction history.

## Service request

A request records the requester, service category, description, urgency, budget context, approximate location, optional Property PIN and Unit PIN context, schedule, visibility, and lifecycle state.

The requester may be an authorised Workspace participant or an external contact. External contact and response evidence do not automatically create an authenticated identity or Resident profile. The request retains intake channel, asserted source, responsible professional, contact scope, permissions, and provenance.

Exact address is revealed only when the accepted service relationship requires it.

## Quote

A provider's quote records proposed scope, amount, duration, assumptions, changes, acceptance, decline, or withdrawal.

## Service job

A job records the accepted scope, requester, provider, relevant physical scope, schedule, checkpoints, completion evidence, Charge and Payment context, reviews, disputes, corrections, and lifecycle state.

In the target design, an authorised completion transition may emit a qualified witnessed event through the transactional outbox when its required evidence and confirmation exist. A provider's completion report remains attributed provider evidence until qualified; customer silence or declining confirmation does not become acceptance. Completion, inspection, acceptance, payment, and dispute are separate states.

A scoped external confirmation or challenge records the responder, verification method, exact job/version, decision, time, authority, and evidence. Access is purpose-limited and may expire or be revoked. Correction or dispute appends linked state and updates eligible Presence projections. No requester needs to enrol in Resident to receive the approved update or pursue a challenge.

## Invariants

- Provider activity remains connected to one Personal RIN and valid firm/assignment context where applicable.
- Requesters may remain external; no Resident account or session is a domain prerequisite.
- Operational service value and basic capability visibility do not require an established reputation history.
- Thin or missing history does not automatically exclude a provider.
- Publication never upgrades self-reported evidence into a witnessed outcome.
- Access to Property or Unit information remains limited to the service purpose.
- Payment, completion, review, and dispute state remain separate.
- Reviews retain their job and author context.
- Derived service signals preserve source coverage and do not expose unrelated records.
