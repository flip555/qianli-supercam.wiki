# Status and Limitations

* WebCodecs needs a **secure context** (https, or localhost) and a browser with
  `VideoDecoder` — Chrome/Edge, or Safari 16.4+. Everything else uses the MJPEG
  fallback, which costs roughly half a core while somebody is watching.
* The camera's H.264 stream carries private NAL types; those are stripped before the
  browser sees it, which is why ffmpeg tolerates the stream and a strict decoder does
  not.
* Absolute thermal temperature is `raw/100` **by default** — verify it against a known
  reference, or better, run the [[Calibration|two-point calibration]] once.
* The visible and thermal lenses have different fields of view, so the wipe needs the
  one-off alignment in [[Calibration]].
* Writing the camera's network settings works, but the unit here would not accept a
  change that moved it to a different `/24` — same-subnet changes apply normally.
  Moving subnets may need the vendor tool.
* Built and tested against **one** unit — a QIANLI Super Cam LC-AD11 on firmware
  `0181_B001_V02.01.01.11`. The same camera is sold as the SUNSHINE LC-AD11 and the
  TB-03 V2.0 and should behave identically, but those have not been tested here.
  Reports from other units and firmware revisions are very welcome.
* The camera's own control interface has no authentication (blank `root` password over
  telnet). See [[Protocol]].
* Re-analysis of a stored snapshot renders from its raw 16-bit frame with the current
  palette, bands and isotherm, and measures the present regions against it. It composes the
  stored video still with the re-rendered frame (older snapshots fall back to the composed
  picture) and freezes the live polls while open.
* ΔT works against a stored reference frame (Thermal → Reference frame) as well as
  region against region. The reference is a single frame rather than an average; the difference span is
  selectable (±1 to ±20 °C, default ±5).
* The temperature chart holds an hour in memory, so a relay restart starts it again.
  Clips (see [[Alarms]]) are the persistent record.
