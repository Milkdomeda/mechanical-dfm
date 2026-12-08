# Assembly verification

## Operation record

Capture the operations that determine the layout or could make the assembly fail. An existing build record can hold this evidence.

| Field | Evidence |
| --- | --- |
| Step and prerequisites | Parts and tools already present, orientation of the build, supports or fixtures, and preceding operations required |
| Moving geometry | Component occurrence, moving subgroup, hardware, grip or tool envelope, and approach, seating, actuation, and withdrawal poses |
| Interface | Locating datums, free or constrained motion, target seat or contact, retention method, and how the operator or gauge confirms completion |
| Fit and access limit | Nominal and limiting clearance or interference, its direction and location, the tolerance stack and source, and the required margin |
| Result and evidence | Pass, fail, unverified, or inapplicable, with CAD or export revision, the check method, coverage, witness pose or section, and any physical verification needed |

For a locating pair, check how the two patterns align at tolerance extremes. A round primary locator with a secondary locator relieved along the line joining them can accommodate pitch variation while controlling clocking. Confirm that the allowed float, locating accuracy, and load path still meet the requirement. For a screw, a clear head envelope is only one condition. Also check the driver shank and body, engagement stroke, tightening and extraction at the required stage, and access to any back-side nut or counterhold.

For a recessed screw next to a raised feature, lay out the head, shaft, and required driver approach before locating the hole. Check the head above the recess lip as well as at the seat. Use the completed support geometry, including the root relief or blend, and only the other parts present at that assembly step. An unobstructed straight insertion can be demonstrated by clearing the swept head and shaft envelopes from outside the feature to full seating. Repeat for nearby screws with different surroundings. If access relies on a preinstalled or captive screw, document the prerequisite and verify the actual sequence.

## Check with text-to-CAD

Use the installed text-to-CAD `cad` skill and confirm options with the installed CLI. In source, use labeled physical components in a build123d `Compound`. Create stage-specific models or explicit measurement scripts for operations where the parts present change. Keep temporary fixture, tool, or hand envelopes clearly labeled in the check model.

| Question | Check |
| --- | --- |
| Are the intended occurrences and datums in the right place? | Inspect the model and named refs. Measure signed seat gap or engagement, alignment, and the bearing or locating footprint where relevant. |
| Do any physical parts overlap in the assembled or staged pose? | Run `cad model interference` with `--json` and explicit `--pose` values where available. Read overlaps, intended fits, and unmeasured pairs. |
| Can the component and its tool get there and back out? | Use a conservative swept envelope, a documented native pose or joint sweep, or a check script with explicit transforms at entry, turns, tight passages, seating, and withdrawal. Include combined translation and rotation where the operation requires both. |
| Did the handoff preserve the controlling geometry? | Reimport the delivered STEP and check occurrence placements and critical interfaces with the same datum convention. Run `cad step interference` for static overlap. Match that export to the native motion evidence by revision. |

Use the project's paths, document IDs, and defined names in the following commands.

```bash
cad model inspect "$assembly_id"
cad model interference "$assembly_id" --pose seated --json
cad model interference "$stage_id" --sweep insertion 0 24 --step 0.25 --json
cad step interference "$export_step" --json
```

The sweep example samples a modeled linear joint named `insertion` from 0 to 24 mm. Choose poses and resolution for the actual operation. Measure at the constriction and refine where a gap approaches the limit. Where a continuous clearance claim is required, check a conservative swept envelope or bound the maximum relative motion between a measured pose and the unsampled poses it represents. Account for both translation and angular motion at the farthest relevant point. Reserve the resulting bound as well as model uncertainty and tolerance effects in the margin. If that cannot establish coverage, report the sampled result and keep the unverified interval open.

In a check script, resolve the correct placed occurrences with `cad.build123d.leaves`. Use `closest_points` for minimum separation and witness locations and `overlap_volume` for volumetric interference of solid pairs. A zero distance can indicate touch or overlap. Check intended seating on the designated contact and verify signed dimensions and footprints. Record the overlap threshold separately from the required physical clearance. Keep a pair reported as unmeasured open.

Use `--fit` only for the exact occurrences in a justified intentional interference fit. Measure the fit dimensions against their specified range and check unintended interference around the intended fit region. Verify assembly force, deformation, and retention with applicable supplier data, analysis, or trials. Use explicit interference checks for modeled rigid motion and separate evidence for compliant insertion, pinching, cable bend radius, press force, or human and robot handling.

## Worked sequence example

A rigid cartridge projects 12 × 8 × 4 mm along X, Y, and Z and moves on a base along +X. Its X center starts at −6 mm and finishes at +20 mm. A bridge occupies X = 8–10 mm and spans the cartridge's width and height. The text-to-CAD STEP checks returned no overlap at the two endpoints and 64 mm³ of bridge-to-cartridge overlap at X = 9 mm. The swept cartridge envelope returned no overlap with the base when checked before installing the bridge.

If the bridge is designed to be mounted from above, insert and seat the cartridge first, then lower and fasten the bridge. Check bridge and driver access on the new partial assembly, and plan bridge removal first if cartridge replacement is required. Use the stage-specific solids to verify both operations. The example isolates sequence and geometry, with no production tolerances or tool performance assumed.

For the underlying principles of part consolidation, handling, and insertion, see [Boothroyd Dewhurst's design for manufacture and assembly overview](https://www.dfma.com/resources/what-is-dfma.asp).
