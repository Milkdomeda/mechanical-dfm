---
name: mechanical-dfm
description: Select and apply manufacturing and assembly methods before designing or editing custom mechanical CAD. Use for new parts, process or assembly changes, DFM redesigns, and fabrication handoff. Routes to the relevant manufacturing and assembly skills and tracks evidence against the exported revision.
---

# Mechanical DFM

Use the manufacturing operation to determine the construction of the part. Apply this workflow before CAD, as critical geometry is built, and at fabrication handoff.

## Establish the assembly

Before choosing detailed geometry, load [Design for Assembly](../dfm-assembly/SKILL.md) when a new or changed design affects how a part or assembly is located, inserted, fastened, inspected, or removed. This applies to a custom part that interfaces with an existing assembly as well as a new assembly. Plan the critical sequence, access, and fit alongside the relevant process specialists. Reopen both decisions when an assembly fix changes a fabrication constraint or a process change affects the assembly.

For an assembly or system design that uses standard or purchased components, load [Standard Parts](../dfm-standard-parts/SKILL.md) before laying out its mating geometry. Source the CAD for the selected parts, or record a verified dimension-based fallback where a usable exact-match CAD asset cannot be obtained. Keep the sourced part and its interface evidence tied to each occurrence through export.

## Select the route

- Capture function, load directions and environment, critical interfaces, tolerances, permitted envelope, quantity, material requirements, and available equipment. Read existing drawings, BOMs, and project decisions before inferring missing inputs. Classify each custom part in a mixed assembly. Treat catalog parts as interface constraints unless the task modifies them.
- Honor the specified route. If it is unspecified, compare plausible routes on capability, material, geometry, quantity, cost, and available equipment. Record why the selected route fits. Distinguish an intended production route from prototype fabrication. Use a provisional route for reversible work when facts are missing. Keep decisions conditional where different viable routes imply different architecture.
- Select and load the relevant specialist before setting part geometry. When the route has no installed specialist, work from documented process guidance for a provisional design and record the manufacturing evidence still required.
- Record each primary and secondary operation. Resolve conflicts between the geometry an operation receives and what the preceding operation can leave. Reopen affected geometry and checks when the process, material, or equipment changes.

| Selected process | Apply before designing its features |
| --- | --- |
| Milling, turning, drilling, boring, reaming, or threading | [Machining Design for Manufacturing](../dfm-machining/SKILL.md) |
| Cutting, punching, press-brake bending, panel bending, or other forming of sheet stock | [Sheet Metal Design for Manufacturing](../dfm-sheet-metal/SKILL.md) |
| Thermoplastic injection molding | [Plastic Injection Molding Design for Manufacturing](../dfm-injection-molding/SKILL.md) |
| Material extrusion, FFF or FDM | [FFF Design for Manufacturing](../dfm-fff/SKILL.md) |

For a mixed route, apply each relevant specialist to the operations it owns. For example, use the sheet metal skill to establish the formed shape and bending sequence, then use the machining skill to locate a precision hole from its formed datums and verify access and workholding.

## Construct the part

Record a brief manufacturing plan using the [part record](references/part-record.md). Set the overall construction and critical dimensions from the specialist's rules or documented process guidance. For each critical feature, identify how it will be made, supported or held, reached, finished, and measured. In particular, reason through novel geometry from the operation and its available capability. Where there is no feasible operation, change the construction or specify a credible secondary operation.

Inspect the actual resulting shape after Booleans and edits affecting roots, openings, thickness, or interfaces. Verify combined geometry as well as individual features. Section around potential thin ligaments or sudden transitions. Preserve functional interfaces and access when simplifying geometry. A smooth-looking surface or a valid CAD solid leaves process questions open.

When a later operation adds, removes, or rounds material near a critical feature, reopen its part-level manufacturing check as part of that CAD build. Compare the finished solid with the feature's required void, retained material, and process access. Record the affected feature and evidence on its [part record](references/part-record.md). Resolve an obstruction or an unworkable geometry before building dependent features. Verify the resulting part again on export, independently of checks that require the mating components.

## Close the review

Verify the production export and its interfaces against the applicable manufacturing and assembly plans. Tie evidence to the revision or content hash. Distinguish required conditions from cost or yield preferences, and distinguish measured values from assumptions. Record an unverified condition when the tool cannot evaluate it or the capability is unknown. Keep fabrication handoff pending while a critical condition is unresolved. Keep physical fit and structural qualification distinct from DFM evidence.
