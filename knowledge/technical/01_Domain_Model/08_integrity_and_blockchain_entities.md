---
title: "Integrity and Blockchain Entities"
sidebarTitle: "Integrity Entities"
---

# Integrity and Blockchain Entities

> **Product authority:**
> - [03 witnessing model](../../product/00_Foundation/03_witnessing_model.md)
> - [03 data control and consent](../../product/02_Trust_and_Safety/03_data_control_and_consent.md)
>
> This record implements independently checkable integrity without redefining witnessed truth or user rights.

## Decision state

The durable-intent and reconciliation boundary is approved as a target design. The [audited application](../00_Foundation/03_implementation_status.md) contains a no-op witness helper and no corresponding business/evidence tables. No persistence, signing, anchoring, or independent verification is established by those call sites. Specific implementations require their own evidence and release gate. Resident is retired; preserving identity and lawful evidence creates no consumer relaunch requirement.

## Outbox event

An Outbox Event is committed in the same database transaction as the authoritative domain change. It carries the source reference, event type, versioned payload or digest, idempotency key, delivery status, attempts, and errors.

An outbox record describes the source event it actually carries. It is not automatically a witnessed assertion. Ordinary reported activity and authorised source transitions remain distinct from separately qualified witness confirmation; integrity treatment cannot upgrade either evidence class.

Workers deliver outbox events to authorised consumers such as notifications, partner webhooks, usage accounting, or integrity publication. Consumer failure does not roll back the committed domain truth and remains visible for retry or operator resolution.

## Integrity intent

An Integrity Intent represents a requested publication or verification action. It records the source record, digest, target rail, signing authority, state, attempts, external reference, verification result, and reconciliation result.

Submission success is not finality. The worker verifies the expected network, program or service, signer, payload reference, confirmation, and non-duplication before marking the intent reconciled.

## Integrity proof

An Integrity Proof connects a versioned source digest to independently checkable publication evidence. It may include an external transaction or transparency reference, publication time, verification method, and inclusion proof.

Only opaque digests and non-sensitive references may be published publicly. Personal information, exact addresses, private evidence, and business records remain off-chain and outside public transparency systems.

An integrity proof establishes a record's integrity under the stated verification method, not the truth of the underlying claim, title, competence, acceptance of work or recognition by an institution. Any claim of retrieval or verification outside Leja requires an actual supported mechanism and release evidence.

## Consent grant

A Consent Grant records subject, recipient, purpose, permitted projection, effective period, assurance, revocation, and audit context. Public integrity evidence may prove that a particular consent artefact existed without exposing its private content.

Revocation stops future access according to the product and legal basis. Public evidence does not override correction, privacy, retention, or restriction duties.

Corrections qualify affected Leja-controlled views while preserving the provenance needed to explain what changed. Revocation or correction cannot promise recall or automatic updating of copies already downloaded or independently published elsewhere.
