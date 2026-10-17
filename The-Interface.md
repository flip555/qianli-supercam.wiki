# The Interface

The image fills the page; the controls live in a side panel of collapsible sections
(**View**, **Thermal**, **Measure**, **Chart**, **Alarm**, **Align**, **Capture**).
Controls that cannot affect the current view are hidden.

## View modes

| Mode | What you see |
|---|---|
| **Wipe** | Video with a draggable bar revealing the thermal — best for aligning the feeds |
| **PiP** | Video with the thermal in a corner inset (three sizes) |
| **Fusion** | Thermal blended over the video at an adjustable intensity |
| **Thermal** | Thermal full-frame, with temperature labels |
| **Video** | Visible feed only |

The **split** slider moves the wipe bar; the **fusion** slider sets the blend. That
intensity applies wherever the thermal sits over the video, so it works in Wipe and PiP
as well. The mode, split and intensity are remembered per browser.

## Fullscreen and freeze

* **Fullscreen** (or `F`) — the image fills the screen; the chart and layout re-flow
* **Freeze** (or `Space`) — pins the picture, stops the readout, chart and decoder, and
  shows a blue **FROZEN** badge. Use it when reading a board so the numbers stop moving
  under you. Press again to resume.

## Keyboard shortcuts

| Key | Does |
|---|---|
| `Space` | Freeze / unfreeze |
| `F` | Fullscreen |
| `S` | Snapshot |
| `1`–`5` | Wipe, PiP, Fusion, Thermal, Video |
| `Esc` | Cancel drawing / leave fullscreen |

Shortcuts are ignored while typing in a field.

## The header and footer

The header shows the connection dot (live / connected but no frames / searching), the
running version — which becomes an update link when a newer release exists — and a badge
saying whether this browser is decoding the video itself (`codec`) or the relay is
transcoding it (`mjpeg`). The footer shows the account and the language picker.

## Units

The footer's **°C / °F** button switches every temperature on screen — the readout, the
chart axis, the region rows and the labels drawn on the image. Settings (bands, thresholds,
calibration) stay in °C, because those are values you configure rather than read.

## Remembered per browser

The view mode, split, fusion, wipe side, language, unit, which panels are open, and the
channel buttons all come back as you left them.
