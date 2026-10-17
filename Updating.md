# Updating

The header shows the running version. When a newer **release** exists it becomes a link;
clicking it downloads and installs the release in place and restarts the relay.

## What an update preserves

Your account (`auth.json`), calibration and alignment, thermal calibration, palette,
bands, regions, alarms, notification credentials, clips and the service script.

The previous deployment is kept aside as a backup directory, so a bad update can be
rolled back by hand.

## What a restart means for viewers

* Sessions survive — they are signed cookies, not server-side state
* The temperature chart starts again (it is an hour in memory)
* Saved clips, regions and settings are untouched
* Streams reconnect on their own within a few seconds

## Updating by hand

```bash
cd /opt/supercam-relay
./svc.sh stop
# replace the files with the release contents, keeping auth.json, *.json, captures/, svc.sh
./svc.sh start
```

See also [Troubleshooting](https://github.com/flip555/qianli-supercam/wiki/Troubleshooting).
