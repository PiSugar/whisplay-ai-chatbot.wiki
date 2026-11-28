This project can run completely offline on the Pi 5. You can follow the video tutorial to install it step by step, or simply download the pre-built image and use it by inserting it into your Raspberry Pi.

## Hardware Requirement

* Raspberry Pi 5 (8GB or more)
* Active Cooler for Pi 5
* tf card (32GB or more)
* Whisplay HAT (screen, speaker, mic, button)
* PiSugar 3 Plus (mobile power)

## Video Tutorial
[Offline AI on Raspberry Pi 5](https://www.youtube.com/watch?v=kFmhSTh167U&t=1s)

<a id="prebuild-image"></a>

## Prebuilt Image

Choose the image that matches your screen:

| Hardware | Image |
| --- | --- |
| Whisplay HAT with an SPI LCD | [Pi 5 Offline image](https://img-storage.pisugar.uk/whisplay-pi5-offline-20261031.img.gz) |
| Whisplay Plus (Whisplay HAT+) with a MIPI DSI touchscreen | [Pi 5 Offline Plus downloads and setup](Prebuilt-Image-Pi-5-Offline-Plus) |

### Pi 5 Offline image details for Whisplay HAT

* Compressed size: 6.50 GiB (6,977,937,515 bytes)
* SHA256: `f2f0a586557f73eb9b17cefb350abbf20eb37466d7b22060e2f3272032c73206`
* [Download the SHA256 checksum file](https://img-storage.pisugar.uk/whisplay-pi5-offline-20261031.img.gz.sha256)

Remember to **extract** the `.gz` file into an `.img` file before flashing it.

```
SSH
user: pi
password: raspberry

pisugar-power-manager
model: pisugar3
user: admin
password: admin
```

**Note**: The image includes the first-boot root filesystem expansion service. On first boot, it will automatically expand the root partition to use the available space on the SD card.

**2026-10-31 update:** This image was rebuilt from the latest verified Pi 5 TF card. The first-boot expansion and Whisplay sound-card compatibility safeguards from the previous release remain in place. Before publication, runtime chatbot data, saved Wi-Fi profiles, shell histories, logs, and every active third-party API key, access token, and secret field were removed from the distribution copy. The final ext4 filesystem, gzip stream, and decompressed image hash were verified offline.

**2026-10-30 update:** This image keeps one explicit `dtoverlay=whisplay-soundcard` boot entry so the sound card works on both newer EEPROM-equipped Whisplay boards and older boards without an EEPROM. It also re-arms the verified first-boot expansion service after shrinking: the legacy `init_resize.sh` override and stale completion marker are absent, and the image passed an offline filesystem check. Runtime chatbot data, saved Wi-Fi profiles, and source-card API credentials were removed from the distributed copy.

**2026-10-29 update:** This image fixes the first-boot filesystem expansion loop reported with the 2026-10-28 image in [Issue #81](https://github.com/PiSugar/whisplay-ai-chatbot/issues/81#issuecomment-6469134035). Expansion after a fresh flash and a subsequent reboot have both been verified on a Raspberry Pi 5 with a 32 GB card. If the previous image repeatedly shows an expansion error, download this replacement and reflash the card.

This image is based on the latest version of the Raspberry Pi OS (Debian Trixie with the Raspberry Pi Desktop 64-bit, 2025-12-24) and comes pre-installed with the following software:

* [Faster-Whisper](https://github.com/SYSTRAN/faster-whisper) (speech-to-text, `faster-whisper` 1.2.1, preloaded `tiny` model, running on a local Python server)
* [Ollama](https://github.com/ollama/ollama) (preloaded `gemma4:e2b`; the previous `qwen3:1.7b` model has been removed)
* [Piper](https://github.com/OHF-Voice/piper1-gpl) (`piper-tts[http]` 1.3.0, preloaded `en_US-amy-medium`, running with piper-http)
* [openWakeWord](https://github.com/dscripka/openWakeWord) 0.6.0 (installed in a Python 3.11 pyenv environment, with the `hey_jarvis` model preloaded and wake-word detection enabled by default)
* [Whisplay HAT Driver](https://github.com/PiSugar/Whisplay) v3.2.6 (driver for the sound card and screen)
* [whisplay-ai-chatbot](https://github.com/PiSugar/whisplay-ai-chatbot) v2.1.7 (pre-installed and configured for the local offline stack)
* [pisugar-power-manager](https://github.com/PiSugar/pisugar-power-manager-rs) v2.3.2 (for displaying the battery level)
* [sugar-wifi-config (`sugar-wifi-conf`)](https://github.com/PiSugar/sugar-wifi-conf) v2.3.1 (configures Wi-Fi through BLE)

### Default image configuration

* The Whisplay daemon starts `whisplay-ai-chatbot` automatically at boot. It waits for the Ollama API to become ready before launching the chatbot.
* Wake-word detection is enabled by default. Say **“Hey Jarvis”** to activate the chatbot hands-free.
* Ollama contains only the `gemma4:e2b` model used by the default chatbot configuration.
* The chatbot `data/` directory and its runtime cache are empty in the distributed image.
* Saved Wi-Fi network profiles are removed from the image. Configure Wi-Fi through the PiSugar app or web Wi-Fi configuration page after first boot if needed.
* The Whisplay daemon has passwordless sudo permission only for system reboot and power-off operations.

## Important Update

start from whisplay-ai-chatbot v1.4.0

* **ASR**: switch from Whisper to Faster-whisper (with a python server), the average ASR processing time per sentence has been reduced from **7.9 seconds** to **1.3 seconds**.
* **TTS**: use piper[http] as http server, the average TTS processing time per sentence has been reduced from **2 seconds** to **0.8 seconds**.
* **LLM**: By sending a prompt in advance when the chatbot starts, the model is triggered to load and stay resident in memory, significantly improving the response speed of the first conversation.

## How To Use

Use the image burning tool to flash the .img file onto a TF card (no need to configure Wi-Fi). Once the flashing is complete, insert the card into your Raspberry Pi 5 and power it on to start using it.

If you need to connect to Wi-Fi for further configuration, you can download the [PiSugar APP](https://app.pisugar.uk) on your mobile phone.

<a href="https://app.pisugar.uk"><img width="300" height="300" alt="PiSugar App download QR code" src="images/pisugar-app-qr.png" /></a>

Use the "Wifi Config" feature to discover nearby devices, connect to your Raspberry Pi, and configure the Wi-Fi SSID and password. After a short wait, you will be able to see the Raspberry Pi's local network IP.

- If you have problems using the app, there's a web version, check out this link: https://www.pisugar.net/sugar-wifi-conf You can use the web version on android / chrome browsers.

The project folder is located at `~/whisplay-ai-chatbot`. You can edit the `.env` file within the folder to configure the settings.

After modifying the configuration, you need to restart the service by running the following command:

```bash
sudo systemctl restart chatbot.service
```

This will apply the new settings.

To use native streaming subtitles with the local microphone, install and enable
the optional Zipformer provider. [Zipformer setup](ASR-Zipformer)
