# Signing In

The relay requires a username and password by default. A fresh install serves a **setup
page** and nothing else — not the feed, not the camera settings — until an account exists.

## Accounts

| Account | Can do |
|---|---|
| **Admin** | Everything |
| **Guest** (optional) | Watch, change the view, **measure** (points, boxes, polygons) and take snapshots — no settings, camera, calibration, palette, alarms or update |

The guest restriction is enforced by the relay, not merely hidden in the page.

Regions are shared with every viewer, so a guest's measurements are visible to all
of them - and a guest can replace the region list, including removing regions
someone else drew.

## Managing it

**Account** in the footer:

* Change the username or password (the current password is required)
* Turn sign-in on or off
* Enable, re-key or remove the guest account

Passwords are stored as PBKDF2-SHA256 hashes; sessions are signed cookies, so a restart —
including an update — does **not** sign you out.

## If you lose the password

On the host, in the deployment directory:

```bash
python -m supercam.auth --status     # what is configured
python -m supercam.auth --reset      # reopen the setup page (sign-in stays on)
python -m supercam.auth --disable    # turn sign-in off — only on a trusted LAN
```

`--reset` also rotates the signing secret, so every issued cookie stops working.

## What a guest may do

The admin grants capabilities per feature under **Account → Guest permissions**:

![Guest permissions in the account page](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/guest-permissions.png)

| Capability | Default | Covers |
|---|---|---|
| Measure | **on** | Draw points, boxes and polygons; shared with every viewer |
| Snapshot | **on** | Save a snapshot to the gallery |
| Palette and bands | **on** | Palette, both temperature bands, isotherm |
| Reference frame | **on** | Set or clear the reference, the ΔT view, saved references and comparison |
| Calibration | off | Two-point temperature calibration |
| Alarms | off | Alarm rules and their clips |
| Clip window | off | The pre-record before/after settings |

Never grantable, whatever the settings say: the camera's own settings and reboot, the
in-page updater, the account page, and notification credentials.

The relay enforces this on every request, and the page hides what the account was not
given, so a technician sees a tool rather than a list of dead controls.
