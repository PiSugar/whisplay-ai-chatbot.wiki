This image runs the Whisplay AI Chatbot with local speech recognition, language model inference, and speech synthesis. The desktop is configured for the Whisplay Plus (Whisplay HAT+) MIPI DSI touchscreen, microphone, speaker, and physical button.

For the Whisplay HAT with an SPI LCD, use the [Pi 5 Offline prebuilt image](Prebuilt-Image-Pi-5-Offline).

## Hardware

- Raspberry Pi 5 with 8 GB RAM or more
- Whisplay Plus with the MIPI DSI touchscreen connected to DSI0
- 32 GB or larger microSD card
- Raspberry Pi 5 power supply or PiSugar 3 Plus

![Whisplay Plus chatbot running on a Raspberry Pi 5 in its 3D-printed case](images/pi5-whisplay-plus-chatbot.jpg)

[3D-printable case files](https://github.com/PiSugar/suit-cases/tree/main/pi5-whisplay-plus-chatbot)

## Download and flash

- [Pi 5 Offline Plus image, 2026-11-29, build 2](https://img-storage.pisugar.uk/whisplay-pi5-offline-plus-20261129-2.img.gz)
- [SHA-256 checksum](https://img-storage.pisugar.uk/whisplay-pi5-offline-plus-20261129-2.img.gz.sha256)

Verify the compressed download, extract the `.img` file, and flash it with Raspberry Pi Imager. Insert the card and power on the Pi. The image is configured to expand the root filesystem on first boot and launch the chatbot after the desktop and local services are ready.

## Preinstalled software

| Component | Included configuration |
| --- | --- |
| Raspberry Pi OS Desktop | 64-bit Debian 13 (Trixie), with Pi 5 kernel 6.18.60 |
| Whisplay AI Chatbot | Whisplay Plus touchscreen UI and a desktop launcher, configured to start after the local services are ready |
| Whisplay Plus driver | MIPI DSI display, GT911 touch, and ES8389 audio for the speaker and microphone. [Whisplay Plus driver](https://github.com/PiSugar/whisplay-plus) |
| Faster Whisper 1.2.1 | Local speech recognition with the preloaded `tiny` model |
| Ollama 0.40.19 | Local inference with the preloaded Gemma 4 `gemma4:e2b` model |
| Piper 1.8.0 | Local speech synthesis via Piper HTTP with the English `en_US-amy-medium` voice |
| openWakeWord 0.6.0 | Local wake-word detection, enabled by default |
| Node.js 22 and Chromium | Chatbot runtime and fullscreen touchscreen interface |
| PiSugar Power Manager 2.4.1 | Battery status and power management for the PiSugar 3 Plus |
| Sugar Wi-Fi Config | Optional Wi-Fi setup over Bluetooth |

The default voice interaction is in English. Speech recognition, speech synthesis, and local model inference were verified on ARM64 with networking disabled. See the driver guide for the ribbon connections. [Whisplay Plus installation guide](https://github.com/PiSugar/whisplay-plus#install)

## How To Use

Once the Raspberry Pi desktop loads, double-click **Whisplay AI Chatbot** on the desktop to open the app on the Whisplay Plus touchscreen.
