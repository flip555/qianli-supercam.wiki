# Measuring

**Measure** → `Point`, `Box` or `Polygon`, then draw on the thermal image.

* **Point** — click once; reads one pixel
* **Box** — click and drag; reads everything inside
* **Polygon** — click each vertex, then either click the **first point again** or press
  `Enter` to close the shape. `Esc` cancels. Anything inside is measured, so an odd
  shaped component can be covered without its neighbours

Each region gets a row with live **min / average / max** and can carry **its own alarm** — up to 32 regions, each with a separate threshold, direction and dwell (see [[Alarms]]).

Mark one region as the **reference** (the radio) and every other row gains a **delta**
against its average — handy for "this component is 4.5 °C above ambient".

`×` removes a region. Regions are stored on the relay (in thermal pixel coordinates), so
they survive restarts and are shared by every viewer.

## The CSV log

**CSV** downloads the log the relay keeps: one row per region per second.

```
time,region,name,kind,min_c,max_c,avg_c,delta_c
2026-10-17 12:18:30,b1,block,rect,38.4,41.2,39.6,4.5
```

The file rotates at 10 MB (`regions.csv.1`), and **Clear log** empties it.

Measurements feed [[Alarms]] — a rule can watch a region instead of the whole frame.

## Reference frame (ΔT)

**Thermal → Reference frame.** Put a known-good board in view and press **Set
reference**: the relay captures that frame.

* **ΔT view** swaps the thermal image for a signed difference — **blue** colder than the
  reference, **white** the same, **red** hotter, with the span set below
* The readout shows ΔT max / average / min instead of absolute temperatures
* Each measured region gains a **ΔT** figure beside its absolute values

The classic use: power the board from cold, take the reference at idle, then watch
exactly which parts heat and by how much. A board whose regulator rises 2 °C over the
reference while a known-good one rises 9 °C tells you something immediately.

The reference is stored on the relay (`reference.raw`, `reference.json`) so it survives
restarts; **Clear** removes it. Snapshots record which reference was in use, so a report
can be reproduced later.

Limits: the reference is a **single frame** rather than an average, and the difference
span is selectable (±1 to ±20 °C).

### Reading the delta image

Set the **span** to suit the question: **±1 °C** shows the first degree of heating (and
sensor noise), **±5 °C** is a sensible default for a board, **±20 °C** for something
violent. The colour bar in the corner says what the colours mean, with **white at zero**
— so an all-white image means *nothing has changed since the reference*, not that the
view is broken.

Take a reference, let the board warm for a minute, and watch the parts that are working
hardest turn red while the rest stays white.

The ΔT palette is deliberately its own. Palettes and isotherm rows describe **absolute**
temperatures; a difference needs a signed scale, so changing them does not recolour the
ΔT view.

![Reference frame controls, the ΔT view and saved references](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/reference-frame.png)

### Comparing two saved references

**Save as…** stores the current frame under a name; save as many as you like while you
work. Pick two in the compare row and press **Compare**: the panel shows ΔT between
them — min, average and max — and the thermal image switches to the difference
(B minus A). Press Compare again to return to the live view.

The typical use is two boards under the same conditions: run the known-good one, save
`good-10min`, run the suspect, save `bad-10min`, then compare. The surrounding board
cancels out and what is left is where the suspect runs hotter.
