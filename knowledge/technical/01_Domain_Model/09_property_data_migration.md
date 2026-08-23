# Property Data Migration

> **Product authority:**
> - `.knowledge/product/00_Foundation/06_property_domain_constitution.md`
>
> This record defines migration into the current Property domain.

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
