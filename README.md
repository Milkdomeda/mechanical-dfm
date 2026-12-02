# Mechanical DFM

Mechanical DFM is a design-for-manufacturing skill bundle for mechanical CAD.
It selects a manufacturing route before modeling, derives critical geometry from
process capabilities, and checks the exported part against the manufacturing plan.

## Use the bundle

Clone this repository, or copy the five skill directories from `.agents/skills/`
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

To make DFM a required step for custom mechanical parts, direct your agent in
your project instructions to apply the coordinator before proposing geometry and
verify the fabrication export against the process plan.

The [v0.5.0 bundle lock](.agents/skills/mechanical-dfm.lock.json) records the exact
skill and reference files.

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
