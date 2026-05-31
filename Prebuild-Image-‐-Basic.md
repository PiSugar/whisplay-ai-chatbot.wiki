You can follow the video tutorial to install it step by step, or simply download the pre-built image and use it by inserting it into your Raspberry Pi Zero 2W.

## Recommend Hardware

* Raspberry Pi zero 2W
* tf card (recommend 16GB or more)
* Whisplay HAT (screen, speaker, mic, button)
* PiSugar 3 (mobile power)

## Video Tutorial
[This Tiny Raspberry Pi Chatbot Actually Talks!](https://www.youtube.com/watch?v=Nwu2DruSuyI)

## Prebuilt Image

The Basic image is now built and published by GitHub Actions.

Download the latest packaged image from GitHub Releases:

[whisplay-basic-master-latest.img.xz](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/master-latest/whisplay-basic-master-latest.img.xz)

You can also open the release page to download the image, checksum, and optional bmap file:

[Basic image release assets](https://github.com/PiSugar/whisplay-ai-chatbot/releases/tag/master-latest)

Tagged releases publish stable assets named `whisplay-basic-<tag>.img.xz`. Branch builds publish rolling prereleases such as `master-latest` and `develop-latest`.

Remember to **extract** the `.xz` file into an `.img` file before flashing it.

```
SSH 
user: pi
password: raspberry

pisugar-power-manager
model: pisugar3
user: admin
password: admin
```

## Image Configuration

The GitHub-packaged Basic image is built with `pi-gen` using the configuration in `packaging/pi-gen/basic/`:

| Setting | Value |
|---|---|
| Image name | `whisplay-basic` |
| Base OS | Raspberry Pi OS Debian Trixie, 64-bit |
| Target hostname | `whisplay-basic` |
| Default user | `pi` |
| Default password | `raspberry` |
| SSH | Enabled |
| cloud-init | Enabled |
| Compression | `.img.xz` |
| Default Wi-Fi country | `GB` |
| Build stages | `stage0 stage1 stage2 stage3 stage-whisplay` |

The image writes build metadata to `/etc/whisplay-image/basic-release`:

```bash
WHISPLAY_RELEASE_VERSION=<release-or-branch-name>
WHISPLAY_CHATBOT_REF=<git-ref>
WHISPLAY_CHATBOT_REPO=<repo-url>
```

This image comes pre-installed with the following software:

* [Whisplay HAT Driver](https://github.com/PiSugar/Whisplay) (driver for the soundcard and screen)
* [whisplay-daemon](https://github.com/PiSugar/Whisplay) (local hardware daemon and app launcher)
* [whisplay-ai-chatbot](https://github.com/PiSugar/whisplay-ai-chatbot) (this project, checked out from the release/tag/branch used by the image build)
* [pisugar-power-manager](https://github.com/PiSugar/pisugar-power-manager-rs) (for displaying battery level, v2.3.2)
* [sugar-wifi-conf](https://github.com/PiSugar/sugar-wifi-conf) (config Wi-Fi through BLE)
* Node.js 20, Python dependencies, WM8960 audio configuration, fonts, and emoji assets required by the chatbot UI

The image enables `whisplay-daemon.service`, `whisplay-chatbot-register.service`, WM8960 soundcard setup, PiSugar services, and the BLE Wi-Fi configuration service. `chatbot.service` is installed but is not enabled directly; the chatbot is registered with and launched by `whisplay-daemon`.

## How To Use

Use the image burning tool to flash the `.img` file onto a TF card (you can pre-config your own Wi-Fi in Raspberry Pi Imager). Once the flashing is complete, insert the card into your Raspberry Pi Zero 2W and power it on.

To connect the Pi via Wi-Fi for further configuration, you can download the [PiSugar APP](https://www.pisugar.net/app/) on your mobile phone. The Pi will broadcast its Wi-Fi status and IP via BLE.

<img width="300" height="300" alt="app_qrcode" src="https://github.com/user-attachments/assets/e1e21025-a582-442a-b700-4c18569067fd" />

Use the "Wifi Config" feature to discover nearby devices, connect to your Raspberry Pi, and configure the Wi-Fi SSID and password. After a short wait, you will be able to see the Raspberry Pi's local network IP.

- If you have problems using the app, there's a web version, check out this link: https://www.pisugar.net/sugar-wifi-conf You can use the web version on android / chrome browsers.

The project folder is located at `~/whisplay-ai-chatbot`. You can edit the `.env` file within the folder to configure the settings.

After modifying the configuration, you need to restart the service by running the following command:

```bash
sudo systemctl restart chatbot.service
```

This will apply the new settings.

