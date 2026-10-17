# Temperature Bands

Two independent bands under **Thermal**, because they answer different questions.

## Show

A **clip window**. Anything outside it is drawn **white**, so you can ignore a 25 °C
room and watch only what is above 35 °C. With nothing set, everything is shown.

## Colours

What the palette **spans**.

* Leave it empty and the colours spread across whatever survives the clip, so they
  always use their full range over what you are looking at.
* Set both ends and the whole palette maps onto that slice — useful for comparing the
  same scene at different times, or for a narrow range on a board.

## Controls

Each band has a **dual-thumb slider**, **number boxes** for exact values, and `Auto` to
clear it. Values are in °C, and the relay remembers both across restarts.

## A hint about the sliders

The sliders span the sensor's whole range (−10 … 150 °C), so dragging a thumb only
changes the picture when it crosses the scene's own range. If a drag seems to do
nothing, type the value instead — or set both ends deliberately.

Next: [Isotherm](https://github.com/flip555/qianli-supercam/wiki/Isotherm) for colour-per-band, or [Measuring](https://github.com/flip555/qianli-supercam/wiki/Measuring) to measure inside a band.
