# Hand-cranked egg beater · E4

[All projects](../README.md) · [Explore the measurements](https://issacwalker.github.io/mechanical-portfolio/egg-beater/review.html) · [961 motion records](e4-motion.csv) · [27 clearance checks](e4-clearance.csv)

**Why does the crank need seven turns to bring both whisks back to their starting orientations?** The 60-tooth wheel drives two 14-tooth pinions from opposite sides. One turn produces 30/7 turns at each whisk, in opposite directions. After one turn the handle is back at the start, but each whisk is still 2/7 of a turn out of phase. After seven turns the whisks have made 30 complete turns each.

[![E4 CAD assembly with a side crank and two whisks below the handle](media/hero_zero.png)](media/one_turn.mp4)

[Watch one turn](media/one_turn.mp4) · [See the full seven-turn cycle](media/motion_loop.mp4) · [Watch the reversal](media/reversal.mp4) · [Compare three crank positions](media/compare_sheet.png)

The clips interpolate recorded CAD angles with illustrative timing. Only the seven-turn sequence loops in the interactive study. The grip cap travels with its pin because its free spin was unmeasured.

## Diagnosing the gear interference

In the first reconstruction both pinions overlapped the drive wheel and the frame. With the wheel held still, changing the starting angle cleared one mesh in 3 of 14 positions and the other in 4 of 14. Neither pinion cleared the frame at any of those positions. [Inspect the original 28 trials](phase-checks.csv).

[Earlier turntable](../assets/egg.gif) · This historical reconstruction holds the gear positions fixed.

The redesign kept the shaft spacing at 23 mm. The wheel uses a different tooth profile on each face to match its pinion. Each whisk now has a single solid shaft and blade assembly. A removable bridge positions the guide rods. Rivets connect the crank to the wheel and each whisk to its pinion.

[![P3 and P5 engage opposite faces of the 60-tooth wheel with the frame hidden](media/closeup_labeled.png)](media/closeup_labeled.png)

[Watch both meshes at half speed](media/gear_detail.mp4) · [View without annotations](media/closeup_clean.png) · [Identify the 21 parts](media/parts_map.png)

The frame is hidden to show the meshes. At zero, the measured CAD gaps were 1.253 µm at P3 and 1.216 µm at P5. The actual closest points are hidden by the pinions.

## Reducing guide play

The original Ø0.996 mm seats let the Ø0.950 mm guide rods move 23 µm radially, close to the 25 µm available in the whisk bore. Reducing each seat to Ø0.968 mm cut that play to **9 µm**. A separate axial stop limits nominal lift to 0.060 mm. The smaller seats would require new supports or inserts.

[![Guide section and transverse fits comparing the original seat, E4 seat and whisk bore](media/guide_section.png)](media/guide_section.png)

The schematic shortens the components and exaggerates the stop gap. Transverse clearances are enlarged 20× relative to the rod.

## Driving the revised assembly

E4 uses 21 local parts and 17 mates in SOLIDWORKS. A single angle controls the crank test. The manual configuration suppresses that angle so the crank can be dragged. The test recorded component rotations after rebuilding at each commanded angle.

| Test | Observed result |
| --- | --- |
| Forward travel | Seven crank turns produced +30 and −30 whisk turns. |
| Reversal | One turn back and one forward returned both whisks to their starting orientations. |
| Manual check | At 52.851291° of crank rotation, both output angles matched the expected ratio modulo 360°. This reading captures one endpoint. |
| Interference | All 210 component pairs cleared at each of 27 visits, including repeat positions and checks after reopening. Coincident faces were excluded. |

In the [motion records](e4-motion.csv), angles accumulate across complete turns. In the [clearance table](e4-clearance.csv), the first 19 visits follow that schedule. The final eight use a separate sequence after reopening. Compare visits 1, 9 and 17 to see why stopping after one turn would miss part of the cycle.

## Where the margin runs out

The smallest sampled whisk gap was **1.4168 mm** at 58.5° of crank rotation. The closest sampled wheel-to-pinion gap was only **1.20 µm** near 356.6625°. The units differ by a factor of 1,000.

A separate sensitivity check displaced the wheel radially at that second position. A 1.20 µm displacement cleared pinion P5. At 1.225 µm the interference routine flagged a hit without returning an intersection body, so the result remains unresolved. At 1.25 µm the solids overlapped. These values describe a particular direction and pose. They cannot set a manufacturing tolerance.

The assembly demonstrates mate-driven motion and sampled clearances. A physical build still needs checks for gear runout, guide alignment after reassembly, drag and rivet strength. Removing the crank would require sacrificing its rivet.

*This reverse-engineering study extends an earlier assembly that used Toolbox pinions. Qwen and Codex assisted with CAD revisions, test automation and review. Qwen prepared the source scenes and overview. Edu Codex produced the revised illustrations and motion clips.*
