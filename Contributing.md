# Contributing

Issues and pull requests are welcome — particularly notes or captures from other units,
since this was built against a single one (firmware `0181_B001_V02.01.01.11`).

## Layout

* `docs/PROTOCOL.md` — the camera's control protocol, media framing and thermal
  encoding: enough to talk to one of these without this project. See [[Protocol]].
* `relay.py` — the whole server.
* `supercam/` — camera client, thermal decoder, discovery, settings, reboot, updater,
  auth, regions, alarms, notifications, pre-record.
* `web/index.html` — the entire GUI: one file, no build step.

## Before you believe a UI change

```bash
node tools/smoke.js web/index.html
```

It loads the page's script in a stub DOM, reports any load-time exception, and lists
controls that were never wired. Almost every broken GUI change in this project's history
would have been caught by it in a second, and two of them looked like unrelated dead
buttons.

## Cut a release

Bump `supercam/__init__.py`, push to `main`, then publish a `vX.Y.Z` tag and release.
Running copies offer it in their header.

## Keep the graceful paths

* The WebCodecs feed must fall back to MJPEG.
* A camera that cannot be found must never become a busy loop.
* The relay must survive its own restarts with settings, calibration and sessions intact.

See also [[Status and Limitations]].
