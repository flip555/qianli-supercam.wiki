# Isotherm

A palette that paints a **colour per temperature band**, like the vendor software.

Choose **isotherm** in the **Palette** list. The thermal is then drawn in flat bands and
the isotherm controls appear:

## Rows

Each row is `lower ~ upper` with its own colour.

* **Add band** appends a row that continues from the previous one
* **×** removes a row
* Anything outside the rows is drawn **white**

## Profiles

A profile is a saved row list.

| Profile | What it is |
|---|---|
| `pcba 25-60` | Seven contiguous 5 °C bands, blue → red |
| `fine 1C` | Ten 1 °C bands for detail work |

`Save as…` names the current rows; `Delete` removes your own (built-ins are protected).
Selecting a profile restores its rows immediately.

Because a profile can pin the colours to fixed temperatures, it is the right tool for
comparing the same scene over hours — the colours mean the same thing every time.

See also [Temperature Bands](https://github.com/flip555/qianli-supercam/wiki/Temperature-Bands).
