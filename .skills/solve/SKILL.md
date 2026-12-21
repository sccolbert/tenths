---
name: solve
description: Review straightness equations, sign conventions, connectivity, observability and numerical acceptance cases.
---

# Straightness

The [working plan](../../plans/001-measurement-model.md) contains examples
and proposed tests. Check the implementation before describing behavior.

- Preserve signed raw observations. For ordered contacts A to B, positive
  corrected inclination rises toward B. Reverse the sensing axis only when
  the instrument turns. Resolve zero bias before applying orientation.
- Use horizontal separation times tangent of angle, or physical sloped span
  times sine. Inches per foot is a slope. Convert to consistent units.
- Check connectivity after exclusions. A 240 mm span sampled every 60 mm
  leaves four independent chains. A datum fixes one translation per connected
  component. It cannot establish height differences between components.
- Propagate uncertainty to height before weighting. A perfect fit on a chain
  supplies no independent check. Keep reference removal separate from fitting.
- Report apparent tilt when zero is unknown. Inclinations cannot establish
  uniform settlement. Treat ideal point contacts as an approximation for
  bearing blocks and validate against independent displacement readings.
