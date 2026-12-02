# awesome-espressif-eye

EspHub projects and firmware examples for Espressif ESP-EYE vision kit series.

## Supported Boards

- `espressif/esp32-s3-eye`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |
| `camera-video` | ESP32-S3-EYE Camera Video Preview | `espressif/esp32-s3-eye` |
| `eye-human-face-recognition` | ESP32-S3-EYE Human Face Recognition | `espressif/esp32-s3-eye` |
| `eye-object-detect` | ESP32-S3-EYE Object Detect (Human Face) | `espressif/esp32-s3-eye` |
| `eye-qrcode-recognition` | ESP32-S3-EYE QR Code Recognition | `espressif/esp32-s3-eye` |

## Return to EspHub Bootloader

Hold the listed button while powering on the board. Keep it pressed until the application samples it at startup.

| Board | Button |
|---|---|
| `espressif/esp32-s3-eye` | MENU |

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
