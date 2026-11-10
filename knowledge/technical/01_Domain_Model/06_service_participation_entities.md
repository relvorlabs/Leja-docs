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

Target domain model for professional service delivery through Workspace and approved visibility through Presence. The service capability owns requests, quotes, jobs and lifecycle invariants within the candidate `operations` module described by [Workspace Architecture](../02_System_Architecture/02_workspace_application.md). Neither the Workspace UI nor a Presence publication owns duplicate source truth.

The canonical application schema is `packages/shared-types/prisma/schema.prisma`; service-domain persistence is absent from the [audited snapshot](../00_Foundation/03_implementation_status.md). These definitions do not imply a live marketplace or matching API. No request, job, or publication may require Resident activation or a Resident session.

The same contract supports a provider managing an existing external client's work and a coordinator engaging an existing external provider. Neither route requires a second subscription, matching, AI, publication or witnessed history. A private client output, next action or handover can be the useful result. Existing channels remain usable with their actual source and delivery limits.

## Service provider

A provider who adopts Workspace uses the shared Personal RIN and one active professional context, with organisation attribution and authority where applicable. A firm or owner may instead coordinate an existing external provider through a scoped contact/participation reference. That reference preserves source and assurance without manufacturing a verified RIN, account, subscription or consent. Any subsequent verified identity association follows [Identity Entities](02_identity_entities.md#external-participant-references).

A professional provider profile records service categories, operating areas, availability and qualified assurance claims. Optional derived evidence retains its subject, purpose, source and period. Presence projects approved capability descriptions and eligible work; it does not create another provider identity. A new provider can describe a capability without an established history, while certification or past-outcome claims need the evidence they claim to represent.

## Certification

A certification record stores the provider's claim, issuing body, document reference, integrity digest, expiry where applicable, confirmation source, status, and correction history.

## Service request

A request records the requester, service category, description, urgency, budget context, approximate location, optional Property PIN and Unit PIN context, schedule, visibility, and lifecycle state.

The requester and provider may each be authorised Workspace participants or external contacts. External contact and response evidence do not automatically create an authenticated identity or Resident profile. The request retains intake channel, asserted source, responsible professional, contact scope, permissions, and provenance. A professional-entered account, imported message and direct response remain distinguishable under [Communications](../../product/08_Communication/01_communication_and_reviews.md).

Record which participant may decide scope, spending, access, inspection or acceptance; these may be different people. Current mandate/assignment limits and effective periods govern the relevant action. A provider's engagement does not grant management authority. If physical identity is unresolved, retain an attributed location description rather than inventing a confirmed Property PIN or Unit PIN.

Exact address is revealed only when the accepted service relationship requires it.

## Quote

A provider's quote records the proposed scope, exclusions, price/currency, materials and other costs, duration, schedule, dependencies and payment terms. Retain versions, proposed/accepted/declined/withdrawn/superseded terms, who may approve, their authority, and actual approval or signature evidence. A change to price, scope, access or timing preserves the earlier terms and requires the decision applicable to the new version.

Sending a quote or opening it does not establish agreement. Preparation and follow-up may continue while approval is pending, but the workflow cannot authorise work or spending without the required approval. Work that already occurred without approval is recorded as an exception, not retrospectively approved by the software.

## Service job

A job records agreed scope and version, requester, provider, principal/approver where applicable, relevant physical scope, schedule, access arrangements, checkpoints, completion evidence, Charge and Payment context, reviews, disputes, corrections, responsible next actions and lifecycle state. An assignment invitation is separate from the provider accepting the work; quote agreement does not grant unrestricted site access. Staff or provider changes preserve who acted, the firm context at the time and an authorised handover.

A provider's completion report remains attributed provider evidence. A coordinator recording a report received from an external provider preserves that intermediary and source; it is not a direct provider submission or an inspection. Partial work retains unfinished scope and a responsible next action. A fixture repair cannot prove the whole Unit's condition, and service completion does not itself change Unit availability, Occupancy or Booking state.

Scope/authority, operational progress, evidence, required acceptance, money, challenge/correction and publication remain distinct dimensions as defined by [Service Delivery](../../product/03_Workspace/07_service_delivery.md#4-record-completion-and-its-evidence). These are product meanings, not a required single enum or a mandated table layout. A report can be complete while acceptance, payment or part of the work remains unresolved. Inspection, acceptance, payment and witnessing each establish only their supported scope.

An authorised source transition commits its required audit and outbox effects. It may add a qualified witnessed event only when the precise claim's evidence and confirmation requirements are met. Operational usefulness does not depend on that qualification; neither customer silence nor publication upgrades a report into acceptance or witnessed truth.

## External decisions, confirmation and recovery

Separate a required decision from an optional invitation to corroborate a claim. Required cost approval, signature, access permission, inspection or contractual acceptance remains required regardless of channel. Optional corroboration can strengthen an attributed record and cannot replace a missing decision.

A supported external request identifies the responsible professional, provider, job, exact version of the terms or claim, requested action and purpose. It discloses only the relevant scope. Retain responder, proportionate identity and authority assurance, decision, covered scope, time and source, including any manual intermediary. Opening or possessing a link is not authority. Approval, acceptance, factual confirmation, feedback and permission to publish are separate actions.

The [product response and recovery contract](../../product/03_Workspace/07_service_delivery.md#5-obtain-required-decisions-and-offer-scoped-confirmation-or-challenge) requires:

- explicit failed delivery, with pending decision and supported retry, alternative or support;
- limited validity and withdrawal of future access, with a replacement using current claim and authority;
- restricted disclosure and resolution when a request is forwarded or the wrong person responds;
- idempotent responses or linked revisions, never multiple witnesses from repeated submission;
- historical attribution of superseded-version responses and a new required decision for changed terms;
- scope-limited partial responses, disputes and linked corrections, keeping unresolved parts visible;
- practical support or an alternative for people unable or unwilling to use the route, without false confirmation or adverse inference.

No client, provider or other affected participant needs Resident enrollment or a paid plan to use the offered response, correction or challenge path. These are target acceptance requirements, not a claim of a live endpoint or a prescribed token mechanism.

## Financial evidence, correction and continuity

The [finance owner](04_financial_entities.md) connects quotes, Charges, due amounts and sourced external payment evidence. A human acknowledgement is distinct from verified provider confirmation; a report or screenshot does not create custody, settlement or a marketplace success fee. A promised remedy or refund is distinct from its actual outcome.

Corrections and disputes append linked history and qualify affected Leja-controlled Presence claims and derived views. Publication keeps actual person/firm contribution, evidence, scope and permissions; a coordinator cannot claim to have performed the provider's work. A professional's publication approval does not supply another person's consent. A downloaded or independently published copy cannot be assumed recalled or updated.

Repeat engagement creates a new job with applicable approval, access and consent assessed again. Legitimate relationship continuity can inform that work without creating a cross-case requester, occupant or guest profile. Feedback remains linked to its author, job and participation; an opinion is not verified completion, payment, competence or a finding. Historical evidence follows lawful retention and correction duties.

## Invariants

- A Workspace provider's activity retains its Personal RIN and valid professional context; an external provider's activity retains its scoped participant reference and actual source.
- Both external-client and external-provider routes work without another subscription or Resident account/session.
- Operational service value and basic capability visibility do not require an established reputation history.
- Thin or missing history does not automatically exclude a provider.
- Publication never upgrades self-reported evidence into a witnessed outcome.
- Access to Property or Unit information remains limited to the service purpose.
- Payment, completion, review, and dispute state remain separate.
- Reviews retain their job and author context.
- Required approval and acceptance stay pending when missing; optional confirmation never supplies them.
- Derived service signals preserve subject, purpose and source coverage without consumer reputation or unrelated records.
- Matching, AI and publication are optional capabilities; none is a prerequisite for useful private work.
