# Coverage Matrix: Specification Side

Status: **draft**. This page lists every entity of the four "-as-Code"
repos. It is the left half of a coverage matrix. The right half (the
columns *Target object*, *R*, *W*, *Finding*) is empty: an adapter team
fills it in for one target WMS.

The page names no product. A filled copy that contains details of a
non-public API belongs in a private repo. The follow-up work from
section 7 is tracked in [`backlog.md`](backlog.md) (C5 to C9).

## Sources

Read on 2026-12-12 from `main` of each repo:

| Repo | Commit | Used |
|---|---|---|
| `Topology-as-Code` | `3c4e414` | schemas, glossary, compiled artifacts of the three example buildings |
| `MasterData-as-Code` | `ca38805` | schemas, glossary, compiled items of `beverages` |
| `OrderOrchestration-as-Code` | `c1bdb5d` | schemas, glossary, `b2c_standard` |
| `Allocation-as-Code` | `3161717` | schemas, glossary, both example buildings |
| `Warehouse-as-Code` | `0ed3227` | site manifest schema, ADR-0001, ADR-0002 |

The entity lists come from the schemas and from running each repo's
`tools/compile.py`. The glossaries stay the canonical definition of each
term.

## How to read the tables

**Contract source** is what an adapter reads.

- *compiled* = the entity type is in a compiled artifact. Read the
  artifact, not the authoring YAML.
- *authoring* = no compiled form exists. The adapter must read the YAML
  that people write.

**Class**

| Code | Meaning |
|---|---|
| ORG | Organisation level (tenant, site, building, channel) |
| CAT | Catalog: a shared vocabulary of ids in `elements/` |
| STR | Structure: changes rarely, strict review |
| RULE | Rule or strategy: changes often |
| ITEM | Keyed by an item. The entries in the repos are examples; the runtime system is the system of record (ADR-0002) |
| RT | Shape of runtime data. The spec defines the shape only; instances live in the runtime system |
| AUTH | Authoring aid. It is resolved by the compiler and is not part of the contract |

**Direction** is the intended data flow for an adapter.

| Code | Meaning |
|---|---|
| S→W | The specification is the source. The adapter creates and updates objects in the WMS, and detects drift |
| W→S | The WMS is the source. The adapter exports data in the contract shape so the checks can run on real data |
| MAP | No data moves. The adapter maps field names and values between two shapes |
| – | Nothing to transfer |

**Columns to fill in**

| Column | Values |
|---|---|
| Target object | Name of the object or endpoint in the target WMS |
| R | `yes` / `partial` / `no`: can the adapter read it? |
| W | `yes` / `partial` / `no`: can the adapter write it? |
| Finding | `G1` concept is missing in the target. `G2` the target has a concept the spec lacks. `G3` same concept, different meaning. `G4` different identity or key. Add one sentence. |

For each `G1` to `G4`, decide: is this a general WMS concept (then it is
a change to the core schemas) or a property of one product (then it
belongs in an L3 extension, see ADR-0001)?

## 1. Topology-as-Code

Contract: one compiled artifact per building
(`schemas/compiled-topology-artifact.schema.json`), with `content_hash`,
`import_policy` and a generic `tools/plan.py` diff. The column *Examples*
gives the number of instances in the three example buildings
(`example_customer` / `example_3pl` / `autostore_customer`).

### 1.1 Organisation and import control

| # | Entity | Contract source | References | Class | Direction | Examples | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|---|
| T01 | `company` | authoring (`company.yaml`); in the artifact as `target.tenant` | – | ORG | S→W | – | | | | |
| T02 | `facility` | authoring (`facility.yaml`); in the artifact as `target.facility` | company | ORG | S→W | – | | | | |
| T03 | `warehouse` (building) | compiled | facility | ORG | S→W | 1 / 1 / 1 | | | | |
| T04 | import manifest (`metadata.dataset_id`, `target`, `import_policy`) | compiled (artifact header) | – | ORG | S→W | – | | | | |
| T05 | `extension` sidecar (L3) | compiled (`extensions[]`) | any entity by `entity_type` + id | STR | S→W | 1 / 0 / 0 | | | | |

### 1.2 Storage structure

| # | Entity | Contract source | References | Class | Direction | Examples | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|---|
| T06 | `storage_type` | compiled | `automation_level`, `storage_technology`, `controller` | STR | S→W | 9 / 3 / 1 | | | | |
| T07 | `storage_point` | compiled | `storage_type`, `section`, `channel`, `bay`, `shelf`, `route_aisle`, `controller`, `load_unit_type`, `hazmat_class`, `storage_condition`, `blocking_reason` | STR | S→W | 1210 / 174 / 11 | | | | |
| T08 | `section` | compiled | `storage_type` | STR | S→W | 6 / 4 / 0 | | | | |
| T09 | `channel` | compiled | `storage_type`, storage points | STR | S→W | 72 / 0 / 0 | | | | |
| T10 | `bay` | compiled | `storage_type` | STR | S→W | 60 / 20 / 0 | | | | |
| T11 | `shelf` | compiled | `bay` | STR | S→W | 336 / 80 / 0 | | | | |
| T12 | `route_aisle` | compiled | `storage_type` | STR | S→W | 12 / 0 / 0 | | | | |
| T13 | `activity_area` | compiled | storage points, `storage_technology` (derived) | STR | S→W | 5 / 3 / 2 | | | | |
| T14 | `work_center` | compiled | workstation template | STR | S→W | 2 / 0 / 6 | | | | |
| T15 | `door` | compiled | `section` (staging) | STR | S→W | 3 / 2 / 0 | | | | |
| T16 | `scan_code` | compiled (field of `storage_point`) | `storage_point` | STR | S→W | – | | | | |

### 1.3 Material flow and control

| # | Entity | Contract source | References | Class | Direction | Examples | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|---|
| T17 | `lane` | compiled | lane template, connected areas | STR | S→W | 2 / 0 / 0 | | | | |
| T18 | `conveyor_segment` | compiled | reporting points | STR | S→W | 2 / 0 / 0 | | | | |
| T19 | `conveyor_main` | compiled | connected areas | STR | S→W | 1 / 0 / 0 | | | | |
| T20 | `can_edge` | compiled (derived from T17 to T19) | source lane or conveyor | STR | S→W | 28 / 0 / 28 | | | | |
| T21 | `controller` | compiled | – | STR | S→W | 2 / 0 / 1 | | | | |
| T22 | `reporting_point` | compiled | `controller` | STR | S→W | 3 / 0 / 4 | | | | |
| T23 | `equipment` | compiled | `equipment_type`, `controller`, served points | STR | S→W | 1 / 0 / 1 | | | | |
| T24 | `telegram_action` | compiled | reporting points | STR | S→W | 1 / 0 / 0 | | | | |

### 1.4 Rules

| # | Entity | Contract source | References | Class | Direction | Examples | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|---|
| T25 | `movement_rule` | compiled | from/to areas, `load_unit_type`, `process_type`, conveyor segment | RULE | S→W | 11 / 0 / 10 | | | | |
| T26 | `replenishment_strategy` | compiled | source and destination areas, `uom_type` | RULE | S→W | 3 / 0 / 0 | | | | |

### 1.5 Catalogs

No catalog is part of the compiled artifact. An adapter reads
`elements/*.yaml`.

| # | Entity | Contract source | Owner | Class | Direction | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|
| T27 | `automation_level` | authoring | Topology | CAT | S→W | | | | |
| T28 | `storage_technology` | authoring | Topology | CAT | S→W | | | | |
| T29 | `process_type` | authoring | Topology | CAT | S→W | | | | |
| T30 | `equipment_type` | authoring | Topology | CAT | S→W | | | | |
| T31 | `blocking_reason` | authoring | Topology | CAT | S→W | | | | |
| T32 | `hazmat_class` | authoring | Topology (MasterData has its own catalog of the same name) | CAT | S→W | | | | |
| T33 | `load_unit_type` | authoring | MasterData (pinned copy here) | CAT | see M06 | | | | |
| T34 | `storage_condition` | authoring | MasterData (pinned copy here) | CAT | see M07 | | | | |
| T35 | `uom_type` | authoring | MasterData (pinned copy here) | CAT | see M03 | | | | |

### 1.6 Authoring aids (not in the contract)

| # | Entity | Resolved into | Class |
|---|---|---|---|
| T36 | `storage_point_generator`, `layout_variants`, `exceptions` | `storage_point` | AUTH |
| T37 | `load_limits`, `routing` | `bay`, `shelf`, `route_aisle` | AUTH |
| T38 | storage, lane and workstation templates (`rack_templates.yaml`) | `storage_type`, `lane`, `work_center` | AUTH |

## 2. MasterData-as-Code

Contract: `tools/compile.py` writes a flat `items` list per category
(`artifact_api_version: masterdata-as-code/artifact-v1`). It resolves
`default_uom`, `tracking`, `owner` and `storage_condition` from the
category. It has no content hash and no plan step.

### 2.1 Organisation and catalogs

| # | Entity | Contract source | References | Class | Direction | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|
| M01 | `company` (with `owners`) | authoring | – | ORG | S→W (owners: open, see ADR-0002) | | | | |
| M02 | `category` (with `default_attributes`) | authoring | `uom_type`, `storage_condition`, owner | STR | S→W | | | | |
| M03 | `uom_type` | authoring | – | CAT | S→W | | | | |
| M04 | `packaging_material` | authoring | – | CAT | S→W | | | | |
| M05 | `hazmat_class` | authoring | – | CAT | S→W | | | | |
| M06 | `load_unit_type` (global and per customer) | authoring | – | CAT | S→W | | | | |
| M07 | `storage_condition` | authoring | – | CAT | S→W | | | | |

### 2.2 Item level

The entries in the repos are examples. The runtime system is the system
of record (ADR-0002). The contract is the shape.

| # | Entity | Contract source | References | Class | Direction | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|
| M08 | `item` | compiled (`items[]`) | `category`, owner, `hazmat_class`, `uom_type`, `storage_condition` | ITEM | W→S | | | | |
| M09 | `tracking` (lot, expiry, serial) | compiled (field of `item`) | – | ITEM | W→S | | | | |
| M10 | `packaging` (`uom_hierarchy`, barcodes) | authoring (`packaging.yaml`) | `item`, `uom_type`, `packaging_material`, `load_unit_type` | ITEM | W→S | | | | |
| M11 | `sourcing` rule | authoring (`sourcing.yaml`) | `item` | ITEM | W→S | | | | |
| M12 | `lifecycle` rule | authoring (`lifecycle.yaml`) | `item`, substitute `item` | ITEM | W→S | | | | |

## 3. OrderOrchestration-as-Code

Contract: none compiled. An adapter reads the authoring YAML of each
order type.

| # | Entity | Contract source | References | Class | Direction | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|
| O01 | `company` | authoring | – | ORG | S→W | | | | |
| O02 | `channel` | authoring | company | ORG | S→W | | | | |
| O03 | `order_type` | authoring | channel | ORG | S→W | | | | |
| O04 | `split_dimension` | authoring (`elements/`) | – | CAT | S→W | | | | |
| O05 | `split_reason` | authoring (`elements/`) | – | CAT | S→W | | | | |
| O06 | `fields` (allowed target types and position kinds) | authoring | – | STR | S→W | | | | |
| O07 | `status` (state machine) | authoring | – | STR | S→W | | | | |
| O08 | `split_rule` | authoring | `split_reason`, `split_dimension`, Topology `storage_technology`, Topology door / work_center / activity_area | RULE | S→W | | | | |
| O09 | `workflow_trigger` | authoring | `split_rule`, Topology `process_type` | RULE | S→W | | | | |
| O10 | `completion_rule` | authoring | `status`, Topology targets | RULE | S→W | | | | |
| O11 | `shortage_policy` | authoring | – | RULE | S→W | | | | |
| O12 | order header | schema only (`order-header.schema.json`) | `order_type`, Topology targets | RT | MAP | | | | |
| O13 | order position | schema only (`order-position.schema.json`) | MasterData `item`, `load_unit_type` | RT | MAP | | | | |

## 4. Allocation-as-Code

Contract: none compiled. `tools/precedence.py` is the reference
implementation of the rule selection a runtime must make.

| # | Entity | Contract source | References | Class | Direction | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|
| A01 | `company` | authoring | – | ORG | S→W | | | | |
| A02 | `facility` | authoring | Topology facility (same id) | ORG | S→W | | | | |
| A03 | `allocation` (building) | authoring | Topology building (same id) | ORG | S→W | | | | |
| A04 | `selection_strategy` | authoring (`elements/`) | – | CAT | S→W | | | | |
| A05 | `placement_strategy` | authoring (`elements/`) | – | CAT | S→W | | | | |
| A06 | `fields` (allowed zone types and strategies) | authoring | A04, A05 | STR | S→W | | | | |
| A07 | `owner_zones` | authoring | Topology zone, MasterData owner | STR | S→W | | | | |
| A08 | `search_rule` with steps | authoring | `applies_to`, Topology zone, `selection_strategy` | RULE | S→W | | | | |
| A09 | `putaway_rule` with steps | authoring | `applies_to`, Topology zone, `placement_strategy`, `load_unit_type` | RULE | S→W | | | | |
| A10 | `applies_to` scope and its precedence | authoring | MasterData `category`, owner, `item` | RULE | S→W (scope by `item_id`: W→S) | | | | |
| A11 | `fixed_bin_assignment` | authoring | MasterData `item`, `uom_type`, Topology `storage_point` | ITEM | W→S | | | | |
| A12 | `area_assignment` | authoring | MasterData `item`, `uom_type`, Topology zone | ITEM | W→S | | | | |

## 5. Composition (Warehouse-as-Code)

| # | Entity | Contract source | References | Class | Direction | Target object | R | W | Finding |
|---|---|---|---|---|---|---|---|---|---|
| W01 | site manifest | authoring (`sites/<customer>/<facility>.yaml`) | Topology facility, Allocation facility, MasterData company, order types with their buildings | ORG | – (entry point of the adapter) | | | | |

## 6. Totals

| Repo | ORG | CAT | STR | RULE | ITEM | RT | AUTH | Total |
|---|---|---|---|---|---|---|---|---|
| Topology | 4 | 9 | 20 | 2 | – | – | 3 | 38 |
| MasterData | 1 | 5 | 1 | – | 5 | – | – | 12 |
| OrderOrchestration | 3 | 2 | 2 | 4 | – | 2 | – | 13 |
| Allocation | 3 | 2 | 2 | 3 | 2 | – | – | 12 |
| Warehouse-as-Code | 1 | – | – | – | – | – | – | 1 |
| **Total** | **12** | **18** | **25** | **9** | **7** | **2** | **3** | **76** |

Three catalogs in Topology (T33 to T35) are pinned copies of MasterData
catalogs. Without them the family has 73 distinct entities.

By direction: 7 entities flow from the WMS to the specification (class
ITEM), 2 are mapped only (class RT), 3 are not transferred (class AUTH),
1 is the entry point (W01). 60 flow from the specification to the WMS;
the remaining 3 are the pinned copies T33 to T35, which follow their
MasterData original.

## 7. Findings on the specification side

These points are visible before any target system is examined.

1. **Only Topology has a full machine contract.** It has a compiled
   artifact, a content hash, an import policy and a plan step. MasterData
   compiles items only, per category, without hash or plan.
   OrderOrchestration and Allocation have no compiled form. An adapter
   for these three must read authoring YAML, which the implementation
   guide advises against for Topology.
2. **Catalogs are in no compiled artifact.** 18 catalog entities must be
   read from `elements/`. An entity in the Topology artifact refers to
   catalog ids that the artifact does not carry.
3. **Packaging, sourcing and lifecycle are not in the compiled item.**
   The interface contract of ADR-0002 covers M08 and M09 only. An export
   of a real item master needs a shape for M10 to M12 too.
4. **Seven entities flow in the reverse direction.** For class ITEM the
   adapter is an exporter. The consistency rules that need item data
   (all except R4, R5 and R7) then run on real data.
5. **Order header and position are runtime shapes.** There is nothing to
   synchronise. The adapter question is whether the fields of a real
   order map to O12 and O13.
6. **Stock owners are undecided.** ADR-0002 leaves open whether real
   owners are specification or runtime data. M01 and A07 depend on it.
7. **The site manifest carries no version.** It names paths in the
   sibling repos but no commit or tag. A site is not reproducible until
   it does. An adapter should record the commits it imported.
8. **`hazmat_class` exists twice.** Topology and MasterData each have a
   catalog of that name. `elements/catalog_sources.yaml` in Topology
   pins `load_unit_type`, `storage_condition` and `uom_type`, but not
   `hazmat_class`. The two catalogs are independent and can drift.

## 8. Suggested order for filling in the matrix

1. Section 1.2 (storage structure). It has the strongest contract and
   the most instances, and a read-only comparison is low risk.
2. Section 1.5 and 2.1 (catalogs). Every other entity refers to them.
3. Section 2.2 (item level), as an export.
4. Section 4, then section 3. Both lack a compiled contract; expect the
   most `G3` findings here, because rule semantics differ between
   products.
5. Sections 1.3 and 1.4 last. Material-flow control is the area where
   products differ most.
