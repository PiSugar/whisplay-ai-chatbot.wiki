## Raspberry Pi 5 with Whisplay Plus

This image runs the Whisplay AI Chatbot with local speech recognition, language model inference, and speech synthesis. The desktop is configured for the Whisplay Plus (Whisplay HAT+) MIPI DSI touchscreen, microphone, speaker, and physical button.

### Hardware

- Raspberry Pi 5 with 8 GB RAM or more
- Whisplay Plus with the MIPI DSI touchscreen connected to DSI0
- 32 GB or larger microSD card
- Raspberry Pi 5 power supply or PiSugar 3 Plus

### Download and flash

- [Pi 5 Offline Plus image, 2026-11-28](https://img-storage.pisugar.uk/whisplay-pi5-offline-plus-20261128.img.gz)
- [SHA-256 checksum](https://img-storage.pisugar.uk/whisplay-pi5-offline-plus-20261128.img.gz.sha256)

Verify the compressed download, extract the `.img` file, and flash it with Raspberry Pi Imager. Insert the card and power on the Pi. The image is configured to expand the root filesystem on first boot and launch the chatbot after the desktop and local services are ready. You can also open **Whisplay AI Chatbot** from the desktop.

### Included offline components

| Function | Backend |
| --- | --- |
| Speech recognition | Faster Whisper Tiny |
| Language model | Ollama with Gemma 4 `gemma4:e2b` |
| Speech synthesis | Piper with the English Amy voice |

The default voice interaction is in English. The three backends were verified in an ARM64 environment with networking disabled. Hardware details and ribbon connections are in the [Whisplay Plus driver guide](https://github.com/PiSugar/whisplay-plus#install).
