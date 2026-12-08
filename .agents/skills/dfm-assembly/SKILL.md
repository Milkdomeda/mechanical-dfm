---
name: dfm-assembly
description: Design or review how mechanical parts are handled, located, inserted, joined, inspected, and serviced. Use before detailed CAD for a custom assembly or a changed mating interface, fastening method, assembly sequence, or service operation. Applies across manufacturing processes and supports text-to-CAD verification.
---

# Design for Assembly

Use the assembly operation to determine the architecture and interface geometry. Start during concept layout when a new or changed part affects how an assembly goes together. Develop the sequence alongside the Mechanical DFM process specialists so locators, lead-ins, reliefs, and access features remain manufacturable.

## Establish the assembly before detailed CAD

1. **Set the build context.** Identify the stable base or fixture, installation orientation, operator or equipment, joining method, protected surfaces and interfaces, and any service or replacement requirements. Use real part, fastener, tool, connector, and fixture envelopes for critical steps. Record provisional dimensions when actual components are unavailable.
2. **Simplify the architecture.** For a separate part, identify the function that requires it to stay separate, such as relative motion, a different material or treatment, a necessary assembly step, or service access. Compare plausible changes using part count, handling, insertions, fastenings, reorientations, tool changes, and specialized fixtures as applicable. Keep separation where it protects function, fit, manufacture, or repair.
3. **Plan the partial build.** Starting at the base, identify what is present at each critical step, what moves, how it is held, the approach from outside to seated, and how it stays located while being secured. Resolve precedence conflicts involving captive hardware, wiring, covers, gauges, clamps, and tools. A straight insertion is desirable where it simplifies the operation. A verified angled, offset, or compound path is acceptable. Plan a separate removal sequence when service is required.
4. **Derive the interfaces.** Locate the component before applying retention force. Assign functional datums and the degrees of freedom each locator controls. Size lead-ins, support, and free clearance from the limiting part and process variation. Use interchangeable orientations when function permits. Where the orientation matters, make the wrong orientation physically unable to reach a plausible seated or fastenable state. Define a positive seating or inspection witness.
5. **Reserve access until completion.** Check the envelope from initial approach through operation and tool withdrawal. Include grasp, driver or socket body and engagement stroke, wrench swing or counterhold, and the reaction path, where applicable. For threaded joints, check grip range, usable engagement, bottoming clearance, and access with the specified hardware. For press, snap, or adhesive joining, plan the force or cure and the inspection of the completed joint.

Before committing a critical interface, record the controlling stage, path or section, limiting clearance or blocking condition, and the resulting design decision. Revise the architecture or sequence if a necessary operation has no credible path. If the solution adds an access cut or lead-in, recheck the remaining bearing land, the local wall, and the manufacturing route for the new geometry. Use the [operation record and CAD checks](references/assembly-verification.md) for evidence.

## Build and verify in CAD

- With text-to-CAD, load its `cad` skill. Keep physical components separately labeled in the assembly and identify repeated parts by occurrence. Check the actual geometry at the first workable layout and after edits to a locator, fastening feature, joint, or access opening.
- Check seating and alignment in the final pose. Check critical insertion, fastening, and withdrawal through the partial build with the moving part, required tooling or grip, and all blockers present for that step. Use a verified sweep, a conservative envelope, or intermediate exact-geometry checks with sufficient resolution for the expected margin. Record whether coverage is continuous or sampled.
- Include critical fasteners installed during the initial build, including hardware that stays in place for every service procedure. For a recessed head near a pillar, rib, blend, or overhang, verify the complete fastener path into the recess and then the driver path and seating land. Use the final support solid with those nearby features present.
- Verify the governing tolerance stack against the functional limit. Include size and position, angular error, coatings or process effects, and relevant assembly float where they constrain fit. Record the nominal and limiting values and the basis for each. Treat intended contact, specified interference fits, and unintended overlap individually.

## Handoff

Record the sequence, critical access and fit evidence, exact CAD or export revision, and unresolved conditions. Recheck the critical final interfaces on the delivered geometry. Geometric evidence supports the conditions it evaluates. Keep fabrication release pending for unresolved critical assembly conditions such as fit at tolerance limits, insertion or retention force, or actual tool or fixture capability.
