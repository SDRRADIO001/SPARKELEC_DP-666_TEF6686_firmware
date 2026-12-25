# SPARKELEC DP-666 Firmware

This directory contains official firmware packages for the SPARKELEC DP-666 radio.

## Latest Firmware: V3.0.0

[Open the DP-666 V3.0.0 firmware package](./DP-666_v3.0.0_261223.zip)

This package corresponds to the upstream [PE5PVB TEF6686_ESP32 V3.00 release](https://github.com/PE5PVB/TEF6686_ESP32/releases/tag/v300).

### Before You Update

> **Use the complete flash package.** The flash layout changed in V3.0.0. Flash the bootloader, partition table, and firmware together. Do not flash only the firmware file.

- The logbook uses a new storage location and starts empty after the update.
- See the [upstream wiki](https://github.com/PE5PVB/TEF6686_ESP32/wiki) for first-time setup and key combinations.

### What's New in V3.0.0

Highlights from the upstream release notes:

| Area | Changes |
| --- | --- |
| Reception | USB, LSB, CW, narrow FM, and synchronous AM (SAM); VHF coverage with 8.33 kHz airband channel spacing; expanded tuning ranges and more bandwidth filters. |
| Decoders | On-screen CW, RTTY, and PSK31 decoding; improved weak-signal RDS decoding and RDS2 station logos. |
| DX and tuning | Band spectrum and FM MPX displays, 1 kHz FM tuning steps, and EiBi station schedules. |
| Controls and audio | Direct frequency entry on supported touchscreens, bandwidth preview, AM noise reduction, and SSB gain control. |
| Fixes | Improvements to Wi-Fi memory use, RDS and traffic-announcement handling, and a fix for unintended menu entry from the DP-666 keypad. |

See the [full upstream release notes](https://github.com/PE5PVB/TEF6686_ESP32/releases/tag/v300) for the complete changelog. The upstream notes also cover other hardware models.

## Previous Official Firmware Versions

| Version | Package Date | Firmware Package |
| --- | --- | --- |
| 2.20 | 2025-03-19 | [DP-666_v2.20_250319.zip](./DP-666_v2.20_250319.zip) |
| 2.11.25 RC | 2025-02-28 | [DP-666_v2.11.25_RC_250228.zip](./DP-666_v2.11.25_RC_250228.zip) |
| 2.11.05 | 2024-09-18 | [DP-666_v2.11.05_240918.zip](./DP-666_v2.11.05_240918.zip) |
| 2.11.03 | 2024-08-22 | [DP-666_v2.11.03_240822.zip](./DP-666_v2.11.03_240822.zip) |

## Touchscreen Firmware (Separate Builds)

These packages are maintained separately in the [Touch Firmware directory](../Touch%20firmware/README.md). They are not previous versions of the official firmware above.

| Build | Package Date | Firmware Package |
| --- | --- | --- |
| 2.0.15mod17 | 2025-04-05 | [TEF6686_ESP32_2.0.15mod17-20250405.rar](../Touch%20firmware/TEF6686_ESP32_2.0.15mod17-20250405.rar) |
| 2.0.15mod16 | 2025-02-18 | [TEF6686_ESP32_2.0.15mod16-20250218.rar](../Touch%20firmware/TEF6686_ESP32_2.0.15mod16-20250218.rar) |
| 2.0.15mod15 | 2024-11-03 | [TEF6686_ESP32_2.0.15mod15-20241103.rar](../Touch%20firmware/TEF6686_ESP32_2.0.15mod15-20241103.rar) |
| 2.0.15mod15 | 2024-10-22 | [TEF6686_ESP32_2.0.15mod15-20241022.rar](../Touch%20firmware/TEF6686_ESP32_2.0.15mod15-20241022.rar) |

## Upstream Projects

- [PE5PVB / TEF6686_ESP32](https://github.com/PE5PVB/TEF6686_ESP32)
- [flyoob / TEF6686_ESP32](https://github.com/flyoob/TEF6686_ESP32)
