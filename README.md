# Mechanical DFM

Mechanical DFM is a design-for-manufacturing skill bundle for mechanical CAD.
It plans manufacturing and assembly before modeling, derives critical geometry
from those operations, and checks the exported part against the plan.

## Use the bundle

Clone this repository, or copy the skill directories from `.agents/skills/`
into your project’s `.agents/skills/` directory. Keep the directories together
so the coordinator can load the relevant specialist. In Codex, start a custom-part
design or DFM review with `$mechanical-dfm`. You can also ask your agent to read the
[coordinator](.agents/skills/mechanical-dfm/SKILL.md) directly.

| Skill | What it establishes before CAD |
| --- | --- |
| [Mechanical DFM coordinator](.agents/skills/mechanical-dfm/SKILL.md) | Manufacturing route, critical interfaces, and process-specific evidence |
| [FFF printing](.agents/skills/dfm-fff/SKILL.md) | Print orientation, wall and junction geometry, and hardware access |
| [CNC machining](.agents/skills/dfm-machining/SKILL.md) | Stock, setups, workholding, tool access, and inspection |
| [Injection molding](.agents/skills/dfm-injection-molding/SKILL.md) | Parting, mold withdrawal, draft, and wall construction |
| [Sheet metal](.agents/skills/dfm-sheet-metal/SKILL.md) | Blank development, bend sequence, tool clearance, and relief geometry |
| [Design for Assembly](.agents/skills/dfm-assembly/SKILL.md) | Build sequence, locating, insertion, tool access, and service |
| [Standard Parts](.agents/skills/dfm-standard-parts/SKILL.md) | Catalog CAD selection, placement, source traceability, and dimension-based fallbacks |

To make DFM a required step for custom mechanical parts, direct your agent in
your project instructions to apply the coordinator before proposing geometry and
verify the fabrication export against the process plan.

The [v0.7.0 bundle lock](.agents/skills/mechanical-dfm.lock.json) records the exact
skill and reference files.

## Conveyor example

This single build applies Standard Parts to a compact motorized conveyor with a
100 mm belt and Ø40 mm rollers at 200 mm centers. Of its 68 purchased-component
occurrences, 58 use downloaded CAD and 10 use documented dimension-based models.

![CAD assembly of the compact belt conveyor with its NEMA 17 motor, four bearing supports, and visible fasteners](docs/assets/standard-parts-conveyor.png)

| Geometry source | Standard parts | CAD occurrences |
| --- | --- | ---: |
| Downloaded STEP | Sealed [608-2RS bearings](https://www.step.parts/parts/bearing_608_2rs_sealed_simple) | 4 |
| Downloaded STEP | [ISO 7089 M5 washers](https://normtorial.com/washers/iso-7089-din-125/) | 8 |
| Downloaded STEP | ISO 4762 M3 × 8, M3 × 10, M5 × 16, and M5 × 45 socket-head screws. ISO 10642 M3 × 12 and M4 × 12 countersunk screws. ISO 4017 M5 × 40 hex bolts and ISO 4035 M5 thin nuts. [STEP.parts catalog](https://www.step.parts/) | 46 |
| Dimension-based model | [Oriental Motor PKP244D23A2](https://catalog.orientalmotor.com/item/42mm-frame-stepper-motors/42mm-pkp-series-2-phase-bipolar-stepper-motors/pkp244d23a2) housing and shaft. The exact download was unavailable during the build. | 2 |
| Dimension-based model | [Ruland MJC15 jaw coupling](https://www.ruland.com/de/mjc15-6-a-jd10-15-85b-mjc15-5-4-5d-a.html), modeled as two hubs and an elastomer insert. Exact supplier CAD requires sign-in. | 3 |
| Dimension-based model | [Ruland MCL-8-F collar bodies](https://www.ruland.com/mcl-8-f.html). Their clamp screws are counted in the downloaded hardware above. | 4 |
| Dimension-based model | [Habasit FAB-2E belt](https://tdm.habasit.com/PDS/en-us/Food%20Belts/FAB-2E-en-us.pdf), configured as a 100 mm wide endless loop from the supplier's thickness and the conveyor layout. | 1 |

The reimported assembly had zero nominal solid overlaps and cleared the sampled
take-up and service paths. The initial rail fastener insertion sweeps also
cleared. Physical fit, belt handling, and loaded operation remain open.

## Paired test examples

Each pair used the same part brief. The comparison shows selected features from
independent CAD runs with and without the bundle. The sections come from the
actual test exports.

| Part and process | Matched comparison | Observed feature |
| --- | --- | --- |
| Upper clamp<br>FFF printing | ![Clipped clamp sections. R40 has a sharp notch at the saddle shoulder. R52 has a blended root.](docs/assets/dfm-fff-clamp.png) | R52 blends the curved saddle into the flat mount. Both shoulders cleared the notch check in **5/5 with DFM** and **0/5 without**. |
| Four-port connector<br>CNC machining | ![Port sections. The R57 preparation narrows at the end of the tap drill. The R64 bore stays at one diameter.](docs/assets/dfm-cnc-connector.png) | R57 narrows from the NPT tap-drill diameter to a Ø10 mm passage. R64 keeps the through-bore at Ø11.11 mm. The STEP shows the thread preparation. |
| ABS electronics enclosure<br>Injection molding | ![Mounting-tab root sections. E29 has a blocked vertical steel path. The same path is open in E76.](docs/assets/dfm-injection-enclosure.png) | E29's tool plan calls for a side slide at the tab. E76 changes the split and draft so the tab root releases vertically. |
| Mounting tray<br>Sheet metal | ![Flat blank details near the outer return bend. T68 has a straight edge. T57 tapers below the bend and runs straight through the bend zone.](docs/assets/dfm-sheet-metal-tray.png) | T57 stops its taper **4 mm** below the bend tangent. It passed the relief screen after that revision. All six final trays passed the geometry checks. |

The examples document CAD and process checks. Physical print fit, tool trials,
pressure proof and production qualification require separate evidence.

## License

[Apache-2.0](LICENSE)
