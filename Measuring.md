# Measuring

**Measure** → `Point` or `Box`, then click or drag on the thermal image.

* A point reads one pixel; a box reads everything inside it
* Each region gets a row with live **min / average / max**
* Mark one region as the **reference** (the radio) and every other row gains a
  **delta** against its average — handy for "this component is 4.5 °C above ambient"
* `×` removes a region; `Esc` cancels a half-drawn box

Regions are stored on the relay (in thermal pixel coordinates), so they survive
restarts and are shared by every viewer.

## The CSV log

**CSV** downloads the log the relay keeps: one row per region per second.

```
time,region,name,kind,min_c,max_c,avg_c,delta_c
2026-10-17 12:18:30,b1,block,rect,38.4,41.2,39.6,4.5
```

The file rotates at 10 MB (`regions.csv.1`), and **Clear log** empties it.

Measurements feed [Alarms](https://github.com/flip555/qianli-supercam/wiki/Alarms) — a rule can watch a region instead of the whole frame.
