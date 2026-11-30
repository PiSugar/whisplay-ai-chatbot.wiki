Choose the basic image that matches your Whisplay HAT. The table links to the v2.5.6 downloads. [GitHub Releases](https://github.com/PiSugar/whisplay-ai-chatbot/releases/latest)

| Hardware | Image asset | Chatbot launcher |
| --- | --- | --- |
| Whisplay HAT with the SPI LCD, including on Raspberry Pi Zero 2 W | [`whisplay-basic.img.xz`](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-basic.img.xz) | **AI Chatbot** in the Whisplay launcher |
| Whisplay HAT+ with the MIPI DSI touchscreen on supported Pi 3, Pi 4, and Pi 5 models | [`whisplay-basic-plus.img.xz`](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-basic-plus.img.xz) | **Whisplay AI Chatbot** on the Raspberry Pi desktop |

The original Whisplay HAT has a [video setup tutorial](https://www.youtube.com/watch?v=Nwu2DruSuyI). For the HAT+ ribbon connection, see the [Whisplay Plus driver guide](https://github.com/PiSugar/whisplay-plus#install).

## Flash the image

Download the matching image and checksum from the same release. [Basic checksum](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-basic.img.xz.sha256) · [Basic Plus checksum](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-basic-plus.img.xz.sha256) Use Raspberry Pi Imager to flash it onto a microSD card of 16 GB or more. If your flashing tool expects an uncompressed file, extract the `.xz` to `.img` first.

Connect the HAT with the Pi powered off, then insert the card and power on. If you switch HAT models, flash the matching image. [Basic image startup guide](https://github.com/PiSugar/whisplay-ai-chatbot/blob/master/docs/basic-image.md)

## Image configuration

| Setting | Whisplay HAT | Whisplay HAT+ |
| --- | --- | --- |
| Hostname | `whisplay-basic` | `whisplay-plus-basic` |
| Boot splash | SPI logo in Whisplay U-Boot | DSI touchscreen logo in Plymouth starting with v2.5.2 |
| Hardware software | Whisplay driver and hardware daemon | Native HAT+ display, touch, and audio drivers |
| Chatbot configuration | `WHISPLAY_HAT_MODEL=hat` | `WHISPLAY_HAT_MODEL=hat-plus` |

Both images use 64-bit Raspberry Pi OS (Debian Trixie), Node.js 22, cloud-init, PiSugar Power Manager, and BLE Wi-Fi setup. The default Wi-Fi country is `GB`. The default SSH credentials are `pi` / `raspberry`, and the default PiSugar Power Manager credentials are `admin` / `admin` for PiSugar 3.

GitHub Actions builds these images from `packaging/pi-gen/basic/` when a version tag is pushed. Build metadata is in `/etc/whisplay-image/basic-release`. Starting with v2.5.2, both images record the Whisplay U-Boot version in `/etc/whisplay-image/u-boot-release`. [Whisplay U-Boot v0.6.0](https://github.com/PiSugar/whisplay-u-boot/releases/tag/v0.6.0)

## Preinstalled software in v2.5.6

| Component | Basic (HAT) | Basic Plus (HAT+) |
| --- | --- | --- |
| Raspberry Pi OS Desktop (64-bit) | Debian 13 (Trixie), kernel 6.18.60 | Debian 13 (Trixie), kernel 6.18.60 |
| Whisplay AI Chatbot and Node.js | v2.5.6, Node.js v22.23.5 | v2.5.6, Node.js v22.23.5 |
| Whisplay driver | [`736975188e`](https://github.com/PiSugar/Whisplay/commit/736975188ebbe146d319e450aad19c218a310611) | [`b29d38cd75`](https://github.com/PiSugar/whisplay-plus/commit/b29d38cd7538d33a783c9b33618010c57a53a407) |
| PiSugar Power Manager | 2.4.1-1 | 2.4.1-1 |
| Sugar Wi-Fi Config | v2.3.1 | v2.3.1 |
| Whisplay U-Boot | v0.6.0 | v0.6.0 |
| Chromium | — | `1:156.0.8078.114-1~deb13u1+rpt1` |
| PiSugar battery kernel module | — | `pisugar_battery` for the shipped kernel ABIs |

[Basic Debian package list](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-basic.info) · [Basic Plus Debian package list](https://github.com/PiSugar/whisplay-ai-chatbot/releases/download/v2.5.6/whisplay-basic-plus.info)

## Configure and launch

Set up Wi-Fi in Raspberry Pi Imager, or use **Wi-Fi Config** in the [PiSugar app](https://app.pisugar.uk) to configure the Pi over BLE and find its IP address. The [web Wi-Fi configurator](https://www.pisugar.net/sugar-wifi-conf) also supports compatible browsers.

<a href="https://app.pisugar.uk"><img width="300" height="300" alt="PiSugar App download QR code" src="images/pisugar-app-qr.png" /></a>

Run `whisplay configure` to configure the AI providers. The project and its `.env` file are in `~/whisplay-ai-chatbot`. Open the chatbot from the matching launcher and restart it there after changing its settings. On the SPI image, `whisplay service restart` also restarts the chatbot through the hardware daemon.
