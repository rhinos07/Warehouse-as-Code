# Open Work Across the Repo Family

A map of what is still open across the four "-as-Code" repos and `WMS-POC`,
and in what order it makes sense to do it. It lives here for the same
reason the Domain Map and the ADRs do: sequencing and dependencies between
repos belong to no single repo.

**This is not a second source of truth.** Each repo's own README "Next
Steps" and `WMS-POC`'s "Findings" stay authoritative for the detail of an
item; this page says what exists, what blocks what, and why an item
matters. Where the two disagree, the owning repo wins.

Status as of the last pass (2026-11-03): ADR-0001's four measures are all
merged; sections A and B are closed; cross-repo checking (C1) is built -
site manifests plus `tools/check_sites.py` with all consistency rules
R1-R12. What remains is listed under "Suggested order" below.

## A. Unlocked by the technology anchor

`Topology-as-Code` now owns the zone → technology vocabulary
(`storage_type.technology`, derived onto `activity_area` by the compiler).
Both consumers can now stop improvising. These two are the immediate
follow-ups.

| # | Repo | Work | Closes |
|---|---|---|---|
| A1 | `WMS-POC` | ~~Drop the hardcoded `ZONE_TECHNOLOGY` table in `poc/engine.py`; read the technology from the compiled artifact instead.~~ *Done:* `ZONE_TECHNOLOGY` is gone; the POC reads the compiled technology (its Finding #8, which surfaced #9). | its Finding #8 |
| A2 | `OrderOrchestration-as-Code` | ~~Point `split_rule.when.dimension_value` at Topology's `storage_technologies` catalog.~~ *Done in the data:* every `dimension_value` (`autostore`, `shuttle`, `manual_warehouse`) is a catalog id; `manual_pick` is gone. Enforced since 2026-11-03 by `tools/check_sites.py` (C1). | the vocabulary drift below |

A2's former symptom (`b2c_multi_system` used `manual_pick` where
`b2c_standard` used `manual_warehouse`) is gone; both use `manual_warehouse`.

A1 is also the test for A2. Once the POC reads real technologies, `HBR`
resolves to `shuttle`, and `b2c_standard` has no rule claiming that value —
so running it should surface a genuine configuration gap rather than a
theoretical one.

## B. Correctness gaps

Real defects a runtime hits, not modelling preferences.

- **B1 — `completion_rule` re-fire / parent completion.** *Closed in
  `OrderOrchestration-as-Code`:* `action.supersedes_parent` moves the parent
  to a reserved terminal `superseded` status, and
  `completion-rule.schema.json` states normatively that a rule fires at
  most once per parent. `WMS-POC` implements both (its `_fired_rules` set
  is now the normative guard, no longer a workaround). Confirmed on
  2026-10-31 by running `python -m poc.cli` against current `main` of all
  four repos: `b2c_standard-001` ends `superseded`, the consolidation
  order is spawned once.
- **B2 — `applies_to` has no tie-break.** *Closed in `Allocation-as-Code`
  (stock-owner PR):* precedence is now item_id > owner + category > owner >
  category > default; since an item has exactly one id, owner and
  category, identical scopes are the only possible tie, and
  `tools/validate.py` rejects them. `tools/precedence.py` is the reference
  selection. `WMS-POC` now implements the full precedence and checks it
  against `tools/precedence.py` for every item of both example companies
  on each run (its Finding #12).
- **B3 — `SEARCH_DEFAULT` cannot produce a technology split.** *Closed in
  `Allocation-as-Code` #2:* `SEARCH_DEFAULT` now searches `PICK_ZONE_A`,
  then `AUTOSTORE_A`, then `HBR`, so a search-driven allocation can
  resolve to the `autostore` technology. `WMS-POC` Finding #9.
- **B4 — Inbound split target vs. putaway decision.** Found by `WMS-POC`
  executing `putaway_rule` (its Finding #13). `inbound_advice`'s split
  rules fix one target per technology (`SPLIT_TO_MANUAL_PUTAWAY` →
  `PUTAWAY_ZONE_A`), while the putaway rule chooses the zone per item and
  load unit (`COLD_ZONE_B`, `FIX`). `PUTAWAY_ZONE_A` covers neither, and
  its technology (`shuttle`, via `HBR`) is not the one the rule claims
  (`manual_warehouse`). Open: should a putaway split take its target from
  the putaway decision instead of the split rule? A cheap first step would
  be a consistency rule "a split rule's target lies in the technology it
  claims".
- **B5 — Putaway coverage gaps.** From the `WMS-POC` coverage report (its
  Finding #14), the inbound twin of B3: pallets go to `HBR` (`shuttle`),
  which no `inbound_advice` split rule claims; cases of items without a
  fixed place are admitted by no putaway step; and the AutoStore putaway
  split is unreachable, because nothing arrives in an AutoStore bin.
  Decanting (case → bin at goods receipt) is not modeled anywhere - open
  whether it is a putaway step, a work center process or a split.

## C. Structural, cross-cutting

- **C1 — Cross-repo referential integrity.** *Built.* Several reference
  classes cross repo boundaries (`target.id`, `item_id`, `zone.id`,
  `load_unit_type`, `applies_to.category`/`item_id`/`owner`), and no
  repo's own `tools/validate.py` resolves them. The decision was a shared
  tool here, run in CI: site manifests (`sites/`) bind the repos per
  facility; `tools/check_sites.py` checks the composition and, through
  `tools/cross_refs.py`, the plain cross-repo ids: order-type targets
  against the buildings each order type serves, workflow triggers
  against Topology `process_types`, Allocation zones and storage points
  (search and putaway) against the same-named Topology building,
  Allocation item ids, categories and owners against MasterData, and the
  targets and item ids of the example orders in
  `OrderOrchestration-as-Code/examples/` (manifest `examples`), including
  their `load_unit_request.load_unit_type`s, and `split_rule.when.dimension_value`
  (for `split_by: storage_technology`) against Topology's
  `storage_technologies` - the drift A2 had fixed by hand. Topology
  buildings are compiled with Topology's own `compile.py`. Runs in CI on
  every change and daily against the siblings' `main`. `load_unit_type`
  data is additionally covered by pinned copies (C1b). Facility ids are
  aligned too: Allocation uses Topology's `PA11` / `LP01` (was
  `facility_pa11` / `facility_lp01`), and the site check now rejects a
  mismatch.
- **C1a — Cross-repo consistency rules.** Beyond plain id existence,
  these rules compare *values* across repos. They run in
  `tools/check_sites.py` (`tools/consistency_rules.py`), through the site
  manifests. Principle: the runtime enforces the rules on every task;
  these checks only find configuration it can **never** satisfy (error)
  or always overrides (warning). E.g. R11 is an error only if no step of
  an item's putaway rule has a place with the item's storage condition -
  a zone list mixing conditions is fine, the runtime filters.
  *All implemented* (R7 as part of the id checks). R11 immediately found a
  real defect: `PUTAWAY_ITEM_003_LOT_PURE` sent the chilled ITEM_003 to
  ambient HBR/BLK only (fixed in Allocation-as-Code). The 3PL site
  `sites/example_3pl/lp01.yaml` (two owners, reserved rack sections,
  owner-scoped putaway, FEFO for one owner) exercises R1, R2, R6 and R10
  on real example data; R12 is covered by tests (no example allows
  substitution).

  | # | Rule | Repos | Severity | Origin |
  |---|---|---|---|---|
  | R1 | A `search_rule` with `FEFO` or `min_remaining_shelf_life_days` is the rule an item without tracked expiry gets. *Implemented:* error for a rule scoped to the item/category/owner, warning for the default rule (it also serves tracked items). | Allocation ↔ MasterData | error / warning | MasterData-as-Code PR #3 |
  | R2 | A `search_rule`'s `min_remaining_shelf_life_days` is above the item's total shelf life (error: no stock can qualify) or above `tracking.expiry.min_remaining_at_receipt_days` (warning: stock accepted at receipt may never ship). *Implemented.* | Allocation ↔ MasterData | error / warning | MasterData-as-Code PR #3 |
  | R3 | A `putaway_rule` sets `allow_mixed_lots` although every item it serves has `tracking.lot: none` (no effect). *Implemented.* | Allocation ↔ MasterData | warning | MasterData-as-Code PR #3 |
  | R4 | A `putaway_rule` step's `load_unit_types` contains an id that is not a `load_unit_type` (MasterData global catalog or the company's `load_unit_types.yaml`), or that no place in the zone accepts (`allowed_load_unit_types`). *Implemented.* | Allocation ↔ Topology | error | Allocation-as-Code PR #3 |
  | R5 | A `putaway_rule` step sets `allow_mixed_items: true` on a zone whose places all have `homogeneity_required`. *Implemented* as a warning: the runtime keeps them homogeneous anyway. | Allocation ↔ Topology | warning | Allocation-as-Code PR #3 |
  | R6 | A `putaway_rule` scoped by `item_id` has a step into an `owner_zones` zone not reserved for the item's owner (that step can never be used). *Implemented.* Owner and category scopes are checked by Allocation-as-Code itself. | Allocation ↔ MasterData | error | stock-owner PRs |
  | R7 | `applies_to.owner` names an owner the company does not declare (or the company declares none). *Covered by the id checks* (`cross_refs.py`). | Allocation ↔ MasterData | error | stock-owner PRs |
  | R8 | A `fixed_bin_assignment`'s place does not accept the load unit of the item's packaging level in the assignment's uom. *Implemented* (loose levels without a load unit are not checked). | Allocation ↔ Topology ↔ MasterData | error | fixed-bin PR |
  | R9 | A `fixed_bin_assignment` names a `uom` the item's packaging does not define (item existence: id checks). *Implemented.* | Allocation ↔ MasterData | error | fixed-bin PR |
  | R10 | A fixed place lies in an `owner_zones` zone (its storage type, or an activity area drawing from it) not reserved for the item's owner. *Implemented.* | Allocation ↔ MasterData ↔ Topology | error | fixed-bin PR |
  | R11 | No step of the `putaway_rule` an item gets (Allocation precedence) has a place with the item's `storage_condition` (MasterData). *Implemented.* | Allocation ↔ MasterData ↔ Topology | error | catalog-pinning PRs |
  | R12 | An order type sets `shortage_policy.allow_substitution: true` but no item of the company has a `lifecycle.substitute_item_id` (warning), or a substitute id is not an item of the company (error). *Implemented.* | OrderOrchestration ↔ MasterData | warning / error | shortage-policy PR |

  R1–R3 and R6 resolve item properties (tracking, owner) through `MasterData-as-Code`'s
  `tools/tracking.py` (category inheritance), so a cross-repo check must
  use the compiled MasterData artifact, not the raw `items.yaml`.

- **C1b — First cross-repo mechanism in use: pinned catalog copies (way
  A).** `Topology-as-Code` copies `load_unit_types.yaml` and
  `storage_conditions.yaml` byte-identically from `MasterData-as-Code`;
  `elements/catalog_sources.yaml` pins the source commit and hash,
  `tools/sync_catalogs.py` checks and re-pins, and a CI job compares the
  copies with the source at the pinned commit. A change in the source
  repo never turns the consumer red; taking it over is a deliberate
  re-pin. Candidate pattern for the rest of C1 where the consumer needs
  the *data*, not only the ids.
- **C1c — Topology follow-up: gross weight.** *Closed, not pursued:*
  adding `tare_weight` to the static storage-envelope check would only
  improve a design-time plausibility check. At runtime the weight of a
  load unit is measured by a scale; a calculated weight is too risky to
  rely on. Topology's bay and shelf load limits (`load_limits`) follow the
  same rule: Topology states the limits, the runtime compares the measured
  weight.
- **C2 — Schema strictness is uneven.** `Topology-as-Code` closes almost
  every schema with `additionalProperties: false`; the others close about
  half. Whether that is deliberate (younger repos, still moving) or drift is
  worth deciding rather than leaving implicit. Counted on 2026-11-03 as
  schemas with a top-level `additionalProperties: false`:

  | Repo | Closed schemas | Open |
  |---|---|---|
  | `Topology-as-Code` | 23 / 25 | `quantity` (definitions only, no top-level object), `uom-type` (pinned copy, must accept every source field) - both by design |
  | `OrderOrchestration-as-Code` | 7 / 13 | `channel`, `company`, `order-header` (open on purpose, `fields.yaml` extends it), `order-type`, `split-dimension`, `split-reason` |
  | `MasterData-as-Code` | 7 / 12 | `category`, `company`, `hazmat-class`, `packaging-material`, `uom-type` |
  | `Allocation-as-Code` | 7 / 12 | `allocation`, `company`, `facility`, `placement-strategy`, `selection-strategy` |

- **C3 — Test coverage is uneven.** Counted on 2026-11-03:

  | Repo | Test files | CI test job |
  |---|---|---|
  | `Topology-as-Code` | 14 | yes |
  | `MasterData-as-Code` | 5 | yes |
  | `Allocation-as-Code` | 4 | yes |
  | `Warehouse-as-Code` (site check) | 3 | yes |
  | `OrderOrchestration-as-Code` | 2 | yes |

  `Allocation-as-Code` and `MasterData-as-Code` test their newer rules
  (putaway, owners, fixed bins, tracking, barcodes, load units) but not
  their older checks. `OrderOrchestration-as-Code` has unit tests since
  2026-10-31 and runs `tools/validate_examples.py` in CI as well.
- **C4 — ADR-0001's L3 layer is only half built.** Extension sidecars
  exist in `Topology-as-Code` only. *Half done:* their `entity_type` is
  no longer a fixed enum - `tools/validate.py` takes the allowed types
  from what the compiler emits, so new entity kinds (`bay`, `shelf`,
  `route_aisle`, …) are extensible without a schema change. Still open:
  sidecars for the other three repos, following ADR-0001.

- **C5 — Compiled contract for the other three repos.** Only
  `Topology-as-Code` has a compiled artifact with content hash, import
  policy and plan step. `MasterData-as-Code` compiles items only, per
  category, without hash or plan; `OrderOrchestration-as-Code` and
  `Allocation-as-Code` have no compiled form. A runtime or adapter must
  read their authoring YAML, which the implementation guide advises
  against for Topology. Source:
  [`coverage-matrix.md`](coverage-matrix.md) finding 1.
- **C6 — Catalogs are in no compiled artifact.** The Topology artifact
  refers to catalog ids (`load_unit_type`, `storage_technology`, ...)
  that it does not carry; 18 catalog entities must be read from
  `elements/`. Coverage matrix finding 2.
- **C7 — Contract shape for packaging, sourcing and lifecycle.** ADR-0002
  makes the compiled item the interface contract for an export of a real
  item master. The compiled item has no packaging hierarchy, barcodes,
  sourcing or lifecycle values. Coverage matrix finding 3.
- **C8 — Version pins in the site manifest.** A manifest names paths in
  the sibling repos but no commit or tag; `check_sites.py` runs against
  the current `main` of each. A site is therefore not reproducible. The
  pinned catalog copies (C1b) already show the mechanism.
- **C9 — Conformance test suite.** JSON Schema fixes the form of a rule,
  not its behaviour. Today the behaviour is defined by `WMS-POC` and by
  reference code such as `Allocation-as-Code/tools/precedence.py`. A
  second runtime can read "FEFO with a shelf-life floor" differently.
  Needed: test cases of the form *configuration + stock + order →
  expected decision*, independent of any runtime. For a vendor-neutral
  specification this is the precondition for a second implementation.

## D. Open decisions

Not work yet — each needs a call before anything is built.

- **D1 — Shared-vocabulary extraction**, long deferred for `process_types`
  and `load_unit_types`. `storage_technologies` was settled by giving it
  an owner rather than extracting it. *Decided for `load_unit_types`:*
  owned by `MasterData-as-Code` (with `tare_weight`), together with the
  new `storage_conditions` catalog; `Topology-as-Code` keeps pinned
  copies (see C1, way A). `process_types` stays owned by
  `Topology-as-Code`.
- **D1a — UOM vocabulary drift.** *Closed:* `Topology-as-Code` now keeps
  a pinned copy of `MasterData-as-Code`'s `uom_types.yaml` (C1b) and
  checks `replenishment_strategy.unit_conversion` against it;
  `REPL_PICKFACE_A` converts to `each` instead of `piece`.
- **D2 — `Allocation-as-Code`'s `zone.type` excludes `work_center`**,
  although Topology's `work_center` can carry `storage_point_ref: true`
  (bookable WIP) and Orchestration's `target.type` already includes it. So
  a search cannot currently consider a packing station. Deliberate or
  oversight?
- **D3 — `channel.schema.json` is titled "Sales Channel"** but the inbound
  channel is not one. Its README already suggests renaming once a second
  non-sales case appears.
- **D4 — Does `search_rule` need an `order_type`/`channel` scope**, in
  addition to item/category?
- **D5 — Where does trading-partner master data live** (customers,
  suppliers) — `MasterData-as-Code` or its own repo? *Partly decided:*
  stock owners live in `MasterData-as-Code` as `company.yaml` `owners`,
  each item belongs to exactly one owner. Suppliers and customers remain
  open.
- **D6 — Operating mode per direction** (inbound and outbound / inbound
  only / outbound only). *Deferred.* The mode is a runtime state per
  aisle or machine: an aisle served by a machine (e.g. a stacker crane)
  must be switchable during operation, so it is not a fixed topology
  value. `Topology-as-Code` will later only state which modes an aisle
  or machine allows (e.g. `allowed_operating_modes` on `route_aisle` or
  `equipment`); the current mode is set at runtime.
- **D7 — Inventory procedure.** *Deferred.* Close to topology but not
  topology itself: the procedure depends on the storage type (a channel
  is in practice only countable at zero crossing), yet it is process
  configuration, not structure. Approval of count differences is a
  process (`OrderOrchestration-as-Code`). Legal basis in Germany: HGB
  § 240 (duty to take inventory) and § 241 (simplifications: sample,
  permanent, advanced or postponed key-date inventory); the exact time
  limits of § 241 have not been checked here.

  Inventory types to cover:

  | Type | Trigger | Typical use |
  |---|---|---|
  | Key-date (`key_date`) | Fixed date, whole area | Manual storage, block storage |
  | Permanent / cycle (`cycle`) | Interval; every point at least once per period | Rack storage, high-bay rack |
  | Zero crossing (`zero_crossing`) | A point or channel becomes empty | Channel storage, automated storage |
  | Putaway count (`putaway_count`) | First putaway onto an empty point | AS/RS, shuttle |
  | Statistical sample (`sample`) | Statistical selection | Large warehouses; needs auditor approval - leave out at first |
  | Controller count (`delegate_to_controller`) | The controller counts itself (camera, weighing) | AutoStore, AS/RS - analogous to the `DELEGATE_TO_CONTROLLER` placement strategy |

  Proposal (draft, not decided): a `strategies/inventory.yaml` next to
  `replenishment.yaml`, referencing the existing `activity_area`s with
  `activity: physical_inventory`:

  ```yaml
  inventory_procedures:
    - id: INV_HBR
      activity_area: INV_AREA_HBR
      procedures:
        - type: zero_crossing
        - type: cycle
          interval: { value: 12, unit: "month" }   # every point at least once
      count:
        blind: true                  # counter does not see the book quantity
        recount_tolerance_percent: 2 # deviation above this triggers a recount
  ```

  Open questions:
  1. Owner repo: `Topology-as-Code` (strategies/), `Allocation-as-Code`,
     or a repo of its own?
  2. Which procedures are needed first; is `sample` needed now?
  3. Do count rules (blind count, recount tolerance) belong here, or
     only procedure and area?
  4. Is `delegate_to_controller` a procedure of its own?
- **D8 — ABC (velocity) classification.** *Deferred, proposal only.*
  Today Topology `section.criteria.access_frequency` (e.g. `SEC_FAST`) is
  a free attribute nothing reads, and no item carries a class. Proposal:

  | What | Where | Why |
  |---|---|---|
  | ABC class per item | `Allocation-as-Code`, per building (e.g. `strategies/item_classes.yaml`), written by a script | The class is per warehouse, not global: the same item can be A in one hall and C in another, so not in MasterData's item master |
  | Class catalog (A/B/C, maybe X/Y/Z) | `Allocation-as-Code` `elements/` | Fixed vocabulary |
  | Rules by class | `applies_to: { abc_class: "A" }` on `putaway_rule` / `search_rule`, ranked between owner and category | e.g. put A items into the fast area first |
  | Storage area by class | Topology `section.abc_classes: ["A"]` instead of free `access_frequency` | The area states which classes it is meant for |

  Open: ABC only, or XYZ (demand variability) too? Is the class per
  warehouse or per client/item in the runtime WMS? Precedence position? Related:
  `area_assignments` (Allocation) and D7 (cycle counting often uses the
  ABC class for the count interval).
- **D9 — Bills of material / kits.** *Deferred until a kitting or VAS
  case exists.* Reference: myWMS `LOSBom` (parent item, child item,
  quantity, `pickable`). Not modeled anywhere. If needed it belongs in
  `MasterData-as-Code`: a kit item lists its components with quantity
  and uom, and states whether the kit is picked as a whole (pre-built
  and stocked) or assembled from its components at a work center.
  Open: pre-built vs. built-to-order (or both); does the kit carry its
  own stock, barcodes and tracking, or only its components; does
  OrderOrchestration explode a kit line into component lines, and if so
  as a split rule or a new position kind?
- **D10 — One status machine per order type, shared by its sub-orders.**
  From `WMS-POC` Finding #3, not yet tracked in `OrderOrchestration-as-Code`:
  `inbound_advice`'s `status.yaml` needs an ASN-only shortcut
  (`receipt_confirmed → completed`) so `update_parent_status` has a legal
  target, and every putaway sub-order is forced through
  `receipt_confirmed`, which means nothing for a piece split off after
  receipt. Open: should a sub-order (or a `split_rule`) be able to name
  its own status machine, or is the shared one plus shortcuts acceptable?
- **D11 — An explicit, vendor-neutral role per element.** *Proposal only.*
  From the AutomationML comparison (`docs/standards-crosswalk.md`, "What
  could be adopted", item 7). Today what a `Topology-as-Code` element *is*
  shows only in the list it sits in (`storage_types`, `doors`,
  `work_centers`, ...) and in fields such as `technology`. AutomationML
  keeps three things apart: role (what it is), system unit class (how it
  is built) and instance (where it is). The repos have templates
  (`rack_templates`, `equipment_types`) and instances, but no role.
  The idea is to adopt the role while keeping the format: YAML with
  JSON Schema.

  | What | Where | Why |
  |---|---|---|
  | Role catalog (e.g. `dock_door`, `rolling_gate`, `sorter`, `belt_conveyor`, `shuttle_rack`) | `Topology-as-Code` `elements/roles.yaml`, each entry stating its AutomationML, ISA-95 and VDMA counterpart | One place for the mapping instead of each tool's own table |
  | Optional `role` on elements | `Topology-as-Code` storage types, doors, work centers, reporting points, equipment, lanes/conveyors | Finer than the list key: a dock door vs. a rolling gate, a sorter vs. a plain belt |

  Today the Warehouse-Designer's AutomationML export and import hard-code
  this mapping in two tables (`ROLES`, `STANDARD_ROLES` in
  `src/automationml.ts` / `src/amlImport.ts`). A catalog would replace
  both, and other vendors' tools would get the semantics from the data.
  Open:
  - Does the role replace `technology` on storage types, or add to it?
  - Is the role required or optional?
  - Which mapping columns are worth keeping per entry?
  - Does a role belong in Topology alone, or in a shared catalog (see D1)?
- **D12 — Ports on conveyor elements.** *Deferred until conveyors with
  several in- and outlets need modeling* (sorter, merge, diverter).
  Crosswalk item 6. Today connections join whole nodes:
  `conveyor_main.connects: ["HBR", "DOOR_01", "WC_PACK_01"]` does not say
  where goods enter or at which outlet they reach `DOOR_01`. The
  Warehouse-Designer's AutomationML export has to add a `paths` attribute
  for exactly that reason. In AutomationML, connections attach to named,
  directed ports of an element.

  The idea, kept in YAML: a conveyor element declares
  `ports: [{ id, direction: in|out|inout }]`, and `connections`, `lanes`
  and `conveyor_segments` may name an end as `ELEMENT.PORT`. Reporting
  points cover part of this today (e.g. an aisle decision point).
  Open:
  - Ports on conveyors only, or on every place?
  - Does `compile.py` emit port-level `can_edge`s, and do movement rules
    address ports?
  - Does it overlap with reporting points (is a port a reporting point
    without a controller)?

- **D13 — Two `hazmat_classes` catalogs.** `Topology-as-Code` and
  `MasterData-as-Code` each own a catalog of that name; Topology's
  `catalog_sources.yaml` pins three other catalogs but not this one.
  Decide the owner, then pin the copy (same pattern as D1a). Coverage
  matrix finding 8.
- **D14 — Are real stock owners specification or runtime data?** Left
  open by ADR-0002. Owners are few and rules scope on them, which speaks
  for the specification; the customers of a logistics service provider
  change like master data, which speaks for the runtime. Related: D5.
- **D15 — Proof of vendor neutrality.** One adapter by the authors of
  the specification shows that the specification fits that product, not
  that it is neutral. Proposal: fill in
  [`coverage-matrix.md`](coverage-matrix.md) for a second, different
  target on paper (myWMS is open source and already the reference for
  several terms). Every finding then needs the decision "general WMS
  concept → core schema" or "property of one product → L3 extension".
- **D16 — Four repos or one.** The split is justified by different
  change frequencies and reviewers; directories with code owners in one
  repo give the same separation. The cost of the split is on record:
  vocabulary drift (A2), facility ids that had to be aligned, a daily cross-repo
  check, pinned catalog copies, and C8. No change proposed now; decide
  before a third party is asked to adopt the family.

## E. Unmodeled domains

From the Domain Map, plus one gap the Map does not currently name.

- **E1 — Inventory / stock state** (on-hand, reservations). `WMS-POC`
  Finding #11 makes the reservation half concrete: its search reads the
  ledger without decrementing it, so two orders would both "find" the same
  stock.
- **E2 — Wave / batch planning.** Untouched.
- **E3 — Putaway destination determination.** *Closed as configuration:*
  `Allocation-as-Code` models it with `putaway_rule` (#3, the inbound
  counterpart of `search_rule`, with a placement-strategy catalog), owner
  zones (#4) and fixed-bin assignments (#5), and the Domain Map has its
  own row for it. (Not to be confused with *slotting optimization*, which
  the Domain Map excludes as analytics: a putaway destination has to be
  decided on every inbound.) The runtime side is closed too: `WMS-POC`
  executes `putaway_rule` instead of its old hardcoded inbound split
  (its Finding #10), which surfaced B4 and B5.

## Suggested order

A1, A2, B1-B3, C1 (with C1a, all of R1-R12), C1c and E3 are done or
closed. `WMS-POC` caught up with the config on 2026-11-09 (putaway rules,
owner-scoped precedence) and immediately found B4 and B5 - the inbound
side had never been executed before.

1. **B4 and B5** - the inbound path from ASN to putaway sub-order. Needs
   a decision in `OrderOrchestration-as-Code` (where a putaway split's
   target comes from) and data fixes there and in `Allocation-as-Code`.
2. **D-items** as they become blocking (D10 is already visible in a running
   `WMS-POC` scenario); **C2/C3/C4 and E1/E2** as deliberate
   investments rather than reactive fixes.
