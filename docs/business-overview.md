# Warehouse-as-Code – an introduction for the business side

*[Auf Deutsch lesen](business-overview.de.md)*

This page explains what the "Warehouse-as-Code" repo family is about –
**no code, YAML, or technical jargon**. It's for anyone who wants to
understand what's described here and why, without editing the files
themselves. For the technical view (developers, architects), each repo's
own `README.md` remains the authoritative source – this page is a map, not
a replacement for it.

## What is this actually about?

Think of it as a **blueprint**, not a **construction log**.

- A blueprint fixes where the walls stand, where the doors are, which
  rooms exist, and what the rules are for renovating. It changes rarely
  and gets carefully reviewed.
- A construction log, by contrast, records what's actually happening
  today: who's on site right now, which room is currently occupied, what
  got delivered today. That changes constantly.

The repos in this family are exclusively **blueprint** – they describe how
a warehouse should be built and what rules it should run by. The actual
day-to-day business (current stock, live orders, which worker is doing
what right now) runs in the real warehouse management system (WMS) and is
deliberately **not** captured here.

The benefit: because the blueprint lives as plain text in a version
control system, every change is traceable, reviewable, and machine-checked
for contradictions – just like a blueprint that several architects need to
agree on together.

## The four building blocks

The overall "map" is split into four areas. Each answers its own question:

| Building block | Answers the question | In plain terms |
|---|---|---|
| **Topology-as-Code** | How is our warehouse laid out? | Racks, aisles, automation cells (e.g. an AutoStore grid), doors – and which goods movements between which areas are allowed at all. Also the rack statics (how much a bay and a shelf may carry), the travel order through the aisles and the check codes on the location labels. |
| **MasterData-as-Code** | What does an item look like? | Which facts an item must carry: how it's packaged (piece → case → pallet), its barcodes, whether lot, best-before date or serial number must be recorded, how it must be stored (ambient, chilled, frozen), who owns the stock, who supplies it, whether it's seasonal or being discontinued. The items in it are examples; the real item list lives in the running system. |
| **OrderOrchestration-as-Code** | How does an order get worked through? | The rules for how an incoming order gets broken into sub-orders, what has to happen for it to count as done – and what happens when stock is missing (deliver later, deliver what's there, wait, or cancel the line). |
| **Allocation-as-Code** | Where do we look first when we need stock – and where does new stock go? | The order in which warehouse areas get searched for matching stock and the principle used to pick among matches (e.g. oldest shelf life first). Also the putaway rules for arriving goods, areas reserved for one stock owner, and the form of fixed pick locations and target quantities per item and area (with examples; the real assignments live in the running system). |

These four building blocks build on each other. An order (orchestration)
needs an item (described by the item structure), which gets searched for somewhere in the
warehouse (allocation), and the goods then move along the allowed paths
through the physical warehouse (topology):

```mermaid
flowchart LR
    OO["OrderOrchestration-as-Code<br/>How does an order get broken down?"]
    MD["MasterData-as-Code<br/>What do we stock?"]
    AL["Allocation-as-Code<br/>Where do we look first?"]
    TO["Topology-as-Code<br/>How is the warehouse laid out?"]

    OO -- "needs items from" --> MD
    OO -- "sub-order looks for stock via" --> AL
    AL -- "searches areas from" --> TO
    OO -- "target point sits in" --> TO
```

## A day in the warehouse, worked through

The interplay is easiest to see through a concrete (simplified) example,
the same one used as a worked illustration in the repos themselves:

1. A customer orders two items in one order.
2. One item sits in the automated area (AutoStore), the other in the
   manually operated area. Because the two areas work differently, the
   order gets split into two sub-orders.
3. For each sub-order, matching stock gets found – following the
   configured search rules.
4. The goods move along the allowed paths to their respective target
   point.
5. Once both sub-orders are done, a rule kicks in that merges them into
   one shared shipping order.

```mermaid
flowchart TD
    A["Customer orders 2 items"] --> B["Order gets split into 2 sub-orders\n(automated / manual)"]
    B --> C1["Sub-order 1: automated area"]
    B --> C2["Sub-order 2: manual area"]
    C1 --> D1["Matching stock gets found\n(search order & selection rule)"]
    C2 --> D2["Matching stock gets found\n(search order & selection rule)"]
    D1 --> E1["Goods move to the target point\n(allowed paths in the warehouse)"]
    D2 --> E2["Goods move to the target point\n(allowed paths in the warehouse)"]
    E1 --> F["Both sub-orders done"]
    E2 --> F
    F --> G["Merged into one\nshared shipping order"]
```

Every arrow in this picture corresponds to a rule stored somewhere in one
of the four building blocks – but nobody has to read the rule itself to
understand the overall flow.

## What a planner can describe today

The building blocks above are kept short on purpose. In more detail, a
logistics planner can already describe the following – each as a rule
that gets checked automatically before it reaches the live system:

**The warehouse (Topology)**
- Storage areas with their racks, aisles, levels and individual
  locations, generated from a grid rather than typed in one by one.
- Rack statics: how much one bay (the space between two uprights) and one
  shelf may carry in total. The live system weighs the goods and compares
  the measured weight against these limits – a calculated weight is
  deliberately not used.
- The basis for travel paths: the order of the aisles and of the
  locations within an aisle, and from which ends an aisle can be entered.
  Which direction a picker actually walks is decided live.
- The check code printed on each location label, maintained per location
  (typically loaded by a script, e.g. from the label printing system).
- Storage conditions per area (ambient, chilled, frozen), so cold goods
  can only be planned into cold areas.

**The items (MasterData)** – per item category, shown on example items
- Packaging levels with barcodes and the load carrier used per level.
- Whether lot, best-before date or serial number must be captured, and
  minimum remaining shelf life at goods receipt.
- The stock owner, for warehouses that hold stock of several customers
  (e.g. a logistics service provider).

**The orders (OrderOrchestration)**
- How orders are split (e.g. by storage technology) and merged again.
- What happens on a shortage, per order type, and which alternatives a
  single order may choose.

**Stock search and putaway (Allocation)**
- Where to search first, and by which principle.
- Where arriving goods should go: e.g. next free location, next to
  existing stock of the same item, close to the outfeed.
- Areas reserved for one stock owner, fixed pick locations with
  replenishment thresholds, and target quantities per item and area
  (typically the result of a slotting analysis, loaded by a script).

## Putting a site together

Each building block is maintained on its own. A short **site manifest**
per location (in this repo) says which parts belong together: which
warehouse layout, which item structure, which order types – and which
building each order type serves.

Every change is then checked automatically across all four building
blocks, for example: does every target an order type names exist in its
building? Does every example item a rule mentions exist in the item definitions? This
check also runs once a day, because a change in one building block can
break another without anyone touching it.

## Why split this across four separate "blueprints"?

Because the four questions need answering at different frequencies, by
different people:

- **The physical structure** (where the racks stand) changes rarely –
  only during a rebuild – and gets reviewed accordingly strictly.
- **The process rules** (e.g. how an order gets split, or in what order
  stock gets searched) change often, because logistics planning reacts to
  them – so review is deliberately looser.
- **The item structure** (which facts an item carries, and the rules per
  item category) changes rarely. The items themselves change per new
  product – which is why they live in the running system, not here.

This separation is deliberate, so nobody accidentally mixes a rare,
consequential change (e.g. to the warehouse structure) with an everyday
one (e.g. a new search rule).

## Important: what is **not** described here

Just like a blueprint doesn't show who walks through which door today,
these repos do **not** show:

- the real item list (only the item structure and a few example items
  are here),
- the actual current warehouse stock,
- live, real orders and their current status,
- which concrete task is currently assigned to which worker or vehicle,
- workforce scheduling,
- yard management (trucks, dock doors, time slots),
- optimizing which item sits in the most efficient location (slotting) –
  only its result (target quantities per item and area) can be stored.

All of that lives in the real, running warehouse management system – not
in these repos. That's a deliberate decision, not a gap.

## What's still being worked on?

- So far there's only the **search strategy** for stock
  (Allocation-as-Code) – the actual stock and reservation state itself
  isn't captured anywhere in this repo family, by design.
- **Wave/batch planning** (how multiple orders get bundled and worked
  through together) hasn't been touched at all yet.
- The automatic cross-check also checks deeper consistency rules – e.g.
  "an item that must be stored chilled must not be put away into an
  ambient area". So far it checks them against the example items only;
  checking a real site needs an export of the real item list from the
  running system.
- Recorded and deliberately deferred until there is a concrete need:
  operating mode per direction (inbound only / outbound only, a live
  switch), the inventory procedure, ABC classification, bills of material
  and kits, and rules per supplier or customer.

## Where can I find more?

- The technical overview and current status of every area: this repo's
  own [`README.md`](../README.md).
- For details on a single building block: the respective `README.md` in
  [`Topology-as-Code`](https://github.com/rhinos07/Topology-as-Code),
  [`MasterData-as-Code`](https://github.com/rhinos07/MasterData-as-Code),
  [`OrderOrchestration-as-Code`](https://github.com/rhinos07/OrderOrchestration-as-Code),
  and [`Allocation-as-Code`](https://github.com/rhinos07/Allocation-as-Code).
- Building an actual WMS runtime against these repos:
  [`wms-implementation-guide.md`](wms-implementation-guide.md) – the
  technical counterpart to this page.
