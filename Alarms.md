# Alarms

**Alarm** → `Add alarm`. Each rule has:

![Alarm rules and the clips they have saved](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/alarms.png)

| Field | Meaning |
|---|---|
| Scope | the **whole frame**, or one of your [Measuring](https://github.com/flip555/qianli-supercam/wiki/Measuring) regions |
| Value | **max** or **average** |
| Direction | **above** or **below** |
| Threshold | the temperature in °C |
| For | how long it must hold — **ms**, **seconds** or **minutes** |
| On | enable or disable without deleting |

A rule fires once when the condition has held for the dwell time, then stays **latched**
until the reading clears 0.5 °C past the threshold. That hysteresis is what stops a noisy
160×120 sensor flapping.

Firings show as a toast in the page, are appended to `alarms.log`, and are sent to any
configured [notification channel](https://github.com/flip555/qianli-supercam/wiki/Alarms).

## Several at once

Each rule has one scope, so several components can be watched independently — and a polygon counts here: the rule measures only the pixels actually inside the shape, not its bounding box: a different
threshold, direction and dwell per region, all delivered to the same notification
channels. Up to **32 regions** can be drawn, which is the practical limit on rules.

## Notifications

Under **Alarm → Notifications**:

| Channel | What it needs |
|---|---|
| Discord | A webhook URL |
| Slack | A webhook URL |
| Telegram | A bot token and a chat id |

![Notification channels — configured state only, never the credentials](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/notifications.png)

Credentials are stored in `notifications.json` (mode 0600) and are **never returned to
the page** — it only reports *configured · host* or *configured · chat 12345*. A **Test**
button sends a real message, so you know the webhook works before you rely on it.

## Clips

**Alarm → Clips** keeps a rolling buffer of the thermal frame, so a saved clip contains
the seconds **before** the alarm as well as after.

* Set the **before** and **after** windows in seconds, then `Save`
* Each clip is a zip of frames plus a `meta.json` with the rule, the reading and the
  window; download from the list
* Settings live in `prerecord.json`, clips in `captures/`, both preserved across updates

A clip is one rule firing at a time — the second alarm while a clip is recording is
logged but does not start another.
