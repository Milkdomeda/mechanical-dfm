# Milling and holemaking

## Derive the shape from a viable setup

| Concern | Decide during design | Evidence at the critical region |
| --- | --- | --- |
| Stock and workholding | Select blank and approach faces. Reserve clamp pads, jaw engagement, locator access, sacrificial stock or a holding tab if needed. Schedule datum creation and part flips. | Sketch setup datums, fixture, intermediate stock and clamp locations. Identify the final operation that removes sacrificial material. |
| Pockets and internal edges | Size plan-view corners for a reachable rotary cutter. Check the floor-to-wall edge independently against the actual cutter end or finishing path. Choose pocket depth, narrow passages and radii from the cutter, neck and holder that can reach the entire cut. | Section along the tool axis. Check the deepest or narrowest path, sweep the full tool envelope, and confirm end radius and usable reach. An internal chamfer needs its own cutter approach and protected neighboring faces. |
| Holemaking and threads | Plan a stable entry, exit or blind-bottom clearance, aligned pilot and finish operations, and chip escape. Keep mating engagement and the callout for full effective thread length distinct from total drilled depth and tool runout. Choose reaming or boring where fit requires a finish operation. | Check entry and exit, point depth, shoulders, cutter travel and clearance. Inspect holes meeting another opening or free edge for interrupted cutting, target wall and trapped burrs. Verify gauging access and drawing callouts. |
| Thin walls and intersecting features | Leave temporary support or finish slender walls late. Consider cutting direction, workpiece and tool stiffness, release from clamping, and the effects of finish. Use a changed setup, wider opening or relief when it protects the functional load path. | Measure the minimum ligament and check its extent at the junction and tolerance extremes. Confirm a credible workholding and inspection sequence. |
| Hidden features and finishing | Assign internal grooves, back chamfers, undercuts and inaccessible corners to an actual cutter or a qualified secondary process. Group compatible edge breaks and eliminate needless setups. | Show entry and withdrawal path, holder clearance, accessibility for chip removal and deburring, and stock remaining before each operation. |

## Holes near free edges and other cuts

1. Establish which material must remain around the hole for cutter support, deburring, fastener seating and the load path. Choose the required remaining material from the feature function and the actual process or supplier capability. Keep a provisional limit explicit until that capability is known.
2. In sections normal to the hole axis, compare its largest final envelope with the nearest exterior profile, pocket, chamfer, relief or neighboring cut throughout the affected depth. Start a round through-hole check with the shortest axis-to-boundary distance minus the local cut radius. Include the opening geometry, counterbore or countersink, thread major diameter and edge breaks where present, plus the hole-location and nearby-profile tolerances. Use an axial section or tool sweep for changes through the thickness, blind drill points, thread lead and runout. A positive nominal gap at one end can still leave an open wall elsewhere.
3. Inspect the stock at the holemaking stage for interrupted entry or side loading, then verify the ligament and seating land on the final modeled solid after related cuts. Shift the hole, widen or reshape its pad, or change the feature or process sequence when the required material is unavailable. Specify an intentional open-sided feature and its feasible operation explicitly if the function permits one.

## Part-build check for holes beside rounds and blends

1. Locate the hole from the finished surrounding profile. Reserve the full pilot, counterbore or countersink, including the entry space above the mouth and any locating or seating land. For a straight axial operation, project the largest required cutter cross section up the tool axis from the feature to free space. Include neighboring rounds and blends in this projection even when they start above the recess. Budget room for cutter, shank, holder, stock and fixture at the planned machining stage.
2. Inspect the isolated solid after building the hole. Reopen that check after adding a fillet, rib, boss or Boolean that can affect it. In the critical axial section, or using an exact solid check, verify the bore and recess void, the approach above the opening, and the required material at the shoulder and surrounding wall. A closed ring at the counterbore floor can coexist with a blocked approach above it. Record the result and repeat on the issued part export.
3. If surrounding material intrudes into the required void or blocks the planned operation, relocate the hole, adjust the nearby profile while retaining its functional root, or establish a feasible alternate setup and machining operation. Recheck cutter access, seating land and residual material after the fix. When tooling dimensions are provisional, record the actual tool, holder and fixture checks as open conditions.

## Optional CAD screen

With text-to-CAD, screen an isolated STEP in the context of the planned machine. Supply the axes, end-mill diameters and stock dimensions where confirmed. The example variables represent shop inputs in millimetres and the material accepted by the checker.

```sh
cad step dfm "$part_step" --process cnc --material "$stock_material" \
  --axes "$machine_axes" --tools "$mill_diameters" --stock "$stock_size" --json
```

Check coverage and assumptions in the result. Use the actual cutting and holder assembly for collision verification. Use the planned fixture, material-specific capability, and inspection method for shop acceptance. [Protolabs CNC design guidance](https://www.protolabs.com/resources/design-for-machining-toolkit/) · [Protolabs milling guidelines](https://www.protolabs.com/services/cnc-machining/cnc-milling/design-guidelines/) · [Sandvik tool, fixture and vibration guidance](https://www.sandvik.coromant.com/en-us/knowledge/milling/pages/vibration.aspx)
