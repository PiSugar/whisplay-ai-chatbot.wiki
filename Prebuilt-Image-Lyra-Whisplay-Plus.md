# Luckfox Lyra Zero W with Whisplay HAT+

Use this image with a Luckfox Lyra Zero W, the Whisplay HAT+ touchscreen and a microSD card of at least 8 GB. The 6 GiB disk image includes the 261020 Buildroot system, the HAT+ display, touch and audio support, PiSugar 3 power monitoring, and the ARMv7 chatbot bundle from the same release.

## Flash the card

1. Download `lyra-whisplay-plus.img.xz` and `lyra-whisplay-plus.img.xz.sha256` from the same [GitHub Release](https://github.com/PiSugar/whisplay-ai-chatbot/releases/latest). If the archive is split, [join the numbered parts](https://github.com/PiSugar/whisplay-ai-chatbot/blob/master/docs/split-image-downloads.md) first.
2. In the download directory, run `sha256sum -c lyra-whisplay-plus.img.xz.sha256` on Linux or `shasum -a 256 -c lyra-whisplay-plus.img.xz.sha256` on macOS. Continue after the check reports `OK`.
3. Extract `lyra-whisplay-plus.img` with `xz -dk lyra-whisplay-plus.img.xz` or 7-Zip. In Raspberry Pi Imager select **Use custom**, choose the extracted image and write it to the target microSD card. This erases the card.
4. Insert the card in the Lyra and power on. The native LVGL interface starts automatically. It prewarms Chromium for HTML apps on each boot. Model thinking is disabled by default.

## Configure the chatbot

Open a Buildroot root shell over USB ADB or the serial console. Configure your wireless network in the host’s `/etc/wpa_supplicant.conf`. Cloud providers need working Wi-Fi, DNS and a synchronized clock. Check `date -u` and `/tmp/whisplay-time.log` if cloud requests fail.

Run `whisplay configure` to select providers and enter their API keys. Settings are stored in `/opt/whisplay-ai-chatbot/.env`. For a full-screen Chromium interface, set `WHISPLAY_HAT_PLUS_UI=web` there. Use `lvgl` to select the native interface again. Apply changes from the host shell:

```sh
/etc/init.d/S99whisplay-plus-kiosk stop
/etc/init.d/S99whisplay-plus-kiosk start
tail -n 40 /tmp/whisplay-kiosk.log
```

PiSugar 3 monitoring starts automatically and listens locally on TCP port 8423. The image sets the AIC8800 Wi-Fi parameters at boot. Release assets include a `.info` software manifest. For application-only upgrades, run `whisplay update` from the host. [Lyra installation and update guide](https://github.com/PiSugar/whisplay-ai-chatbot/blob/master/docs/luckfox.md) · [HAT+ setup and troubleshooting](https://github.com/PiSugar/whisplay-ai-chatbot/blob/master/docs/luckfox-hat-plus.md)
