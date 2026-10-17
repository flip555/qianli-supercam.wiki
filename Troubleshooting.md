# Troubleshooting

## The badge says `mjpeg`, not `codec`

WebCodecs needs a **secure context**. Open the page over **https** (or on
`localhost`); a plain `http://<ip>` always falls back to the server-side MJPEG
transcode. The fallback works, but it costs the server about half a core while you watch.

## The picture is not moving

Check the **FROZEN** badge. Press `Space` (or the Freeze button) to resume. If it is not
frozen, look at the header dot: searching means the camera is not reachable, and
"connected but no frames" means the stream is up but the encoder has stalled.

## The readings look wrong

* A constant offset, or a slope that drifts with temperature → [two-point calibration](https://github.com/flip555/qianli-supercam/wiki/Calibration)
* Both min and max reading like a band edge → check whether an
  [Isotherm](https://github.com/flip555/qianli-supercam/wiki/Isotherm) profile is pinning the colours
* Everything reading high by a similar amount → check whether a hot object (a mini PC,
  a PSU) is in the corner of the frame

## It asked me to sign in again

It should not, now that sessions are signed cookies. If it happens, note whether the
relay restarted at that moment (an update does) and tell the maintainer.

## Locked out

```bash
cd /opt/supercam-relay && python -m supercam.auth --reset
```

Then reload the page and set a new password. See [Signing In](https://github.com/flip555/qianli-supercam/wiki/Signing-In).

## The camera keeps stalling

The relay's watchdog reconnects the camera session when the video pipeline wedges, and
only restarts the process as a last resort. If you see repeated "pipeline stuck" lines,
the camera's encoder is struggling — power-cycle it, and check the network path
(the camera is happiest on a short, stable link).

## Where the state lives

Everything is beside the relay unless overridden: `auth.json`, `calibration.json`,
`thermal_cal.json`, `palette.txt`, `trange.json`, `isotherm.json`, `regions.json`,
`regions.csv`, `alarms.json`, `notifications.json`, `alarms.log`, `prerecord.json` and
`captures/`.

## It fell back to the slow stream and stayed there

Older builds gave up after a handful of quick retries, so a relay restart — or a proxy
**502** while the tunnel waited for the origin — could strand a tab on MJPEG until it was
reloaded.

It now retries the fast path with a **doubling delay up to 30 seconds**, with no hard cap,
and resets as soon as frames flow. A hidden tab does not spend its attempts while it is
not being looked at. If a tab is still stuck after that, it is running an older page:
reload once.