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

This page covers the Whisplay HAT with an SPI LCD. For the MIPI DSI touchscreen, see [Pi 5 Offline Plus](Prebuilt-Image-Pi-5-Offline-Plus).

The [v2.5.6 release](https://github.com/PiSugar/whisplay-ai-chatbot/releases/tag/v2.5.6) provides this image as five parts totaling 7.63 GiB.

- Image parts [01](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline.img.gz.part-01) · [02](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline.img.gz.part-02) · [03](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline.img.gz.part-03) · [04](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline.img.gz.part-04) · [05](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline.img.gz.part-05)
- [SHA-256 checksums for the parts](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline.img.gz.parts.sha256)
- [SHA-256 checksum for the combined archive](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline.img.gz.sha256)

Download all seven files into the same directory and run these commands.

```sh
shasum -a 256 -c whisplay-pi5-offline.img.gz.parts.sha256
cat whisplay-pi5-offline.img.gz.part-* > whisplay-pi5-offline.img.gz
shasum -a 256 -c whisplay-pi5-offline.img.gz.sha256
gunzip -k whisplay-pi5-offline.img.gz
```

Flash the resulting `.img` with Raspberry Pi Imager. The first boot expands the root partition to use the available space on the card.

## Preinstalled software in v2.5.6

See the release notes for the installed component versions. [v2.5.6 release notes](https://github.com/PiSugar/whisplay-ai-chatbot/releases/tag/v2.5.6)

| Component | Details |
| --- | --- |
| Raspberry Pi OS Desktop (64-bit) | Debian 13 (Trixie), kernel 6.18.60 |
| Whisplay AI Chatbot and Node.js | v2.5.6, Node.js v22.23.5 |
| Whisplay driver | [Whisplay](https://github.com/PiSugar/Whisplay) for the SPI display and audio |
| PiSugar Power Manager | Battery management |
| Sugar Wi-Fi Config | BLE Wi-Fi setup |
| PiSugar U-Boot (`whisplay-u-boot`) | Bootloader with SPI splash |
| PiSugar battery kernel module | `pisugar_battery` for the shipped `rpi-2712` and `rpi-v8` kernel ABIs |
| Faster Whisper | 1.2.1 with `tiny` |
| Ollama | 0.40.19 with `gemma4:e2b` and thinking disabled |
| Piper HTTP | 1.8.0 with `en_US-amy-medium` |
| openWakeWord | 0.6.0 with `hey_jarvis` enabled |

Chatbot starts and stops Faster Whisper and Piper HTTP. Ollama runs under
systemd and is ready before the chatbot starts. [Full Debian package list](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-pi5-offline.info)

### Default image configuration

- The Whisplay daemon launches the chatbot at boot when the Ollama API is ready.
- Say **“Hey Jarvis”** to activate hands-free voice interaction.
- The default SSH credentials are `pi` / `raspberry`. PiSugar Power Manager uses `admin` / `admin` with PiSugar 3.

<details>
<summary>Previous image and October 2026 release history</summary>

[October 31 archive](https://img-storage.pisugar.uk/whisplay-pi5-offline-20261031.img.gz) · [SHA-256 checksum](https://img-storage.pisugar.uk/whisplay-pi5-offline-20261031.img.gz.sha256)

**2026-10-31 update:** This image was rebuilt from the latest verified Pi 5 TF card. The first-boot expansion and Whisplay sound-card compatibility safeguards from the previous release remain in place. Before publication, runtime chatbot data, saved Wi-Fi profiles, shell histories, logs, and every active third-party API key, access token, and secret field were removed from the distribution copy. The final ext4 filesystem, gzip stream, and decompressed image hash were verified offline.

**2026-10-30 update:** This image keeps one explicit `dtoverlay=whisplay-soundcard` boot entry so the sound card works on both newer EEPROM-equipped Whisplay boards and older boards without an EEPROM. It also re-arms the verified first-boot expansion service after shrinking: the legacy `init_resize.sh` override and stale completion marker are absent, and the image passed an offline filesystem check. Runtime chatbot data, saved Wi-Fi profiles, and source-card API credentials were removed from the distributed copy.

**2026-10-29 update:** This image fixes the first-boot filesystem expansion loop reported with the 2026-10-28 image in [Issue #81](https://github.com/PiSugar/whisplay-ai-chatbot/issues/81#issuecomment-6469134035). Expansion after a fresh flash and a subsequent reboot have both been verified on a Raspberry Pi 5 with a 32 GB card. If the previous image repeatedly shows an expansion error, download this replacement and reflash the card.

</details>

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
whisplay service restart
```

This will apply the new settings.

To use native streaming subtitles with the local microphone, install and enable
the optional Zipformer provider. [Zipformer setup](ASR-Zipformer)
