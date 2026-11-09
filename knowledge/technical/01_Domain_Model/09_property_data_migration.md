# Property Data Migration

> **Product authority:**
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
>
> This record defines migration into the target Property domain. It is not a migration execution report; the [source audit](../00_Foundation/03_implementation_status.md) records the actual schema inspected.

## Migration rules

When existing records use a flatter or interface-shaped model:

- create or identify the root Property PIN;
- create at least one whole-property or child Unit PIN for operational inventory;
- move occupancy into Unit-scoped Occupancy, Agreement, or Booking records;
- move commercial terms into Offer;
- move publication copy and channel state into Listing;
- convert current-agent fields into scoped Representation Mandates and dated attribution;
- represent independently bookable hotel rooms as Units;
- preserve source timestamps, actors, evidence, and record provenance;
- create linked corrections or migration records instead of silently overwriting source meaning;
- verify that sibling Units remain independent after migration.

## Completion evidence

A migration is complete only when the new records pass domain invariants, current authority can be derived, old shortcuts are no longer used by application commands, and rollback or repair evidence is retained.

## Identity continuity and application retirement

Retiring Resident as a product does not authorise deleting identities, existing activation history, lawful records or correction history. Keep stable RINs and source references; do not rename `ResidentIdentity` as an incidental documentation cleanup. Any intentional schema change needs its own mapping, compatibility period, verification and rollback plan. Preserving these records supports current participation and rights, with no assumed consumer relaunch.

Before changing activation or deployment, inventory existing accounts and consumers, identify affected routes and contracts, preserve required support and data-right access, test direct server-side policy enforcement, and reconcile before/after identifiers and access grants. Treat unverified external contacts separately from claimed identities.

Current views and any new identity association must apply purpose, relationship and consent rules. Shared identity does not transfer a professional's firm permissions, confidential records or memory to a client or personal context. External clients and providers remain source-aware contacts until a reviewed identity association is justified; migration must not manufacture verification or consent. Identity linking preserves provenance and supports audited correction and duplicate resolution.

Reconcile active work, outstanding decisions, person/firm attribution and required support paths when an account, assignment or invitation changes. Previously accepted terms remain attributable to their version; a new job or changed scope cannot inherit old approval or access by migration. Application retirement and compatibility checks are recorded in the [source audit](../00_Foundation/03_implementation_status.md); this document does not assert that those changes have run.
