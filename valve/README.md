# Bileaflet heart valve · Revision B

[All projects](../README.md) · [Five A3 drawings](HV01-B-Drawings.pdf) · [Motion video](../assets/valve-motion.mp4) · [Exploded animation](../assets/valve-assembly.mp4)

**Could the visible gap around the leaflets shrink without moving either pivot?** Rounding the outer edges reduced the seated midpoint gap from 0.790 to 0.350 mm. Both leaflets retained their independent 72° travel through a save, close and reopen test.

![Oblique view of the two leaflets moving from seated to open and back](../assets/valve.gif)

**Try an asymmetric pose.** [Open the 3D viewer](https://issacwalker.github.io/mechanical-portfolio/valve/explorer.html) in a WebGL 2 browser. Unlink the angles, leave one leaflet seated and move the other to 72°. Hide the housing to see the two pivot axes. [Explore the clearance study](https://issacwalker.github.io/mechanical-portfolio/valve/review.html).

## Two hinges, two independent stops

The housing locates the two pivot axes. Each hinge keeps its leaflet on its axis while a separate angle mate limits rotation. With the seated pose as zero, the upper leaflet opens to +72° and the lower to −72°. Putting the motors in a second assembly leaves the free assembly available for independent drag tests.

An early trial exposed a problem with the test itself. A scripted drag moved a leaflet to 30° despite a 10°–25° limit. Rebuilding returned it to 15°. Four releases by hand held at the intended stops. From then on, the checks compared the actual angles of **both** leaflets at release and after rebuilding, then repeated the test after reopening.

## Finding the gap that could change

![Sections through the pin tip and the seated outer edge, with added material highlighted](sections.jpg)

Three distances matter here. The pin tip sits just **0.02028 mm** from the housing. The two seated leaflets have a **0.21804 mm** seam. The visible opening at the outer edge was much larger. Moving the hinge to address that opening would also change the pivot geometry.

Revision B instead extends the adjacent 8.65 mm radius across a flat on each leaflet. The patch adds 0.440 mm at the midpoint and tapers to zero at the ends. The housing stays unchanged.

The corner swings **toward** the wall before moving away. At about 13.35° the revised centerline margin falls to 0.1768 mm. A hypothetical 0.173 mm seated gap predicts overlap during that swing. This is why the design review considers the whole stroke. [Compare six edge profiles](data/centerline.csv).

## Testing the result

![Seated, half-open and fully open poses](travel.jpg)

| Test | Revision B result |
| --- | --- |
| [Manual releases](data/manual.csv) | All eight stops held after rebuilding, four before and four after reopening. The stationary leaflet stayed put. |
| [Repeated motion](data/cycles.csv) | 18 complete cycles across individual and paired operation. Both limits rejected all 12 out-of-range requests in the separate stop test. |
| [Nominal clearance](data/stroke.csv) | 217 distinct angle pairs across three sweeps. The minimum sampled leaflet separation was 0.21793 mm. |
| [Motion study](data/playback.csv) | Two rotary motors reproduced 81 measured poses over 3.2 seconds, including the return to zero. |

Seven initial SOLIDWORKS interference checks and twelve additional checks near 13.35° found no overlap. The stroke table groups three sweeps by opening magnitude. It samples paired travel and each leaflet moving alone with its partner seated.

## Assembly sequence

The [exploded sequence](../assets/valve-assembly.mp4) separates the frame and cuff for visibility. They share one housing part. Animation timing is illustrative.

## Limits and next experiments

This educational CAD study measures nominal geometry and prescribed motion. It does not establish leakage, durability, manufacturability or clinical suitability. The next mechanical checks would sweep asymmetric angle combinations near the closest approach and evaluate pin, pocket and housing tolerances together. Flow and loading would require separate analysis.
