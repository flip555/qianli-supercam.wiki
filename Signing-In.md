# Signing In

The relay requires a username and password by default. A fresh install serves a **setup
page** and nothing else — not the feed, not the camera settings — until an account exists.

## Accounts

| Account | Can do |
|---|---|
| **Admin** | Everything |
| **Guest** (optional) | Watch, change view/split/fusion, snapshot — no settings, camera, calibration, palette, alarms or update |

The guest restriction is enforced by the relay, not merely hidden in the page.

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
