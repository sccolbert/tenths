# Projects and straightness surveys

Working design. The examples below guide experiments. The schema is open.

## Private development policy

Until Tenths publishes its first non-private version to npm, use file format
versions `0.0.X`. Bump X when the format changes. Read only the current
version, including for IndexedDB drafts. Report a mismatch and leave the
data untouched. No backward compatibility, migrations or legacy fixtures.
Revisit compatibility before public release. A format version applies to
the whole document. Layout and calibration revisions track physical history
within a project independently of format changes.

## What are we comparing?

Suppose we run a level out and back along a rail, then repeat with a second
instrument before touching any screws. We want three answers.

- Do the two passes agree at each placement?
- Do the instruments recover the same profile over the same contacts?
- What changed after adjustment?

A **project** follows one physical object throughout its life. A **part**
identifies a component within it. A survey belongs to the project and can
cover any subset of parts. A bridge reading between two rails belongs to
one survey and references one station on each rail. Each rail's history
can show that survey without duplicating the reading.

A **survey** captures one physical state. Start another after adjustment,
grouting or cure, or on a later inspection. Record interventions as dated
events even if nobody takes readings that day. Include mechanical changes,
controller compensation revisions and whether compensation was active
during a test. Record relevant conditions such as temperature and load.

A **run** is one pass with one instrument, contact setup and zero setting.
A new zero starts a new run. Runs can share a calibration when justified.
Fit each run separately where coverage permits. Pair reversals by placement
across runs. Combine runs explicitly so a joint fit does not hide disagreement.

## Component kinds and workflows

Keep flat collections linked by stable IDs. Each part has a concrete kind.
Use the kind to offer appropriate setups, prompts, validation and views.
Start with a linear rail. The other rows are examples to test the design
against as real workflows emerge.

| Part kind | What the operator chooses | Useful view |
| --- | --- | --- |
| `linear-rail` | Top face, side face or carriage path, direction and station spacing | Longitudinal profile with the measured path and direction labeled |
| `planar-surface` | Working area, grid and traverse pattern | Coverage diagram and height map |
| `box-way` | Bearing or guiding face and measurement direction | Profiles keyed to a cross-section |
| `vee-way` | Flank or a fixture riding both flanks | Cross-section showing contacts alongside the traverse |
| `spindle` | Radial or axial indicator setup, probe location and angular positions | Reading versus angle |

Keep three questions separate. Which component is installed? What did the
instrument actually contact or follow? What quantity did the setup measure?
For the first rail workflow, record the path and direction on the layout
or setup. A level on a carriage and a level resting directly on the rail
can share station labels while measuring different paths. Keep them distinct
when fitting or comparing. Introduce a separate feature record only when a
workflow needs to refer to it independently.

One workflow can use multiple parts. Select two linear rails for a paired
survey, assign left and right roles there and show bridge readings between
them. Reuse the same rail IDs for individual profiles. The measurement
method determines the equations. A spindle indicator sweep need not pass
through the straightness solver.

## Comparing across time

Keep stable part and station IDs. A replacement rail gets a new part ID
even if it occupies the same mounting position. Preserve old layouts and
calibrations by ID. Surveys pin their layout revision and runs pin their
setup. Recalibration must never silently change past results.

A saved comparison identifies the input survey revisions, station matches,
coordinate registration, datum, reference choice and analysis method version.
Flag changed inputs and let the operator explicitly update a comparison.
Preserve issued results separately if the exact historical report matters.

For example, if one end of a straight rail drops 50 µm while the other stays
fixed, independent endpoint detrending shows zero departure on both dates.
Compare calibrated tilt as well as shape. A uniform drop of both ends is
invisible to inclination alone. Measuring absolute settlement requires a
stable external height reference. Independent rail profiles also need a
shared constraint to establish their relative height.

## Software boundaries

Use strict TypeScript in both workspaces.

- `apps/web` owns the static browser application, manual entry, plots,
  display units, file access and eventually device connections. React and
  Vite are reasonable starting choices.
- `packages/metrology` owns survey validation, unit conversions, observation
  equations, connectivity, fitting and reference lines. Give it plain data
  and return results with stable IDs. Use double precision internally.
  Keep browser APIs and React out of the package.
- Start with a deterministic fixture generator alongside the core tests,
  reusable by the app. Keep simulated truth separate from observations.
  Generate observations from known heights independently of the inverse
  solver. Use Vitest for the first acceptance cases.

Manual entry, simulation, file replay and eventually decoded device samples
all produce the same observation records. Defer a transport package until
there is a real capture to replay.

Serve a self-hostable static SPA on Cloudflare. Bundle runtime dependencies
and plan for offline use through a service worker. Project operations require
no account, server API or data upload. Leave telemetry off by default.
Keep storage in the app and format validation independent of browser APIs.

## Proposed saved data

Start with one self-contained JSON file per project (`.tenths`). Use ID references within the file. No required sidecar files,
browser keys or remote URLs. Reopening a file in an empty browser profile
must recover the complete project.

Use IndexedDB for working copies and crash recovery. Track the current
revision and last file save or download separately. Indicate unsaved file
changes, report failed autosaves and offer recovery before replacing a
newer draft. Use Chromium’s File System Access API for Open, Save and Save
As. Preserve unsaved work if the picker is canceled or permission is denied.
Keep IndexedDB behind a small storage interface. Start with one snapshot
per project and test recovery, failed writes and competing tabs.

If large raw captures or documents become common, consider a ZIP-based
project with a JSON manifest and embedded attachments.
Test round trips with representative capture sizes before
committing to a container.

| Record | What to preserve |
| --- | --- |
| Project | Format version, ID, revision, name and flat collections linked by ID |
| Part | ID, kind, name, kind-specific details, optional parent part ID, installation and retirement history |
| Survey | ID, revision, physical state, date, conditions, notes, layout revision ID and participating part IDs with roles |
| Station (rail) | Stable ID, part ID, path and horizontal location in metres. Start with longitudinal x. Reserve transverse y for measured layouts. |
| Setup | Instrument identity, sensitive axis, contact description, measurement model, span definition, scale and calibration snapshot |
| Run | ID, survey ID, setup ID, source, traversal direction, zero setting and optional shared bias group |
| Observation | ID, run ID, acquisition order, optional time, ordered station IDs, axis orientation, signed raw value and unit, optional standard uncertainty, reversal pair ID and evidence reference |
| Revision | Superseded observation ID, replacement or exclusion, reason and order |
| Analysis settings | Selected runs, exclusions, datum station, bias treatment, weighting and reference line |

A run with fixed orientation may supply a default for its observations.
Keep original manual text including sign and trailing zeros. Store scale per
division with its unit for a graduated vial. A future digital sample can
reference a retained frame and decoder version. A zero operation that changes
the displayed reading belongs in the acquisition record. A correction applied
later belongs in the analysis. Keep corrections and exclusions reversible.
Recompute heights, residuals and plot series on load. Reject unsupported
versions, dangling IDs, ambiguous units and conflicting revisions.

## A reading has three directions

1. Order the two stations from A to B by layout convention, usually increasing x.
2. Record whether the positive sensing axis points toward B (+1) or A (−1).
3. Record the order in which the operator visited placements.

Only the second changes the sign of the instrument response for a fixed pair.
For example, assume a vial reads 0.001 in/ft per division and has a stable
+1 division offset.

| Placement on the same A–B contacts | Axis | Raw divisions |
| --- | ---: | ---: |
| Outbound | +1 | +3 |
| Return without turning | +1 | +3 |
| Turned end for end | −1 | −1 |

The paired readings give (+3 − (−1))/2 = +2 divisions of slope and
(+3 + (−1))/2 = +1 division of bias. Over 240 mm horizontal separation
the rise is 240 × 0.002 / 12 mm = **40 µm**. Pair readings only if they
share the same effective contacts and stable zero. Preserve both originals.
Never count a derived pair and its two inputs as independent evidence.

## From observations to constraints

For an ideal two-contact setup let h = z[B] − z[A]. Apply the calibration
in its native quantity and orient the corrected reading toward B.

| Known geometry | Corrected reading | Constraint |
| --- | --- | --- |
| Horizontal separation L from layout | Angle θ | h = L tan θ |
| Horizontal separation L from layout | Dimensionless slope s | h = L s |
| Physical contact span D along the inclined base | Angle θ | h = D sin θ |

For a physical span and slope use θ = atan(s). Distinguish nominal indexing
pitch from contact spacing. Record which distance is authoritative and
check the other for consistency within setup tolerance. A carriage on two
bearing blocks may average the running path. Label a two-point interpretation
of that setup as approximate. Check it against independent displacement
measurements before interpreting it as rail surface geometry.

Keep the raw observation separate from its derived height constraint. This
leaves room for a comparator with an external reference or an optical reading
with a different calibration. Neither needs a fictitious level span.

## Reconstruction and reporting

- Build a graph from the selected, usable constraints, including isolated
  stations. Report components and missing links before fitting. With 60 mm
  indexing and 240 mm spacing, every edge preserves index modulo four.
  On stations 0 through 7, adding edges 0–3, 1–4 and 2–5 from a 180 mm
  setup connects all four chains. Recheck after exclusions. Never draw a
  continuous profile across independently floating components.
- For a connected graph fix one station height to zero. Minimize the sum of
  weighted squared errors in height differences. Report signed edge residuals
  as fitted minus observed rise. A simple chain fits every edge exactly,
  even a bad one. Show the number of independent loops (edges − stations + 1
  for a connected graph) alongside residuals.
- Start with equal height weights. Offer inverse variance weights when all
  included constraints have usable independent standard uncertainties.
  For fixed L, angular uncertainty in radians gives approximately
  σh = L sec²(θ) σθ. For fixed D use σh = D |cos θ| σθ.
  Treat shared zero errors separately. Instrument resolution alone supplies
  no standard uncertainty.
- First support known corrections, matched reversals and an explicit
  uncorrected mode. In the latter, report apparent tilt with a warning.
  A single forward pass cannot separate constant slope bias from rail tilt.
  Defer joint bias estimation until there is a check for identifiability.
- Show reconstructed heights and signed slope separately from departures
  from an endpoint or least-squares line. Use actual x coordinates and equal
  station weights for that line. Switching lines must leave the fit and edge
  residuals unchanged. Report peak-to-valley departure with the reference
  named. Minimum-zone straightness is a separate calculation.

## First acceptance cases

Verify the reversal example above, a constant slope, an exact synthetic bow
recovered up to translation, irregular spacing, both span conventions, the
four-chain layout and its repair. For two equally weighted rises of 40 and
44 µm on the same pair expect 42 µm and residuals +2 and −2 µm. Edit one
reading, reopen the file and check both the original evidence and the new
fit. Repeat with another display unit and reference line.
