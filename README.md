# Warehouse-as-Code (Overview)

This repo is a **map, not a model**: it gives an overview of the whole
"declarative WMS-as-concept" domain and says which sibling repo (if
any) currently owns which part of it, so that someone new to this
project family doesn't have to open every sibling repo's README to
understand the overall shape. It defines no domain schemas of its own
and duplicates no sibling repo's content - the one exception is the
**site manifest** (see "Sites (Composition)" below), a thin composition
layer that binds the siblings together per facility and is checked in
CI; everything else here is prose.

None of the sibling repos implement a real WMS. Each describes, as
version-controlled YAML validated by JSON Schema, the **desired
structure/rules** of one concern - analogous to Terraform: the code
describes a design, not a running system, and none of it is meant to
become production software.

For a visual, one-page introduction see the **overview page**:
https://rhinos07.github.io/Warehouse-as-Code/ (source in [`site/`](site/)).

## Why a separate repo for this

Each sibling repo already documents itself well, but nothing documents
the *landscape* - which WMS capability areas exist at all, which of
them are modeled somewhere, and which are deliberately still blank.
That question doesn't belong to any single sibling repo, so it gets its
own home here.

## Domain Map

| Domain | Status | Owner |
|---|---|---|
| Physical warehouse structure (storage points, lanes, WCS, movement/replenishment rules) | Modeled | [`Topology-as-Code`](https://github.com/rhinos07/Topology-as-Code) |
| Order splitting & fulfillment orchestration (order/sub-order lineage, split/completion rules, order-target vs. movement-target) | Modeled | [`OrderOrchestration-as-Code`](https://github.com/rhinos07/OrderOrchestration-as-Code) |
| Item structure (item schema, packaging/UOM hierarchy, tracking, sourcing & lifecycle rules; with example items) | Modeled | [`MasterData-as-Code`](https://github.com/rhinos07/MasterData-as-Code) |
| Stock search / allocation strategy (search-zone sequence, selection strategy e.g. FIFO/FEFO/LIFO, constraints) | Modeled | [`Allocation-as-Code`](https://github.com/rhinos07/Allocation-as-Code) |
| Putaway destination determination (putaway rule, placement strategy, owner zones, shape of fixed-bin assignments) | Modeled | [`Allocation-as-Code`](https://github.com/rhinos07/Allocation-as-Code) |
| Item master (the real articles, and what is keyed by them: fixed-bin and area assignments per item) | Deliberately out of scope everywhere ([ADR-0002](docs/adr/0002-item-master-belongs-to-the-runtime-system.md)) | Runtime WMS/ERP system |
| Inventory / stock state (on-hand, reservations, which storage_point/batch a search actually resolved to) | Not modeled | - |
| Wave / batch planning | Not modeled | - |
| Task execution (`ExecutionTask`/`FulfillmentResult` - the runtime instantiation of a `process_type`/`movement_rule.trigger`) | Deliberately out of scope everywhere | Runtime WMS/WES system, not a "-as-Code" repo |
| Slotting optimization | Deliberately excluded (analytics/runtime territory) | - |
| Labor management | Deliberately excluded | - |
| Yard management | Deliberately excluded | - |

"Not modeled" = nobody has started; "deliberately excluded" = a
sibling repo's own README explicitly rules it out as runtime state,
not structure. `Allocation-as-Code` only models the *strategies* - where to
look for stock and in what order, and where arriving stock should go; the
actual inventory/reservation state they operate on is still "Not modeled"
everywhere, by design.

## Executable Validation (Not a Domain)

[`WMS-POC`](https://github.com/rhinos07/WMS-POC) (private) is not a
"-as-Code" spec repo and owns no domain above - it's a small, deliberately
minimal proof of concept that actually **executes** the declarative config
from `Topology-as-Code`, `OrderOrchestration-as-Code`, `MasterData-as-Code`
and `Allocation-as-Code` (compiles real topology, runs the order-splitting/
workflow-trigger/completion-rule lifecycle, checks item ids against real
master data, and resolves stock-search/putaway decisions) against an
in-memory toy inventory ledger. It exists to surface gaps that reading the
YAML alone doesn't - see its own README "Findings" for what running the
config actually turned up.

## Out-of-Scope Domains

Some domains are deliberately never modeled as declarative YAML in any
sibling repo, because they are inherently runtime state, not desired
structure/rules. They're listed here so it's clear the gap is a design
decision, not an oversight.

### Task execution

The actual instantiation and execution of a warehouse task or
fulfillment step - e.g. an `ExecutionTask` (a concrete pick, putaway, or
move job dispatched to a worker/vehicle/controller) and its
`FulfillmentResult` (what actually happened: quantity confirmed, time
taken, success/failure). This is the runtime counterpart to two things
that *are* modeled declaratively:

- `Topology-as-Code`'s `movement_rule.trigger` / `elements/process_types.yaml`
  (what kinds of movement are allowed/possible, and under what named
  category),
- `OrderOrchestration-as-Code`'s `workflow_trigger` (which named workflow
  a split order piece hands off to).

Both repos define *which* named process/workflow should happen and
*when* it's triggered - never the live task queue, its assignment to a
resource, its progress, or its outcome. That state lives entirely in
the runtime WMS/WES system, changes continuously, and has
no meaningful "desired state" to diff against - so it stays out of
scope in every sibling repo, not just unmodeled by omission.

## Shared Principles Across Sibling Repos

Every sibling repo follows the same pattern, established first in
`Topology-as-Code`:

- **Structure vs. strategies vs. runtime**: physical/structural shape
  changes rarely and gets strict review; process rules/strategies
  change frequently and get lenient review; live/runtime state (actual
  inventory, live orders, warehouse tasks) is deliberately **not**
  modeled here at all - it lives in the real WMS/OMS runtime database.
- **`elements/`**: small reusable catalogs (rack templates, split
  reasons, process types, ...) referenced by ID from the structure/
  strategy files, not duplicated inline.
- **JSON Schema validation** of every YAML file, plus a `tools/validate.py`
  that also checks cross-file references within the repo.
- **`docs/entity-glossary.md`** per repo as the canonical definition of
  that repo's vocabulary.

## Shared Vocabulary Across Repos

A few IDs mean the same thing across repos. **Decided** (`docs/backlog.md`
D1): no shared-catalog repo - each catalog has exactly one owner, and
consumers either reference the owner's ids or, where they need the data
itself, keep a **pinned, byte-identical copy** checked against the source
commit (`docs/backlog.md` C1b). These references are checked per site by
`tools/check_sites.py` (see "Sites" below).

- `process_types`, `storage_technologies` (owned by `Topology-as-Code`) -
  referenced by `movement_rule.trigger` there, and by
  `workflow_trigger.trigger` / `split_rule.when.dimension_value` in
  `OrderOrchestration-as-Code`.
- `load_unit_types`, `storage_conditions`, `uom_types` (owned by
  `MasterData-as-Code`) - `Topology-as-Code` keeps pinned copies;
  `load_unit_types` is also referenced by `OrderOrchestration-as-Code`'s
  `load_unit_request.load_unit_type`.
- `item_id`, category, owner (owned by `MasterData-as-Code`) - referenced
  by `OrderOrchestration-as-Code`'s `material_request.item_id` and
  `Allocation-as-Code`'s `applies_to`. The item ids in the repos are
  example items; the real item master belongs to the runtime system
  (ADR-0002).

## Architecture Decisions

Decisions that cut across several sibling repos live in
[`docs/adr/`](docs/adr/) - they belong to no single repo, which is the
same reason the Domain Map above lives here.

- [ADR-0001: Layered specification model](docs/adr/0001-layered-specification-model.md) -
  separates human-authored intent, the compiled machine contract, and
  vendor extensions into distinct layers, so strictness at the WMS
  boundary and openness at the authoring surface stop competing.
- [ADR-0002: The item master belongs to the runtime system](docs/adr/0002-item-master-belongs-to-the-runtime-system.md) -
  the specification owns the item structure and example items; real
  items, and the assignments keyed by them, live in the WMS/ERP.

## Coverage Matrix

[`docs/coverage-matrix.md`](docs/coverage-matrix.md) lists every entity of
the four repos with its contract source and data-flow direction. It is
the specification side of a coverage matrix: an adapter team fills in
the columns for one target WMS.

## Standards Crosswalk

[`docs/standards-crosswalk.md`](docs/standards-crosswalk.md) (draft) maps
the repos' terms to ISA-95, SAP EWM and AutomationML for integrators who
know one of those - a mapping only; no repo adopts their names.

## Sites (Composition)

Each repo models one domain with its own hierarchy (Topology and
Allocation: company → facility → building; MasterData: company →
category; OrderOrchestration: company → channel → order type). The
hierarchies differ on purpose - an item is company-wide, not per hall.
What ties them together is a **site manifest** per facility in
[`sites/<customer>/<facility>.yaml`](sites/), like a Terraform root
module: which Topology and Allocation facility, which MasterData company
and which order types belong to the site, and which buildings each order
type serves. Schema: [`schemas/site-manifest.schema.json`](schemas/site-manifest.schema.json).

`tools/check_sites.py` checks the composition against the sibling repos
(files exist, Topology and Allocation agree on the facility id and the buildings, every order
type is reachable from its company and names only existing buildings),
then the cross-repo ids through the manifest (`tools/cross_refs.py`):
order-type targets and workflow triggers against Topology, `split_rule.when.dimension_value` (for `split_by: storage_technology`) against Topology's
`storage_technologies`, the targets, items and load unit types of the order types' example orders (`examples`), Allocation
zones and storage points against Topology, Allocation items, categories
and owners against MasterData, and the load unit types of Topology's
storage points and movement rules against MasterData's global catalog
plus the company's own `load_unit_types.yaml` (Topology itself sees only
the global catalog and warns for other ids). Topology buildings are compiled with
Topology's own `compile.py`. On top, it runs cross-repo consistency rules
(`tools/consistency_rules.py`, backlog C1a): errors for configuration the
runtime can never satisfy, warnings for settings it always overrides.
CI runs it on every change and daily
against the siblings' current `main`.

```bash
pip install -r requirements.txt
python tools/check_sites.py --repos-dir ..   # the five repos side by side
```

## Open Work

[`docs/backlog.md`](docs/backlog.md) maps what is still open across all
five repos and in what order it makes sense to do it - sequencing and
cross-repo dependencies belong to no single repo either. Each repo's own
"Next Steps" stays authoritative for the detail of its items.

## Open Questions

- The open decisions in [`docs/backlog.md`](docs/backlog.md) section D
  (e.g. trading-partner master data, inventory procedure, ABC
  classification). The shared-vocabulary question is settled - see above.
- Everything under "Not modeled" above.

## Non-Goals

This repo will not gain a sibling repo's own domain schemas, `elements/`,
or `customers/` structure - the `schemas/site-manifest.schema.json` and
`sites/` above are the one deliberate exception, a thin composition
layer binding siblings together, not a new domain. If a new domain gets
modeled, it gets its own sibling repo (or an existing one is extended)
and this file's Domain Map table is updated to link to it - the map
stays a map.
