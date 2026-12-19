# WristLab Prometheus
![Logo](logo.png)

Connect IQ preview for Forerunner 170 and 170 Music. Requires WristLab Gateway with a token scoped to `prometheus`.

Run `python scripts/ciq.py sideload --key path/to/key.der` with Connect IQ SDK 9.2 and Java installed. Copy build/WLPrometheus.prg to GARMIN/APPS and disconnect. Copy build/WLPrometheus-settings.json beside the launcher in scripts/sideload-settings. Run Configure WLPrometheus.cmd, then transfer WLPrometheus.SET to GARMIN/APPS/SETTINGS. Delete the local SET after transfer. Store builds use Connect IQ settings with the same gateway URL and token.

Swipe up or down to scroll, tap a row to open it, swipe right to go back and tap the list footer to refresh. UP/DOWN, START, BACK and a long UP press also work. A timestamp indicates cached readings. Background updates are best effort.

![Forerunner 170 simulator with synthetic data](preview.png)
