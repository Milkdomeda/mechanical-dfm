---
name: dfm-machining
description: Design or review custom parts made by conventional milling, turning, drilling, boring, reaming, or threading. Use before CAD layout to derive geometry from stock, workholding, machining setups, tools, tolerances, and inspection, including machining as a secondary operation.
---

# Machining Design for Manufacturing

## Plan the operation before CAD

1. Establish the part function, mating geometry, critical datums, nominal dimensions and tolerances, material and stock form, quantity, finish, and available shop capacity. Separate design requirements from shop preferences. Treat machine, stock, tool, and tolerance assumptions as provisional when the shop is unknown.
2. Compare credible process routes when the choice can change the part. Compare mill, turn, and combined setups by stock use, accessible axes, workholding, datum transfers, finishing and inspection. Record why the chosen route fits. Read [milling](references/milling.md) for prismatic or transverse machining and [turning](references/turning.md) for revolved geometry. Apply both when a part needs both operation types.
3. Define the stock-to-part sequence. Show the starting blank, the reference and clamping surfaces for each setup, the material left to hold, and when features and datums are rough cut, finished, deburred, and measured. Place tight related features in a common setup when practical. Account for centering or location error when the part is flipped or transferred. For a printed or molded blank, resolve the incoming geometry, stock allowance, gripping surfaces, and how its variation affects cleanup.

## Build geometry from the tool and setup

- For each critical cut, assign an approach direction, process and suitable tool, and identify the feature that tool leaves. Check clearance of the cutting edge, shank, holder, and fixture through entry, cutting travel, and retraction. Consider the current stock at that operation. Use documented shop tooling and workholding to set radii, reach, openings, relief, and tolerances. Describe a secondary operation explicitly when the primary route cannot produce the feature.
- Tie changes of section, pockets, edge treatments, and steps to a function or operation. Check thin features and local ligaments against clamping, machining, deburring, and service requirements. Keep necessary material until slender surfaces can be finished with adequate support. Plan chip exit, deburring, and access to confirm the result.
- Before locating a hole near a free edge, step, or another cut, establish the material needed for cutting support and the finished fastening or load path. Lay out the largest cutting and finish envelopes against the minimum remaining material. Leave the required ligament through the entire affected depth. Use the [edge and ligament procedure](references/milling.md#holes-near-free-edges-and-other-cuts) to choose the hole location and pad profile before modeling them.
- Lay out holes, counterbores and countersinks against the final profile of nearby radii, blends, ribs and shoulders. Reserve the approach for the full-size cutter from outside to the required depth. After building the hole and after any nearby Boolean or fillet, check the isolated part for the full opening, usable seat and unobstructed cutter approach. Use the [part-build procedure](references/milling.md#part-build-check-for-holes-beside-rounds-and-blends) before proceeding with dependent geometry.
- After each Boolean affecting a functional junction, inspect the actual solid across representative and worst-case sections before building further details. Check tool-directed internal corners, acute wedges or residual steps at curved-to-flat joins, tiny faces, hole breakout, interrupted cuts, and thin ligaments. Keep the mounting, bearing, and fit datums. Provide a reachable blend, suitable relief, reprofiled junction, or deliberately supported sharp break with a specified operation. Recheck both ends of the change and inspect the result again after related cuts.

## Confirm the handoff

Check the released model and drawing against the setup and operation plan. Show the tool and access evidence for critical regions, datum and dimension callouts, thread and blind-depth intent, and a way to measure the features after machining and finish. Use native CAD sections and available manufacturing screens for the geometry they measure. A CAM or supplier check may verify additional tool, workholding, or capability assumptions. Carry unverified critical feasibility or tolerance conditions forward as open items before fabrication release.

For a required closed hole, unintended breakout or a ligament below its process or functional requirement fails the feature. Confirm this on the finished export after cuts and access edits, including the controlling tolerance case. An overall CAD screen result does not clear a local finding. Disposition partial-hole, knife-edge, or thin-wall findings at the affected feature against measured geometry before closing the handoff.
