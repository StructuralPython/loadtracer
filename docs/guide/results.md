# Results

After {meth}`~loadtracer.load_tracer.LoadTracer.execute_analyses`, the
results are stored on the `LoadTracer`, keyed by member tag.

| Attribute | Contents |
|---|---|
| `lt.reactions[tag]` | The forces on each support (see below) |
| `lt.models[tag]` | The serialized analysis model of each member (a frame model for a beam) |
| `lt.expanded_pm[tag]` | The papermodel of each member with every load expanded into load case components (`"expanded"`) |
| `lt.issues[tag]` | Input that was corrected so that the rundown could continue |
| `lt.errors[tag]` | Members that could not be analysed (with `on_error="collect"`) |
| `lt.ignored_reactions[tag]` | Transfer loads whose source reactions were missing (with `missing_reactions="ignore"`) |
| `lt.load_cases_used` | Every load case in the occupancies, sorted |

## Reactions

Reactions are keyed by **support index**, then by direction, then by load case:

```python
{support_index: {direction: {load_case: value}}}
```

The support index is the position of the support along the member, which is
the order that papermodels uses for `transfer_reaction_index`. Every support is
listed, even when its reactions are zero, so the indexes always line up.

| Member | Directions | Values |
|---|---|---|
| Frame | `FX`, `FY`, `FZ`, `MX`, `MY`, `MZ` | floats |
| Column | the directions it is loaded in (e.g. `FY`) | floats |
| Wall | the directions it is loaded in | lists of distributed loads along the wall (one support, index `0`) |

A wall's reaction is a list of loads like:

```python
{"start_magnitude": -120.0, "end_magnitude": -120.0, "start_loc": 0.0,
 "end_loc": 8.5, "case": "D", "dir": "FY"}
```

A member that carries no load has empty reactions (`{0: {}, 1: {}}`), and
contributes no load to the members below it.

## Files

With `execute_analyses(artifacts_dir=...)`, loadtracer writes:

- `models.json`: {meth}`~loadtracer.load_tracer.LoadTracer.export_models`,
  every member's model
- `reaction_forces.json`: `lt.reactions`

In `models.json`, each horizontal member is a
[beamz9000](https://beamz9000.structuralpython.com) beam built from its
expanded papermodel (`lt.expanded_pm`), like
{meth}`~loadtracer.load_tracer.LoadTracer.to_beamz` gives, in loadtracer's
units. Each load is labelled with where it comes from and its magnitude: the
member above that transfers it, or its occupancy:

```text
"FB0.1": {
  "spans": [3.407, 21.615],
  "supports": ["free", "pin", "roller"],
  "loads": [
    {"dist": {"x1": 0.243, "x2": 25.022, "case": "D", "w": 14.0588, "label": "J0.0: 14.059"}},
    {"dist": {"x1": 0.11, "x2": 23.158, "case": "D", "w": 14.5513, "label": "J0.1: 14.551"}},
    ...
  ]
}
```

so a beam can be drawn (with its source on every load) or analysed again
straight from the file:

```python
import json
import beamz9000 as bz

models = json.load(open("artifacts/models.json"))
bz.draw(models["FB0.1"] | {"results": ["forces", "reactions"]}, "FB0.1.svg")
```

Columns and walls are written as their analysis models (`lt.models`). The
frame models of the horizontal members (PyniteFEA, or pycba with
`frame_backend="pycba"`) stay in `lt.models`; serialize them with
pynite-tools or pycba-tools if you need them.

## Beam diagrams with beamz9000

{meth}`~loadtracer.load_tracer.LoadTracer.to_beamz` returns a traced horizontal
member as a beam in the [beamz9000](https://beamz9000.structuralpython.com)
scheme format, with its fully resolved loads: every load from occupancies and
from the members above, one load per load case, at its magnitude. Draw it as a
free-body diagram, with its shear and moment if you like:

```python
import beamz9000 as bz   # uv add "beamz9000[pycba]>=0.8"

beam = lt.to_beamz("FB3.1", results=["forces", "reactions"], node_labels="auto")
bz.draw(beam, "FB3.1.svg")
```

`bz.parse_beam(beam)` gives the validated beamz9000 `Beam`, e.g. to analyse it
with `beamz9000.analysis.analyze`. Values written with units (`length_unit="ft",
force_unit="kip"`) are read in forallpeople's "structural" environment.

- The beam is the member's analysis model: the same length, nodes and supports
  (pin, roller or fixed), so beamz9000 finds the reactions in `lt.reactions`
  (with upward reactions positive; see {ref}`the sign convention <sign-convention>`).
- A distributed joist load fitted as a polyline (see {doc}`joist-loads`) is a run
  of trapezoids; beamz9000 0.4 and later draws each run as one load.
- Gravity loads point down, in-plane point loads (`FX`) are drawn horizontal and
  moments (`MZ`) counter-clockwise positive. Components that can't be drawn on
  a beam (out-of-plane loads, in-plane distributed loads) are left out with a
  `LoadTracerWarning`.
- `length_unit` and `force_unit` (e.g. `"ft"` and `"kip"`) write the values with
  units; add a forallpeople environment to the scheme:
  `bz.parse_scheme({"_environment": "structural", "FB3.1": beam})`.
- Any other beamz9000 beam keys pass through, e.g. `e=`, `i=` or
  `load_combos=[...]`.

## Issues

`lt.issues` lists, for each member, the input that loadtracer changed in order
to keep going. For example:

- a support off the end of the member, moved onto the end
- a distributed load that extends past the member end, applied there as a point load
- a distributed load with no extents, applied over the full length
- two members that support the same part of a wall (the overlap is applied to both)

None of these stop the rundown, and the total load is kept in each case
(except the last, which counts the overlap twice). But each usually points to a
markup that should be fixed. loadtracer issues one `LoadTracerWarning` at the
end of a rundown that has issues.

## Load conservation

A useful check on any rundown: for each load case, the total occupancy load
applied to the building should equal the total of the reactions at the bottom
of the graph. The {doc}`examples <../examples/index>` all make this check.
