# Image Generation

You can enable image generation by setting the `IMAGE_GENERATION_SERVER` variable in your `.env` file.

## Supported Providers

| Value | Provider |
|---|---|
| `openai` | OpenAI DALL·E / gpt-image-1 |
| `gemini` | Google Gemini image generation |
| `volcengine` | ByteDance VolcEngine Doubao |
| `llm8850lcm` | LLM8850 LCM (local, offline) |

## Configuration

```bash
# .env
IMAGE_GENERATION_SERVER=openai   # or gemini / volcengine / llm8850lcm
```

For OpenAI, the default model is `dall-e-3`. To use `gpt-image-1` (supports image input), your organization must be verified by OpenAI first.

```bash
OPENAI_IMAGE_MODEL=dall-e-3
```

For Gemini, the default model is `gemini-2.5-flash-image`:

```bash
GEMINI_IMAGE_MODEL=gemini-2.5-flash-image
```

For VolcEngine (Doubao), the default model is `doubao-seedream-3-0-t2i-250415`. To enable image input, use `doubao-seededit-3-0-i2i-250628`:

```bash
VOLCENGINE_DOUBAO_IMAGE_MODEL=doubao-seedream-3-0-t2i-250415
```

For LLM8850 LCM (local):

```bash
LLM8850LCM_HOST=127.0.0.1
LLM8850LCM_PORT=8806
```

## Usage

Once enabled, simply describe the image you want in a chat message. For example:

> "A children's book drawing of a veterinarian using a stethoscope to listen to the heartbeat of a baby otter."

The generated image will be displayed on the screen and saved in the `data/images` folder.
