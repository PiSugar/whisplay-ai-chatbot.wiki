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

The [v2.5.6 release](https://github.com/PiSugar/whisplay-ai-chatbot/releases/tag/v2.5.6) provides this image as five parts totaling 7.75 GiB.

- Image parts [01](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline-plus.img.gz.part-01) · [02](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline-plus.img.gz.part-02) · [03](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline-plus.img.gz.part-03) · [04](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline-plus.img.gz.part-04) · [05](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline-plus.img.gz.part-05)
- [SHA-256 checksums for the parts](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline-plus.img.gz.parts.sha256)
- [SHA-256 checksum for the combined archive](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline-plus.img.gz.sha256)

Download all seven files into the same directory and run these commands.

```sh
shasum -a 256 -c whisplay-pi5-offline-plus.img.gz.parts.sha256
cat whisplay-pi5-offline-plus.img.gz.part-* > whisplay-pi5-offline-plus.img.gz
shasum -a 256 -c whisplay-pi5-offline-plus.img.gz.sha256
gunzip -k whisplay-pi5-offline-plus.img.gz
```

Flash the resulting `.img` with Raspberry Pi Imager. The first boot expands the root partition to use the available space on the card.

## Preinstalled software in v2.5.6

See the release notes for the installed component versions. [v2.5.6 release notes](https://github.com/PiSugar/whisplay-ai-chatbot/releases/tag/v2.5.6)

| Component | Details |
| --- | --- |
| Raspberry Pi OS Desktop (64-bit) | Debian 13 (Trixie), kernel 6.18.60 |
| Whisplay AI Chatbot and Node.js | v2.5.6, Node.js v22.23.5 |
| Whisplay driver | [whisplay-plus](https://github.com/PiSugar/whisplay-plus) for DSI, touch, and audio |
| Chromium | `1:156.0.8078.114-1~deb13u1+rpt1` |
| PiSugar Power Manager | Battery management |
| Sugar Wi-Fi Config | BLE Wi-Fi setup |
| PiSugar U-Boot (`whisplay-u-boot`) | Bootloader |
| PiSugar battery kernel module | `pisugar_battery` for the shipped `rpi-2712` and `rpi-v8` kernel ABIs |
| Faster Whisper | 1.2.1 with `tiny` |
| Ollama | 0.40.19 with `gemma4:e2b` and thinking disabled |
| Piper HTTP | 1.8.0 with `en_US-amy-medium` |
| openWakeWord | 0.6.0 with `hey_jarvis` enabled |

Chatbot starts and stops Faster Whisper and Piper HTTP. Ollama runs under
systemd and is ready before the chatbot starts. [Full Debian package list](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline-plus.info)

The default voice interaction is in English. See the driver guide for the ribbon connections. [Whisplay Plus installation guide](https://github.com/PiSugar/whisplay-plus#install)

## How To Use

The chatbot opens after desktop login. You can also double-click **Whisplay AI Chatbot** on the desktop to launch it.
