Choose the basic image that matches your Whisplay HAT. [GitHub Releases](https://github.com/PiSugar/whisplay-ai-chatbot/releases/latest)

| Hardware | Image asset | Chatbot launcher |
| --- | --- | --- |
| Whisplay HAT with the SPI LCD, including on Raspberry Pi Zero 2 W | `whisplay-basic.img.xz` | **AI Chatbot** in the Whisplay launcher |
| Whisplay HAT+ with the MIPI DSI touchscreen on supported Pi 3, Pi 4, and Pi 5 models | `whisplay-plus-basic.img.xz` | **Whisplay AI Chatbot** on the Raspberry Pi desktop |

The original Whisplay HAT has a [video setup tutorial](https://www.youtube.com/watch?v=Nwu2DruSuyI). For the HAT+ ribbon connection, see the [Whisplay Plus driver guide](https://github.com/PiSugar/whisplay-plus#install).

## Flash the image

Download the matching image and its checksum from the same release. Use Raspberry Pi Imager to flash it onto a microSD card of 16 GB or more. If your flashing tool expects an uncompressed file, extract the `.xz` to `.img` first.

Connect the HAT with the Pi powered off, then insert the card and power on. If you switch HAT models, flash the matching image. [Basic image startup guide](https://github.com/PiSugar/whisplay-ai-chatbot/blob/master/docs/basic-image.md)

## Image configuration

| Setting | Whisplay HAT | Whisplay HAT+ |
| --- | --- | --- |
| Hostname | `whisplay-basic` | `whisplay-plus-basic` |
| Boot splash | SPI logo in Whisplay U-Boot | DSI touchscreen logo in Plymouth starting with v2.5.2 |
| Hardware software | Whisplay driver and hardware daemon | Native HAT+ display, touch, and audio drivers |
| Chatbot configuration | `WHISPLAY_HAT_MODEL=hat` | `WHISPLAY_HAT_MODEL=hat-plus` |

Both images use 64-bit Raspberry Pi OS (Debian Trixie), Node.js 22, cloud-init, PiSugar Power Manager, and BLE Wi-Fi setup. The default Wi-Fi country is `GB`. The default SSH credentials are `pi` / `raspberry`, and the default PiSugar Power Manager credentials are `admin` / `admin` for PiSugar 3.

GitHub Actions builds both images from `packaging/pi-gen/basic/`. Build metadata is in `/etc/whisplay-image/basic-release`. Starting with v2.5.2, both images record the Whisplay U-Boot version in `/etc/whisplay-image/u-boot-release`. [Whisplay U-Boot v0.6.0](https://github.com/PiSugar/whisplay-u-boot/releases/tag/v0.6.0)

## Configure and launch

Set up Wi-Fi in Raspberry Pi Imager, or use **Wi-Fi Config** in the [PiSugar app](https://app.pisugar.uk) to configure the Pi over BLE and find its IP address. The [web Wi-Fi configurator](https://www.pisugar.net/sugar-wifi-conf) also supports compatible browsers.

<a href="https://app.pisugar.uk"><img width="300" height="300" alt="PiSugar App download QR code" src="images/pisugar-app-qr.png" /></a>

Run `whisplay configure` to configure the AI providers. The project and its `.env` file are in `~/whisplay-ai-chatbot`. Open the chatbot from the matching launcher and restart it there after changing its settings. On the SPI image, `whisplay service restart` also restarts the chatbot through the hardware daemon.
