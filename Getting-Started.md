# Getting Started

## What you need

* A Linux host that can reach the camera on the LAN (it can be the same machine as
  anything else — the relay is small)
* Python 3.10+ with `venv`, and `ffmpeg` on the PATH (only used for the MJPEG fallback)
* The camera powered up on the network

## Install and run

```bash
git clone https://github.com/flip555/qianli-supercam.git
cd qianli-supercam
python3 -m venv /root/scvenv
/root/scvenv/bin/pip install -r requirements.txt
/root/scvenv/bin/python relay.py
```

Open `http://<host>:8099`. If the camera is not found automatically, set
`CAMERA_HOST=<ip>`; discovery scans the local /24 and then a few neighbours, which takes
a while on a big network.

For a service that restarts itself, use the bundled `svc.sh` (`start` / `stop` /
`status`) and put a fixed camera in `camera.host` beside it so restarts do not rescan.

## First run: set a password

A fresh install serves a **setup page** and nothing else until an account exists. Pick a
username and a password (8+ characters) — that also signs you in. See [Signing In](https://github.com/flip555/qianli-supercam/wiki/Signing-In)
for the guest account and what to do if you lose it.

## Useful settings

| Variable | Default | Meaning |
|---|---|---|
| `CAMERA_HOST` | `auto` | Camera IP; `auto` discovers on the LAN |
| `PORT` | `8099` | HTTP port |
| `THERMAL_SCALE` / `THERMAL_OFFSET` | `0.01` / `0.0` | Factory raw→°C conversion |
| `CALIBRATION_PATH` | beside the code | Where alignment and state files live |

The thermal conversion can be corrected without touching these — see [Calibration](https://github.com/flip555/qianli-supercam/wiki/Calibration).

## Next

[The Interface](https://github.com/flip555/qianli-supercam/wiki/The-Interface) → [Temperature Bands](https://github.com/flip555/qianli-supercam/wiki/Temperature-Bands) → [Measuring](https://github.com/flip555/qianli-supercam/wiki/Measuring) → [Alarms](https://github.com/flip555/qianli-supercam/wiki/Alarms).
