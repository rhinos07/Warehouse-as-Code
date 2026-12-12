# ADR-0002: The item master belongs to the runtime system

- **Status:** Accepted
- **Date:** 2026-12-12
- **Scope:** `MasterData-as-Code`, `Allocation-as-Code`, `Warehouse-as-Code`
- **Supersedes:** nothing

## Context

The repo family is a vendor-neutral *specification*: it states the desired
structure and rules of a warehouse, and leaves runtime state to the
running WMS. Every repo draws that line for stock, live orders and tasks.
For items it was drawn in the wrong place.

**What the texts say.** `MasterData-as-Code`'s README calls its
`structure/` layer the "item master", maintained by Merchandising "per new
item". The Domain Map in this repo listed "Item/article master data" as
*Modeled*, and the business overview said the repo answers "what do we
actually stock?". Read literally, Git is the system of record for items.

**What the data shows.** The four `items.yaml` files hold nine items in
total (`ITEM_001`, `ALPHA_001`, ...). They were always meant as examples
that make the item structure concrete - never as a real assortment.

**Why the literal reading is wrong.** A real item master has tens of
thousands of entries, changes daily, and is maintained in the WMS or in
the ERP behind it. A copy in Git is a second source of truth that is out
of date as soon as it is written. It is the same reasoning that keeps
stock and live orders out of the family: there is no "desired state" of
an assortment for a reviewer to approve.

**The same error reaches into `Allocation-as-Code`.** Everything keyed by
a real item id is item master data too:

- `strategies/fixed_bin_assignments.yaml` - a fixed place per `item_id`;
- `strategies/area_assignments.yaml` - target quantities per `item_id`
  and area (already described as "loaded by a script");
- `applies_to.item_id` on search and putaway rules - a rule for one item.

**And into the site check.** Nine of the twelve consistency rules in
`tools/consistency_rules.py` need item data (all except R4, R5 and R7).
Run against the example items, they prove that the rule logic works and
that the examples are consistent. They say nothing about a real site.

## Decision

1. **The runtime system is the system of record for items.** "Runtime
   system" means the WMS, or the ERP that feeds it. The specification
   never holds a real item master.
2. **The specification owns the item structure.** That is: the schemas
   (`item`, `packaging`, `tracking`, `sourcing`, `lifecycle`), the
   catalogs (`uom_types`, `load_unit_types`, `storage_conditions`,
   `hazmat_classes`, `packaging_materials`), and the category level with
   its `default_attributes`. `item.schema.json` and the output shape of
   `MasterData-as-Code/tools/compile.py` are the **interface contract**
   an item must satisfy, wherever it is stored.
3. **Items in the repos are examples.** They exist so that the structure
   can be built, validated and executed (`WMS-POC`, the order
   walkthroughs, the site check). They are fixtures, not data to
   maintain per product.
4. **Item-keyed assignments follow the item.** The schemas of
   `fixed_bin_assignment` and `area_assignment` are specification; their
   entries in the repos are examples. Real assignments are maintained in
   the runtime system.
5. **Rules scope by vocabulary, not by item.** Search and putaway rules
   in a specification use `category`, `owner` or no scope.
   `applies_to.item_id` stays valid in the schema, because a runtime can
   support it, and stays first in the precedence order. In the repos it
   appears only as an example of that precedence.
6. **Per-item consistency rules need real items to mean anything for a
   site.** The intended path is an export of the runtime item master in
   the contract shape of point 2; the existing rules then run unchanged
   against it. This export is adapter work and is not part of the
   specification repos.

## Consequences

**Positive**

- The line between specification and runtime is the same for items as
  for stock, orders and tasks. The Terraform analogy holds again: the
  code states structure and rules, not the contents.
- `item.schema.json` gets a clear job as an interface contract. An
  adapter for a real WMS has a defined target shape for an item export.
- No second source of truth for items, fixed bins or target quantities.
- The specification stays small enough to review: a category and its
  rules, not an assortment.

**Negative / accepted costs**

- The site check can no longer be read as "this site is consistent". For
  item-level rules it shows "the rules are consistent with the example
  items" until a real export exists. The documents now say so.
- A rule for one real item cannot be expressed in the specification. It
  is runtime configuration and is outside version control and review.
  Accepted: if such rules become frequent, the missing piece is a
  vocabulary (for example an ABC class, backlog D8), not item ids in
  Git.
- `sourcing.yaml` and `lifecycle.yaml` hold per-item values (supplier,
  season window, `substitute_item_id`). Their *shape* is specification;
  their real values follow the item into the runtime system.

## Not decided here

- **Owners and categories.** They are few, change rarely, and rules
  scope on them, so they stay in the specification for now. Whether real
  stock owners of a logistics service provider are specification or
  runtime data is open (related: backlog D5, trading-partner master
  data).
- **Whether `applies_to.item_id` should be removed from the schema.**
  Point 5 keeps it. Removing it would be a breaking change and needs its
  own decision.

## Follow-up work

| Repo | Work |
|---|---|
| `MasterData-as-Code` | Reword README and docs from "item master" to "item structure and example items"; mark `items.yaml`, `packaging.yaml`, `sourcing.yaml`, `lifecycle.yaml` entries as examples. |
| `Allocation-as-Code` | Mark `fixed_bin_assignments.yaml`, `area_assignments.yaml` and rules scoped by `item_id` as examples; state that real assignments live in the runtime system. |
| `Warehouse-as-Code` | Done with this ADR: Domain Map, business overview (EN/DE), implementation guide, overview page. |
| Adapter (outside the family) | Export the runtime item master in the contract shape so the per-item consistency rules can run against real data. |

## Alternatives considered

- **Keep the item master in Git and sync it to the WMS.** Rejected: this
  makes Git the system of record for data that changes daily and is
  maintained by people who do not work in Git. Every sync conflict would
  need a rule for which side wins.
- **Remove items from the repos completely.** Rejected: without example
  items, the packaging hierarchy, the tracking rules and all per-item
  consistency rules cannot be validated or executed. `WMS-POC` and the
  order walkthroughs need them.
- **Move the example items into an `examples/` tree.** Not rejected, but
  not required by this decision. It would make the status visible in the
  path; it also changes paths that the site manifests and `compile.py`
  rely on. Left to `MasterData-as-Code`.
