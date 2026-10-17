# Finding Cameras

By default the relay discovers cameras rather than needing an address.

```bash
python -m supercam.discover                      # local /24s
python -m supercam.discover --cidr 192.168.1.0/24 --json
```

Cameras listen on **TCP 3001** (control) and **3000** (media); each answers the probe
with its own name, which is how the relay identifies it.

## Pinning an address

Set `CAMERA_HOST=192.168.1.85` and discovery is skipped — much faster starts, and the
right choice for a service. The deployment's `camera.host` file does the same for
`svc.sh`. See [[Configuration]].

If you know the range but not the address, set `CAMERA_CIDRS` instead and let the probe
sweep it.

![The camera's own network settings, read and written over its control port](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/camera-settings.png)

## If nothing is found

* The camera is on a different subnet from the relay — set `CAMERA_HOST` explicitly
* A bridged Docker network hides the LAN — use `network_mode: host` (see
  [[Configuration]])
* The unit is factory-fresh on `192.168.1.x` — the fallback sweep looks there
* Power-cycle the camera: it is happiest on a short, stable link, and its own H.264
  encoder can wedge (see [[Troubleshooting]])

Discovery backs off politely when nothing answers; it never becomes a busy loop.
