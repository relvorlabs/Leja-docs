---
title: "Service Entities"
sidebarTitle: "Service Entities"
---

# Service Participation Entities

> **Product authority:**
> - `.knowledge/product/00_Foundation/01_product_constitution.md`
> - `.knowledge/product/00_Foundation/06_property_domain_constitution.md`
> - `.knowledge/product/04_Resident/03_track2_service_provider.md`
>
> This technical record implements those product truths.

## Service provider, certification, service request, quote, and job

Conceptual domain model for property-service participation inside Resident and Workspace. Persistence lives in `backend/prisma`.

## Service provider

A person's service-provider profile is keyed to one Personal RIN. It records service categories, operating areas, availability, assurance claims, and derived signals with source and period.

## Certification

A certification record stores the provider's claim, issuing body, document reference, integrity digest, expiry where applicable, confirmation source, status, and correction history.

## Service request

A request records the requester, service category, description, urgency, budget context, approximate location, optional Property PIN and Unit PIN context, schedule, visibility, and lifecycle state.

Exact address is revealed only when the accepted service relationship requires it.

## Quote

A provider's quote records proposed scope, amount, duration, assumptions, changes, acceptance, decline, or withdrawal.

## Service job

A job records the accepted scope, requester, provider, relevant physical scope, schedule, checkpoints, completion evidence, Charge and Payment context, reviews, disputes, corrections, and lifecycle state.

Completion may create qualified witnessed events for both participants and the relevant Property or Unit through the transactional outbox.

## Invariants

- Provider activity remains connected to one Personal RIN.
- Access to Property or Unit information remains limited to the service purpose.
- Payment, completion, review, and dispute state remain separate.
- Reviews retain their job and author context.
- Derived service signals preserve source coverage and do not expose unrelated records.
