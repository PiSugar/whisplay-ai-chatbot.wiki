# Luckfox Lyra Zero W with Whisplay HAT+

Use this image with a Luckfox Lyra Zero W, the Whisplay HAT+ touchscreen and a microSD card of at least 8 GB. The 6 GiB disk image includes the SDK 202610 Buildroot system and a checkpoint-capable Linux kernel, the HAT+ display, touch and audio support, PiSugar 3 power monitoring, and the ARMv7 chatbot bundle from the same release.

**Only run trusted local HTML apps with the default settings.** See [Chromium quick restore](#chromium-quick-restore) for the sandbox trade-off and how to disable it.

## Flash the card

1. Download `lyra-whisplay-plus.img.xz` and `lyra-whisplay-plus.img.xz.sha256` from the same [GitHub Release](https://github.com/PiSugar/whisplay-ai-chatbot/releases/latest). If the archive is split, [join the numbered parts](https://github.com/PiSugar/whisplay-ai-chatbot/blob/master/docs/split-image-downloads.md) first.
2. In the download directory, run `sha256sum -c lyra-whisplay-plus.img.xz.sha256` on Linux or `shasum -a 256 -c lyra-whisplay-plus.img.xz.sha256` on macOS. Continue after the check reports `OK`.
3. Extract `lyra-whisplay-plus.img` with `xz -dk lyra-whisplay-plus.img.xz` or 7-Zip. In Raspberry Pi Imager select **Use custom**, choose the extracted image and write it to the target microSD card. This erases the card.
4. Insert the card in the Lyra and power on. The native LVGL interface starts automatically. It prewarms Chromium for HTML apps and enables [experimental quick restore](#chromium-quick-restore) by default. Model thinking is disabled by default.

## Configure the chatbot

Connect the board over USB and run `adb -d shell` on your computer, or use a root serial console. On the Buildroot host, edit `/etc/wpa_supplicant.conf`. Keep the existing header. For WPA2 Personal, replace the sample network block with your own details.

```conf
network={
    ssid="YOUR_NETWORK"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```

Save the file and run the following on the board. Wait for `wpa_state=COMPLETED` and an IP address. If reconfiguration fails, reboot the board and check the status again.

```sh
chmod 600 /etc/wpa_supplicant.conf
wpa_cli -i wlan0 reconfigure
wpa_cli -i wlan0 status
ip route
date -u
```

Cloud providers need working Wi-Fi, DNS and a synchronized clock. Check `/tmp/whisplay-time.log` if HTTPS requests fail.

Run `whisplay configure` to select providers and enter their API keys. Settings are stored in `/opt/whisplay-ai-chatbot/.env`. For a full-screen Chromium interface, set `WHISPLAY_HAT_PLUS_UI=web` there. Use `lvgl` to select the native interface again. Apply changes from the host shell:

```sh
/etc/init.d/S99whisplay-plus-kiosk stop
/etc/init.d/S99whisplay-plus-kiosk start
tail -n 40 /tmp/whisplay-kiosk.log
```

PiSugar 3 monitoring starts automatically and listens locally on TCP port 8423. The image sets the AIC8800 Wi-Fi parameters at boot. See `lyra-whisplay-plus.info` for the installed software versions. For application-only upgrades, run `whisplay update` from the host. [Lyra installation and update guide](https://github.com/PiSugar/whisplay-ai-chatbot/blob/master/docs/luckfox.md) · [HAT+ setup and troubleshooting](https://github.com/PiSugar/whisplay-ai-chatbot/blob/master/docs/luckfox-hat-plus.md)

## Chromium quick restore

**Use checkpoint mode only for trusted local HTML apps.** The image enables this experimental mode. The ARMhf version of CRIU cannot restore Chromium's nested sandbox, so the checkpoint browser runs with `--no-sandbox`. It uses an unprivileged kiosk account, no new privileges and separate PID, IPC and network namespaces. These controls provide weaker isolation than Chromium's normal sandbox. Only the local app service is relayed. Direct external API calls from HTML apps are unavailable. Disable checkpoint mode before opening untrusted apps or apps that need external APIs.

### What happens on boot

1. **First boot.** LVGL draws the chat interface and handles touch input. Chromium warms up in the background on a private virtual display. Once it paints the blank test page, CRIU saves that browser session to the microSD card. Keep at least 512 MiB free and leave the board powered during capture. On one Lyra Zero W, warmup took about 271 seconds and saving took another 23 seconds.
2. **Later boots.** The launcher restores the browser and verifies that it can paint new frames. This first check took about 26 seconds on a Lyra Zero W. Chromium then connects to the local chatbot in the background. **Chromium · Ready** appears only after registration and a second repaint check. If prewarming falls back to a cold start, the loading timer restarts at zero.
3. **Opening an app.** Selecting an app loads its document in the connected browser. LVGL stays in front until the document reports ready. Swipe from the left edge and tap **Exit** to return to chat.

The snapshot contains the blank browser and its virtual display. It excludes the Wi-Fi session, chatbot process, conversations and open apps. The host reconnects to Wi-Fi normally. An app-only update can keep using the same checkpoint. Each device creates its own checkpoint under `/opt/whisplay-debian/var/lib/whisplay-chromium`. Keep those files private. The downloadable image contains no saved browser memory.

### Why the browser needs time compensation

Linux resets its monotonic clock on reboot. A restored Chromium process can still have frame deadlines from the previous boot. JavaScript may run while the display stays frozen until the new uptime catches up. The launcher records the monotonic time when capture finishes. Before each restore it adds the missing whole seconds to the browser's clock, rounding up and using zero if the current uptime is already high enough.

The ARMhf library `whisplay-clock.so` handles both 32-bit and 64-bit clock calls. It also translates absolute wait deadlines back to kernel time so a short wait stays short. Only the checkpoint browser and its children load the library. The host clock, network time synchronization and LVGL are unaffected. You still need correct UTC time for HTTPS.

### Settings and troubleshooting

The prebuilt image sets the following values in `/opt/whisplay-ai-chatbot/.env`:

```dotenv
WHISPLAY_HAT_PLUS_UI=lvgl
WHISPLAY_HAT_PLUS_CHROMIUM_PREWARM=true
WHISPLAY_HAT_PLUS_CHROMIUM_CHECKPOINT=true
```

- For ordinary sandboxed background prewarming, set `WHISPLAY_HAT_PLUS_CHROMIUM_CHECKPOINT=false`. This is the source installation default.
- For on-demand Chromium, set `WHISPLAY_HAT_PLUS_CHROMIUM_PREWARM=false`. The checkpoint setting is ignored in this mode and in the full Web UI.
- Restart the kiosk as shown above. Check `grep Chromium /tmp/whisplay-kiosk.log` for the offset, repaint confirmation or a fallback message.
- The image includes a compatible kernel, ARMhf CRIU and the clock library. Enabling the flag alone on an older stock kernel cannot provide checkpoint support. Missing support or a failed capture, restore or repaint check triggers ordinary prewarming. A failed generation can retry on the next boot. Changes to the kernel, browser runtime, clock library or helper can trigger a fresh capture.
