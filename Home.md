# SuperCam

Web control for the **QIANLI Super Cam LC-AD11** thermal camera — also sold as the
**SUNSHINE LC-AD11** and **TB-03 V2.0**. No vendor software, no Windows VM: the relay
speaks the camera's own protocol and the browser does the video decoding.

![SuperCam web GUI](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/supercam-example.jpg)

## Start here

| Page | What it covers |
|---|---|
| [Getting Started](https://github.com/flip555/qianli-supercam/wiki/Getting-Started) | Install, first run, the sign-in setup page |
| [The Interface](https://github.com/flip555/qianli-supercam/wiki/The-Interface) | The five view modes, freeze, fullscreen, shortcuts |
| [Temperature Bands](https://github.com/flip555/qianli-supercam/wiki/Temperature-Bands) | Clipping what is drawn, pinning the palette |
| [Isotherm](https://github.com/flip555/qianli-supercam/wiki/Isotherm) | Colour per temperature band, and named profiles |
| [Measuring](https://github.com/flip555/qianli-supercam/wiki/Measuring) | Points and boxes, min/avg/max, the CSV log |
| [The Chart](https://github.com/flip555/qianli-supercam/wiki/The-Chart) | Shared temperature history, windows |
| [Alarms](https://github.com/flip555/qianli-supercam/wiki/Alarms) | Thresholds with dwell times, notifications, saved clips |
| [Calibration](https://github.com/flip555/qianli-supercam/wiki/Calibration) | Aligning the feeds, and two-point thermal calibration |
| [Signing In](https://github.com/flip555/qianli-supercam/wiki/Signing-In) | Admin and guest accounts, recovery |
| [Updating](https://github.com/flip555/qianli-supercam/wiki/Updating) | The in-page updater and what it preserves |
| [Troubleshooting](https://github.com/flip555/qianli-supercam/wiki/Troubleshooting) | When the picture or the numbers look wrong |

## What it does

* Visible feed at 1080p, decoded in the browser (WebCodecs) — the server does no
  re-encoding. Browsers without it get a small MJPEG transcode instead.
* Thermal at 160×120, 16-bit, with rainbow / ironbow / white-hot / black-hot palettes
  and an isotherm mode.
* Two independent temperature bands, temperature labels, a rolling chart, and region
  measurement with CSV logging.
* Alarms with dwell times that notify Discord, Slack or Telegram and save a clip
  covering the seconds before the trigger.
* Wipe, PiP, Fusion, Thermal and Video views; alignment controls; snapshots;
  English, Spanish, French, German and Portuguese.

The source, releases and issue tracker are at
[flip555/qianli-supercam](https://github.com/flip555/qianli-supercam).
