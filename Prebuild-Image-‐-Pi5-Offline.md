This project can run completely offline on the Pi 5. You can follow the video tutorial to install it step by step, or simply download the pre-built image and use it by inserting it into your Raspberry Pi.

## Hardware Requirement

* Raspberry Pi 5 (8GB or more)
* Active Cooler for Pi 5
* tf card (32GB or more)
* Whisplay HAT (screen, speaker, mic, button)
* PiSugar 3 Plus (mobile power)

## Video Tutorial
[Offline AI on Raspberry Pi 5](https://www.youtube.com/watch?v=kFmhSTh167U&t=1s)

## Prebuild Image

Click Here: [whisplay-pi5-offline-20260618.img.gz](https://img-storage.pisugar.uk/whisplay-pi5-offline-20260618.img.gz) to download the image.

Image details:

* Compressed size: 3.6 GB
* SHA256: `cca64419159702a352bcf667b6ff7988c125258943244b8739f86315fd262263`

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

This image is based on the latest version of the Raspberry Pi OS (Debian Trixie with the Raspberry Pi Desktop 64-bit, 2025-12-24) and comes pre-installed with the following software:

* [Faster-Whisper](https://github.com/SYSTRAN/faster-whisper) (speech-to-text, `faster-whisper` 1.2.1, preloaded `tiny` model, running on a local Python server)
* [Ollama](https://github.com/ollama/ollama) (Ollama 0.30.10, preloaded `qwen3:1.7b`; tool calling is enabled and thinking is disabled in the default configuration)
* [Piper](https://github.com/OHF-Voice/piper1-gpl) (`piper-tts[http]` 1.3.0, preloaded `en_US-amy-medium`, running with piper-http)
* [Whisplay HAT Driver](https://github.com/PiSugar/Whisplay) (driver for the soundcard and screen)
* [whisplay-ai-chatbot](https://github.com/PiSugar/whisplay-ai-chatbot) (this project, pre-installed and configured for the local offline stack)
* [pisugar-power-manager](https://github.com/PiSugar/pisugar-power-manager-rs) (v2.3.2, for displaying battery level)
* [sugar-wifi-conf](https://github.com/PiSugar/sugar-wifi-conf) (config Wi-Fi through BLE)

## Important Update

start from whisplay-ai-chatbot v1.4.0

* **ASR**: switch from Whisper to Faster-whisper (with a python server), the average ASR processing time per sentence has been reduced from **7.9 seconds** to **1.3 seconds**.
* **TTS**: use piper[http] as http server, the average TTS processing time per sentence has been reduced from **2 seconds** to **0.8 seconds**.
* **LLM**: By sending a prompt in advance when the chatbot starts, the model is triggered to load and stay resident in memory, significantly improving the response speed of the first conversation.

## How To Use

Use the image burning tool to flash the .img file onto a TF card (no need to configure Wi-Fi). Once the flashing is complete, insert the card into your Raspberry Pi 5 and power it on to start using it. 

If you need to connect to Wi-Fi for further configuration, you can download the [PiSugar APP](https://www.pisugar.net/app/) on your mobile phone.

<img width="300" height="300" alt="app_qrcode" src="https://github.com/user-attachments/assets/e1e21025-a582-442a-b700-4c18569067fd" />

Use the "Wifi Config" feature to discover nearby devices, connect to your Raspberry Pi, and configure the Wi-Fi SSID and password. After a short wait, you will be able to see the Raspberry Pi's local network IP.

- If you have problems using the app, there's a web version, check out this link: https://www.pisugar.net/sugar-wifi-conf You can use the web version on android / chrome browsers.

The project folder is located at `~/whisplay-ai-chatbot`. You can edit the `.env` file within the folder to configure the settings.

After modifying the configuration, you need to restart the service by running the following command:

```bash
sudo systemctl restart chatbot.service
```

This will apply the new settings.


