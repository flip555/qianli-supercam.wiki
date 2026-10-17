# Protocol

The camera is not HTTP. It speaks a small binary protocol over raw TCP:

* **TCP 3001** — control. A probe gets the camera's configuration back, including its
  name (`Neptune` on ours), address, mask, gateway, DNS and firmware revision.
* **TCP 3000** — media. The visible feed is H.264; the thermal channel is a separate
  stream of frames carrying a 16-bit payload (120×160) plus timestamps.

Two details that surprise people:

* The H.264 stream contains **private NAL types** and puts SPS/PPS *after* the previous
  slice. ffmpeg tolerates that; a strict decoder does not, which is why the relay strips
  and reorders before handing frames to the browser.
* A raw connection **starts mid-NAL**, so the first bytes are discarded until a start
  code is found.

The full write-up, including the thermal payload layout and the encode parameters, is in
the repository: **[docs/PROTOCOL.md](https://github.com/flip555/qianli-supercam/blob/main/docs/PROTOCOL.md)**.

The camera's own control interface has **no authentication** (a blank `root` password
over telnet). Treat the camera, and the relay, as trusted-LAN only — or put
[[Signing In|a sign-in]] in front of the relay and keep it off the internet.
