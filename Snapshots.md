# Snapshots

**Capture → Snapshot** — or the camera button on the image itself, which works in
fullscreen — saves what is actually on screen: the current mode, split, fusion intensity,
alignment, temperature labels and the readout. Not one raw feed.

Each snapshot stores four things:

| File | Contents |
|---|---|
| `<stamp>.jpg` | The composed view as you saw it |
| `<stamp>-video.jpg` | The visible layer on its own |
| `<stamp>.raw` | The raw 16-bit thermal frame |
| `<stamp>.json` | Statistics, palette, both bands, isotherm, scale/offset, regions |

## The gallery

**Capture** lists one row per snapshot — thumbnail, name, size — with:

* **Re-analyse** — open the stored frame (below)
* **×** — delete it after a confirmation; picture, video still, raw frame and metadata all go together
* **Download** — the four files above as a single zip

## Re-analysing a stored frame

**Re-analyse** returns to that frame. It is not a live view: the video still and the
re-rendered raw frame are composed into **one image** using the mode you have selected, so
Wipe, PiP, Fusion, Thermal and Video all behave as they do live.

* The image is rendered from the snapshot's own scale and offset, so its temperatures stay
  true to the moment it was taken
* Your **current palette, bands and isotherm** re-render the raw frame — change them and the
  still follows
* Everything numeric is frozen on the snapshot: the readout, the peaks on the shapes, the
  hot/cold markers and the region rows. The live polls are suspended until you leave
* **Split**, **mode** and **fusion** changes rebuild the composite; **Refresh** forces it
* The **Back to live** pill (top right) returns to the camera and restarts the browser
  decoder

A compose that fails says so with a toast instead of leaving the previous frame in place.
Snapshots taken before video stills existed fall back to the composed picture.
