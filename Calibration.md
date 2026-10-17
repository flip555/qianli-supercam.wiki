# Calibration

Two different things share the name; they are unrelated.

## Aligning the feeds (Align)

The thermal never moves; the visible feed is moved onto it.

* **Nudge pad** — 0.5 % a press
* **Rotate**, **Flip H**, **Flip V**
* **Video scale**, **X**, **Y** sliders
* `Reset to saved` returns to the stored alignment; `Centre` is the hard 1×/0/0 reset

`Wipe` is the easiest mode to align in: drag the bar to the middle and line the two
images up. Alignment is stored server-side and shared with every viewer, and snapshots
include it.

![Aligning the visible feed onto the thermal](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/align.png)

## Two-point thermal calibration

If the readings are offset — or plainly wrong — recalibrate against two references.

1. Put something of known temperature in view and measure it with a
   [point or box](https://github.com/flip555/qianli-supercam/wiki/Measuring)
2. **Thermal → Two-point calibration**: pick that region, type its **true temperature**,
   `Add point`
3. Repeat with a second reference **well away** from the first — the wider the span, the
   better the slope. A 5 °C gap gives a weak fit
4. `Apply`

The panel shows the resulting **scale** and **offset**, applied to every reading, region,
alarm, chart sample and CSV row. `Factory` restores `THERMAL_SCALE` / `THERMAL_OFFSET`.

![Two-point calibration with its measured points](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/two-point-calibration.png)

Values live in `thermal_cal.json`, preserved across updates. Fits that would be
implausible, and points too close together, are rejected rather than stored.
