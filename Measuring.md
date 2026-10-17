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
