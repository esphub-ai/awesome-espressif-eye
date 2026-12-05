# awesome-espressif-eye

EspHub projects and firmware examples for Espressif ESP-EYE vision kit series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards. The projects in this repository are published to the EspHub catalog and can be installed over the air.

- **Board pages:** [Espressif ESP32-S3-EYE](https://esphub.ai/boards/espressif/esp32-s3-eye)
- **Project pages:** [ESP32-S3-EYE Camera Video Preview](https://esphub.ai/projects/esp32-s3-eye-camera-video-preview) · [ESP-WHO Human Face Recognition](https://esphub.ai/projects/esp-who-human-face-recognition) · [ESP32-S3-EYE Object Detect (Human Face)](https://esphub.ai/projects/esp32-s3-eye-object-detect-human-face) · [ESP32-S3-EYE QR Code Recognition](https://esphub.ai/projects/esp32-s3-eye-qr-code-recognition)
- **Compare:** [ESP32-S3 boards with display](https://esphub.ai/boards/best/esp32-s3-display) · [ESP32 camera boards](https://esphub.ai/boards/best/esp32-camera)
- **Browse:** [All Espressif boards](https://esphub.ai/boards/espressif) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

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
