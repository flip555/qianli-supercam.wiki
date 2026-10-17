# The Chart

An hour of **max / average / min**, kept by the relay at one sample a second.

![The shared temperature chart](https://raw.githubusercontent.com/flip555/qianli-supercam/main/docs/screens/chart.png)

Because it lives on the relay rather than in the browser:

* every viewer sees the same history, including samples from before they opened the page
* a reload does not lose it

## Controls

* **1M / 5M / 10M / 1H** choose the window; the choice is per viewer
* **CSV** downloads the retained hour as `temperature.csv`
  (`time,min_c,max_c,avg_c`), ready for a spreadsheet
* **Clear** empties the history for everyone (admin only)

The plot draws max and min as bright lines with the average between them, gridlines
labelled in °C, and the current values underneath. Values follow any
[[Calibration]] in place at the time.

Restarting the relay starts the hour again — the history is held in memory. Clips (see
[[Alarms]]) and [[Snapshots]] are what persist.
