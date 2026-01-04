You can follow the video tutorial to install it step by step, or simply download the pre-built image and use it by inserting it into your Raspberry Pi zero 2w.

## Hardware Requirement

* Raspberry Pi zero 2W
* tf card (recommend 16GB or more)
* Whisplay HAT (screen, speaker, mic, button)
* PiSugar 3 (mobile power)

## Video Tutorial
[This Tiny Raspberry Pi Chatbot Actually Talks!](https://www.youtube.com/watch?v=Nwu2DruSuyI)

## Prebuild Image

Click here to download the image:
[whisplay-basic-20260104.img.gz](https://img-storage.pisugar.uk/whisplay-basic-20260104.img.gz)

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

**Note**: The image may not auto-expand. It is recommended to manually expand the image to the actual size of the SD card when you log in via SSH for the first time.

```bash
sudo raspi-config --expand-rootfs
sudo reboot
```

This image is based on the latest version of the Raspberry Pi OS (Debian Trixie with the Raspberry Pi Desktop 64-bit, 2025-12-04) and comes pre-installed with the following software:

* [Whisplay HAT Driver](https://github.com/PiSugar/Whisplay) (driver for the soundcard and screen)
* [whisplay-ai-chatbot](https://github.com/PiSugar/whisplay-ai-chatbot) (this project, v1.2.2)
* [pisugar-power-manager](https://github.com/PiSugar/pisugar-power-manager-rs) (for displaying battery level, v2.3.2)
* [sugar-wifi-conf](https://github.com/PiSugar/sugar-wifi-conf) (config Wi-Fi through BLE)

## How To Use

Use the image burning tool to flash the .img file onto a TF card (you can pre-config your own wifi in Raspberry Pi Imager). Once the flashing is complete, insert the card into your Raspberry Pi zero 2w and power it on. 

To connect the Pi via Wi-Fi for further configuration, you can download the [PiSugar APP](https://www.pisugar.net/app/) on your mobile phone. The Pi will boardcast it's Wi-Fi status and IP via BLE.

<img width="300" height="300" alt="app_qrcode" src="https://github.com/user-attachments/assets/e1e21025-a582-442a-b700-4c18569067fd" />

Use the "Wifi Config" feature to discover nearby devices, connect to your Raspberry Pi, and configure the Wi-Fi SSID and password. After a short wait, you will be able to see the Raspberry Pi's local network IP.

- If you have problems using the app, there's a web version, check out this link: https://www.pisugar.net/sugar-wifi-conf You can use the web version on android / chrome browsers.

The project folder is located at `~/whisplay-ai-chatbot`. You can edit the `.env` file within the folder to configure the settings.

After modifying the configuration, you need to restart the service by running the following command:

```bash
sudo systemctl restart chatbot.service
```

This will apply the new settings.



