# ADTi 61PRO V2 Surveyor Mapping Camera

The ADTi 61PRO V2 is an upgraded version of the 61PRO V1. It retains the same 61 MP full-frame sensor and mechanical shutter, with a new, more powerful processor (Bionz XR) for RAW image processing, downsampled RAW options for smaller file sizes, and video upgraded from 4K to 8K. It is compatible with Sony E-mount full-frame lenses.

The official product page states a built-in multi-interface hot-shoe output for PPK, but does not state direct EXIF geotagging or MAVLink support for the 61PRO V2. Confirm geotagging workflow with ADTi; do not assume real-time EXIF position.

## Highlights

- **Imaging** — 61 MP full-frame Sony CMOS, JPEG / RAW (14-bit ARW 2.3) / RAW+JPEG, downsampled RAW options.
- **Lens** — Compatible with any Sony E-mount full-frame lens; autofocus and manual focus.
- **Video** — 8K video (7680 × 4320 at 23.98/25 fps), 4K and 1080p modes; HDMI output.
- **Geotagging** — Built-in multi-interface hot-shoe output for PPK. Direct EXIF geotagging / MAVLink support is not stated on the product page — confirm with ADTi.
- **Integration** — 120 × 80 × 42 mm, 12–28 V DC input.

## Trigger and parameter settings

- PWM triggering via an ADTi PWM module
- GPIO triggering directly from the flight controller
- No MAVLink serial triggering

Set parameters with the buttons on the ADTi control screen.

## Documentation

| Task | Resource |
| --- | --- |
| Compare lens options and check electrical data | [Camera specifications](specifications/adti-61pro-v2-specifications.md) |
| Connect to ArduPilot / PX4 and set trigger parameters | [Flight controller connection guide](guides/flight-controller-connection.md) |
| Set camera parameters and view video in QGroundControl | [QGroundControl guide](guides/qgroundcontrol.md) |
| Configure trigger parameters in Mission Planner | [Mission Planner guide](guides/mission-planner.md) |
| Desktop software introduction | [Camera Assistant](software/README.md) |

## Official product page

Specifications in this repository are sourced from the official ADTi
product page: [ADTi 61PRO V2 Surveyor Mapping Camera](https://www.adti.camera/products/adti-61pro-v2-surveyor-mapping-cameras)

## Power warning

Power the camera from a clean 12–28 V DC (LiPo or Li-ion) supply. Never exceed the
rated voltage range, and avoid noisy, unregulated wall AC-DC adapters.

## Notes / to confirm

- Weight is listed as both 243 g (highlights) and 276 g body (specifications).
- Frame rate is listed as both 3 fps MAX and 10.0 fps continuous.
- Trigger, MAVLink/QGroundControl support and Camera Assistant applicability are not stated on the page.

[Documentation history](CHANGELOG.md)
