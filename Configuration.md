# Configuration

Everything is set through environment variables; there is no config file to learn.

| Variable | Default | Purpose |
|---|---|---|
| `CAMERA_HOST` | `auto` | `auto` discovers on the LAN; or pin an address such as `192.168.1.85` |
| `CAMERA_CIDRS` | *(local /24s)* | Comma-separated ranges to sweep, e.g. `192.168.1.0/24` |
| `CAMERA_FALLBACK_CIDR` / `CAMERA_FALLBACK_IPS` | `192.168.1.0/24` / a few common addresses | Where a factory-fresh camera is looked for |
| `PORT` | `8099` | Web GUI port |
| `PALETTE` | `rainbow` | Default palette (`rainbow`, `ironbow`, `whitehot`, `blackhot`) |
| `VIDEO_WIDTH` / `VIDEO_FPS` | `960` / `10` | Size and rate of the MJPEG fallback encode |
| `THERMAL_SCALE` / `THERMAL_OFFSET` | `0.01` / `0.0` | Factory raw→°C conversion (see [[Calibration]] for correcting it per camera) |
| `CALIBRATION_PATH` | `./calibration.json` | Where the image calibration and other state live |
| `SUPERCAM_REPO` | `flip555/qianli-supercam` | Repository the updater reads releases from |

## Networking

The bundled `docker-compose.yml` uses `network_mode: host` so discovery can sweep your
LAN and reach the camera. A bridged-network example is included in the same file if you
would rather set `CAMERA_HOST` explicitly.

## Running as a service

`svc.sh` (in the deployment directory) takes `start`, `stop` and `status`, and keeps the
relay alive under a supervisor — if the process exits, it comes back in three seconds.

Give it a fixed camera and it will not rescan on every restart:

```bash
echo 192.168.1.85 > camera.host
./svc.sh start
```

## Where the state lives

Beside the relay, unless `CALIBRATION_PATH` moves it:

| File | Holds |
|---|---|
| `auth.json` | Account, password hash, cookie-signing secret (mode 0600) |
| `calibration.json` | Visible/thermal alignment |
| `thermal_cal.json` | Two-point temperature calibration |
| `palette.txt`, `trange.json`, `isotherm.json` | Palette, bands, isotherm profiles |
| `regions.json`, `regions.csv` | Measurement regions and their log |
| `alarms.json`, `notifications.json`, `alarms.log` | Alarm rules, channel credentials, firing log |
| `prerecord.json`, `captures/` | Clip settings and saved clips |

All of these are preserved by [[Updating|updates]].

Next: [[Finding Cameras]].
