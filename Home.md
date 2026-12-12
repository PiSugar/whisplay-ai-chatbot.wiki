# Whisplay AI Chatbot

<img src="https://docs.pisugar.com/img/whisplay_logo@4x-8.png" alt="Whisplay AI Chatbot" width="200" />

**Whisplay AI Chatbot** is an open-source, voice-driven AI assistant designed to run on a Raspberry Pi with the [Whisplay HAT](https://github.com/PiSugar/whisplay-ai-chatbot). It supports wake-word activation, speech recognition, large language model inference, and text-to-speech output — all in a compact, battery-powered device.

**Source code:** [https://github.com/PiSugar/whisplay-ai-chatbot](https://github.com/PiSugar/whisplay-ai-chatbot)

## Recommended Hardware

| Component | Description |
|---|---|
| Raspberry Pi Zero 2W / Pi 5 | Main compute board |
| Whisplay HAT | Screen, speaker, microphone, and button |
| PiSugar 3 | Optional mobile power supply |
| TF / microSD card | 32 GB or larger recommended |


## Quick Start — Pre-built Images

The fastest way to get started is to flash a pre-built image onto your SD card:

[Pre-built Images — Whisplay HAT and HAT+](Prebuild-Image-‐-Basic) — Separate SPI LCD and DSI touchscreen images

[Pre-built Image — LLM8850](Prebuild-Image-‐-LLM8850) — Includes local LLM acceleration via LLM8850

[Prebuilt Image — Pi 5 Offline](Prebuilt-Image-Pi-5-Offline) — Offline setup for Pi 5 with the Whisplay HAT SPI LCD

[Prebuilt Image — Pi 5 Offline Plus](Prebuilt-Image-Pi-5-Offline-Plus) — Offline setup for Pi 5 with the Whisplay Plus touchscreen

[Prebuilt Image — Lyra Whisplay Plus](Prebuilt-Image-Lyra-Whisplay-Plus) — Buildroot for Luckfox Lyra Zero W with the Whisplay HAT+ touchscreen

[Pre-built Image — AI HAT+ 2](Prebuild-Image-‐-AI-HAT+-2) — Fully offline setup with Raspberry Pi AI HAT+ 2 (Hailo-10H)


## Feature Overview & Navigation

### Speech Recognition (ASR)

[Zipformer](ASR-Zipformer) — Offline English ASR with native streaming subtitles on Raspberry Pi

[faster-whisper](ASR---faster-whisper) — Local ASR using faster-whisper (CTranslate2 accelerated)

[whisper-http](ASR---whisper-http) — Local ASR served via HTTP

[Picovoice (Leopard)](Picovoice) — ASR using Picovoice Leopard

### Wake Word Detection

[Wake Word (openWakeWord)](Wakeword) — Hands-free trigger using openWakeWord

### Hardware Accelerators

[EASY EAI EAI182X-M2 (RK1828)](EAI182X-M2) — Offline model installation and measured card memory for chat, vision, ASR, and TTS

[Raspberry Pi AI HAT+ 2 (Hailo-10H)](Raspberry-Pi-AI-HAT+-2) — NPU-accelerated ASR, LLM, and Vision on Hailo-10H

[LLM8850 Integration](LLM8850-Integration) — Local LLM inference via the LLM8850 module

[LLM8850 Image Generation (LCM)](LLM8850-Image-Generation-LCM) — Image generation using LCM on LLM8850

### Large Language Models (LLM)

[Perplexity](LLM-Perplexity) — Connect to Perplexity AI as a cloud LLM backend

[Gemini API Key](How-to-Get-Gemini-API-Key) — Use Google Gemini as LLM backend

[OpenAI API Key](How-to-Get-OpenAI-API-Key) — Use OpenAI as LLM backend

### Text to Speech (TTS)

[piper-http](TTS---piper-http) — Local TTS served via HTTP using piper

[supertonic](TTS---supertonic) — Local TTS using supertonic

[Picovoice (Orca)](Picovoice) — TTS using Picovoice Orca

### Advanced Features

[RAG](RAG) — Retrieval-Augmented Generation with local vector search

[Music Playback](Music) — Play local songs by voice from a configured music library

[Memory](Memory) — Built-in local memory and optional MemPalace long-term memory

[LLM Tools](Tools) — Web search/page fetch tools and the optional Hardness local command tool

[Google Agent Mesh](Google-Agent-Mesh) — Connect Whisplay to remote Ollama models, MCP tools, and A2A agents

[Web Display](Web-Display) — Browser-based display simulator for development and headless setups

[Connect to OpenClaw](Connect-to-OpenClaw) — Use the chatbot as an IM client connected to OpenClaw

[Connect to Hermes](Connect-to-Hermes) — Use the chatbot as an IM client connected to Hermes Agent

[Run Local Services in Docker](Run-Local-Services-in-Docker) — Run dependencies (e.g., faster-whisper, ollama, piper) in Docker containers

### Development

[Plugin Development](Plugin-Development) — Guide to developing custom plugins for ASR, LLM, TTS, and more.


## Basic Architecture Overview

```
Microphone                                          Microphone
    │                                                   │
    ▼                                                   ▼
Wake Word Detection / Button ──(triggered)──▶  ASR (Speech-to-Text)
                                                        │
                                                        ▼
                                                   LLM Inference
                                                        │
                                                        ▼
                                                 TTS (Text-to-Speech)
                                                        │
                                                        ▼
                                        Speaker + HAT Display / Web Display
```

Each stage is modular and configurable via a `.env` file. You can mix local and cloud-based services for each component.

## Youtube Tutorial

https://www.youtube.com/playlist?list=PLpTS9YM-tG_m84vsYAv4_tgDgkiEdRnh8

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/PiSugar/whisplay-ai-chatbot).
