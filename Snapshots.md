# Snapshots

**Capture → Snapshot** saves what is actually on screen:

![The snapshot gallery](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/snapshots.png) the current view mode, split,
fusion intensity, alignment, temperature labels and the readout — not one raw feed.

It does two things at once:

1. **Downloads** a JPEG to your machine (`supercam-<mode>.jpg`)
2. **Stores** it on the relay, where it appears in the gallery under Capture

## What each stored snapshot contains

| File | Contents |
|---|---|
| `<stamp>.jpg` | The composed view as you saw it |
| `<stamp>.raw` | The **raw 16-bit thermal frame** at that moment |
| `<stamp>.json` | Metadata: stats, palette, both temperature bands, isotherm profile, scale/offset, who took it |

The gallery shows a thumbnail per snapshot, a size, whether a raw frame was captured,
and a **Download** button that gives you all three files in one zip.

### As a report

A stored snapshot is a self-contained record of a measurement session: the composed
picture with its labels and readout, the raw frame, and a metadata file carrying the
statistics, palette, both bands, calibration and **every region drawn, with its measured
value**. That zip is what you attach to a fault report or a job card.

**Why the raw frame matters:** the JPEG is a picture, but the `.raw` is the measurement.
It can be re-paletted, re-banded and re-measured later with the original data intact —
which is the groundwork for comparing a good board against a faulty one.

Snapshots live in `snapshots/` beside the rest of the state and are preserved by
[[Updating|updates]]. Note that the *re-analysis* interface — opening a stored raw frame
inside the GUI — is not built yet; today the raw file is there for tooling.

## Re-analysing a stored frame

Press **Open** on a snapshot to go back to it. The thermal view shows that stored frame
re-rendered — with its own recorded scale and offset, but **your current palette, bands
and isotherm** — and a green RE-ANALYSIS badge makes it unmistakable.

While it is open:

* the readout shows the statistics recorded at the time
* your current regions are **measured against the stored frame**, not the live one
* changing the palette or bands re-renders the stored frame, so an old capture can be
  viewed under a different colour scheme
* **Refresh** re-renders, **Back to live** returns to the camera

That is the point of keeping the raw frame: the picture was a view, the `.raw` is the
measurement.
