# Using the ADTi 61PRO V2 with Mission Planner

[Documentation home](../README.md) ·
[Flight controller connection guide](flight-controller-connection.md) ·
[QGroundControl guide](qgroundcontrol.md)

Mission Planner is the ArduPilot ground station for Windows. Use it to
set flight-controller trigger parameters, plan survey missions, and
review photos after flight. This guide is generic; trigger support
for the 61PRO V2 must be confirmed as described in the
[connection guide](flight-controller-connection.md).

The official product page states a built-in multi-interface hot-shoe output for PPK, but does not state direct EXIF geotagging or MAVLink support for the 61PRO V2. Confirm geotagging workflow with ADTi; do not assume real-time EXIF position.

## Connect and set trigger parameters

1. Connect the flight controller by USB or telemetry radio; select the
   correct COM port/baud (115200 for USB) and click **Connect**.
2. Open **CONFIG → Full Parameter List**, set the values for your
   confirmed trigger method from the connection guide, click
   **Write Params**, and reboot the flight controller.
3. Bench-test one trigger and confirm the photo is saved.

## Plan a survey mission

1. Open **PLAN**, right-click → **Auto WP → Survey (Grid)**.
2. Set altitude, overlap and camera parameters from the
   [specifications](../specifications/adti-61pro-v2-specifications.md) (sensor size, focal
   length, image size). Verify any flagged lens/equivalent-focal data
   before relying on computed overlap.
3. Keep time between photos at or above: 1.0 s per capture (ADTi recommended shutter interval).
4. **Write WPs**, then read back to verify.

## After flight

- Copy photos from the card and check count against the plan.
- Spot-check EXIF position if your geotagging setup provides it;
  otherwise use the hot-shoe/PPK log or Mission Planner's geotagging
  tool (**Ctrl+F → Geotag images**) to match photos to the flight log.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Parameters do not save | Write access; Write Params and reboot |
| Camera does not trigger | Trigger method/pin confirmed for this model; output function assigned |
| Triggering stops in mission | Interval shorter than recommended; card full/slow |
| No position in EXIF | Geotagging setup for this model (see note above); GPS lock |
