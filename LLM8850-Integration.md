This section explains how to set up and integrate the LLM8850 local services (Whisper ASR, Melotts TTS, and Qwen3 LLM API) with the Whisplay AI Chatbot.

We did some modifications on the LLM8850 demo project to make it easier to integrate with the Whisplay AI Chatbot.

<img width="800" alt="chatbot-structure" src="https://github.com/user-attachments/assets/30b9aebe-96d5-4e82-abbb-acb6cea0360d" />

Video tutorial: https://www.youtube.com/watch?v=IuTD5OMaVVU

### Prerequisites

1. The building of the LLM8850 projects requires `cmake` and `git-lfs`. You can install it using the following commands:

```bash
sudo apt update
sudo apt install -y cmake git-lfs
git lfs install
```

2. Follow the instructions in the [official document](https://docs.m5stack.com/en/guide/ai_accelerator/llm-8850/m5_llm_8850_software_install) to install the drivers for LLM8850.

3. Install `axllm` — the unified LLM runtime for AXERA NPUs. This is required for running Qwen3-VL (and future AXERA models):

```bash
# One-line install (recommended)
curl -fsSL https://raw.githubusercontent.com/AXERA-TECH/ax-llm/axllm/install.sh | bash
```

Alternatively, you can clone the repository and run the install script:

```bash
git clone -b axllm https://github.com/AXERA-TECH/ax-llm.git
cd ax-llm
./install.sh
```


### LLM8850 Whisper ASR

The [demo project](https://github.com/ml-inory/whisper.axcl) provides a local whisper ASR running on LLM8850. However, it's a one-time use command line tool, which will take about 10 seconds to initialize the model each time.

We modified the code to run a local web service for ASR, so the model is loaded only once. And it takes less than one second to process each sentence after that.

- Check out this link: https://github.com/PiSugar/whisper.axcl

Plese follow the instructions in the README file to set up the LLM8850 whisper service. After that, you can set the `LLM8850_WHISPER_HOST` variable in the `.env` file to point to your LLM8850 whisper service.

### LLM8850 Melotts TTS

The [demo project](https://github.com/ml-inory/melotts.axcl) provides a local melotts TTS running on LLM8850. It has the same issue as the whisper demo project.
We also did similar modifications to run a local web service for TTS.

- Check out this link: https://github.com/PiSugar/melotts.axcl

Please follow the instructions in the README file to set up the LLM8850 melotts TTS service. After that, you can set the `LLM8850_MELOTTS_HOST` variable in the `.env` file to point to your LLM8850 melotts TTS service.

### LLM8850 Qwen3 LLM API

Follow the instructions of the [official document](https://docs.m5stack.com/en/guide/ai_accelerator/llm-8850/m5_llm_8850_qwen3_1.7b) to set up the Qwen3:1.7b LLM project.

Since the project should be run on two separate parts: model api server and tokenizer server, I created a simple script to start both servers easily, and also a startup script to run the servers on system boot.

- Download the model and install dependencies:

```bash
cd
mkdir -p AXERA-TECH/Qwen3-1.7B
cd AXERA-TECH/Qwen3-1.7B
hf download AXERA-TECH/Qwen3-1.7B --local-dir .
pip install transformers jinja2 --break-system-packages
chmod +x main_api_axcl_aarch64
```

- Create a `serve.sh` to the project folder with the following content:

```bash
#!/bin/bash
PORT=12300

working_dir=$(pwd)
cd $working_dir

echo "Working directory: $working_dir"

echo "Starting tokenizer server on port $PORT..."
# Start the tokenizer server in the background
python qwen3_tokenizer_uid.py --port $PORT &

# tokenizer server startup time
sleep 8

echo "Starting main API application..."

# Run the main API application
./main_api_axcl_aarch64 \
--system_prompt "You are Qwen, created by Alibaba Cloud. You are a helpful assistant." \
--template_filename_axmodel "qwen3-1.7b-ax650/qwen3_p128_l%d_together.axmodel" \
--axmodel_num 28 \
--url_tokenizer_model "http://127.0.0.1:$PORT" \
--filename_post_axmodel qwen3-1.7b-ax650/qwen3_post.axmodel \
--filename_tokens_embed qwen3-1.7b-ax650/model.embed_tokens.weight.bfloat16.bin \
--tokens_embed_num 151936 \
--tokens_embed_size 2048 \
--use_mmap_load_embed 1 \
--devices 0

# exit the script

# After the main application exits, kill the tokenizer server
pkill -f "python qwen3_tokenizer_uid.py --port $PORT"
exit 0
```

- Also create a `startup.sh` script with the following content:

```bash
#!/bin/bash

# set the serve.sh as systemctl service

echo "Setting up startup service..."

# Create the service file
WORKDIR=$(pwd)
SERVICE_NAME="qwen3"
SERVICE_FILE="/etc/systemd/system/$SERVICE_NAME.service"

echo "[Service]
Environment="PATH=/usr/local/bin:/usr/bin:/bin:/home/pi/.local/bin"
[Unit]
Description=Qwen3 Service
After=network.target
[Service]
User=pi
Type=simple
WorkingDirectory=$WORKDIR
ExecStart=bash $WORKDIR/serve.sh
Restart=on-failure
LogLevel=info
StandardOutput=append:$WORKDIR/server.log
StandardError=append:$WORKDIR/server-err.log

[Install]
WantedBy=multi-user.target" | sudo tee $SERVICE_FILE

# Reload systemd to recognize the new service
sudo systemctl daemon-reload
sudo systemctl enable $SERVICE_NAME.service
sudo systemctl start $SERVICE_NAME.service
```


Then run the following command to set up the startup service:

```bash
sudo bash startup.sh
```

After setting up the service, you can set the `LLM8850_LLM_HOST` variable in the `.env` file to point to your LLM8850 Qwen3 LLM service.

### LLM8850 Qwen3-VL:2b (Multimodal Vision Language Model)

Qwen3-VL:2b is a multimodal variant of Qwen3 that supports image input in addition to text. It allows you to capture an image with the Pi Camera (or any connected camera) and have the model describe, analyze, or answer questions about it during the conversation.

Because the Qwen3-VL service on LLM8850 exposes an **OpenAI-compatible API**, it is configured through the `openai` LLM server in Whisplay rather than the custom `llm8850` server used by Qwen3-1.7b.

#### Setting Up the Qwen3-VL:2b Service on LLM8850

Follow the official [AXERA Qwen3-VL documentation](https://huggingface.co/AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4) to build and deploy the model on your LLM8850. The service will expose an OpenAI-compatible endpoint on port `8000`.

**Step 1** — Make sure `axllm` is installed (see [Prerequisites](#prerequisites) above).

**Step 2** — Download the model:

```bash
cd
mkdir -p AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4
cd AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4
hf download AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4 --local-dir .
```

If `hf` CLI is not available, you can also clone via git:

```bash
cd
mkdir -p AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4
cd AXERA-TECH
git clone https://huggingface.co/AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4
```
**Step 3** — Test the model (optional):

```bash
# CLI mode — interactive chat + image input
axllm run ~/AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4/

# Server mode — OpenAI-compatible API on port 8000
axllm serve ~/AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4
```

**Step 4** — Create a systemd service for auto-start. Save the following as `startup.sh` in the model directory:

```bash
#!/bin/bash

echo "Setting up startup service..."

MODEL_DIR="/home/pi/AXERA-TECH/Qwen3-VL-2B-Instruct-GPTQ-Int4"
SERVICE_NAME="qwen3-vl"
SERVICE_FILE="/etc/systemd/system/$SERVICE_NAME.service"

echo "[Unit]
Description=Qwen3 VL Service
After=network.target whisper.service melotts.service

[Service]
User=root
Type=simple
WorkingDirectory=$MODEL_DIR
ExecStartPre=/bin/sleep 15
ExecStart=/usr/bin/axllm serve $MODEL_DIR
Restart=on-failure
RestartSec=10
StandardOutput=append:$MODEL_DIR/server.log
StandardError=append:$MODEL_DIR/server-err.log

[Install]
WantedBy=multi-user.target" | sudo tee $SERVICE_FILE

sudo systemctl daemon-reload
sudo systemctl enable $SERVICE_NAME.service
sudo systemctl start $SERVICE_NAME.service
```

Then run:

```bash
sudo bash startup.sh
```

> **Note:** `axllm serve` requires access to the NPU device. The service runs as `root` to ensure device permissions. It includes a 15-second startup delay (`ExecStartPre=/bin/sleep 15`) so that Whisper and MeloTTS finish initializing their NPU models first — without this delay, concurrent model loading can cause partial initialization failures and garbled output.

#### Configure Whisplay for Qwen3-VL:2b

Set `LLM_SERVER=openai` and point the OpenAI base URL to your LLM8850 service:

```bash
LLM_SERVER=openai

## OpenAI
# if you are using openai as ASR、TTS or LLM server, please set the following environment variables
OPENAI_API_KEY=openai_api_key
# the default model is gpt-4o, you can also choose other models
OPENAI_LLM_MODEL=AXERA-TECH/Qwen3-VL-2B-Instruct
# if you are using other openai compatible api server, please set the following environment variables
OPENAI_API_BASE_URL=http://127.0.0.1:8000/v1
# ax-llm don't support base64 image input, enable the following flag to use image file path instead
OPENAI_USE_IMAGE_PATH=true
# enable or disable tool calling for OpenAI-compatible servers, default is true. If the model does not support tools, please set it to false to avoid 400 error.
OPENAI_ENABLE_TOOLS=false
# if the local model cannot handle long conversation history, limit the number of non-system messages kept in context. 0 means no limit.
OPENAI_MAX_MESSAGES_LENGTH=20
```

For some LLM8850 deployments, `Qwen3-VL` may become unstable or fail when the conversation history grows too long. In that case, set `OPENAI_MAX_MESSAGES_LENGTH` to a smaller value such as `10` or `20`. Only the first `system` message is always preserved; all other older messages are trimmed from history.

#### Enable Image Input in Chat

To allow the LLM to see images captured by the camera during the conversation, enable the following options:

```bash
# Enable the Pi Camera (double-click the button in idle state to capture)
ENABLE_CAMERA=true

# Pass the captured image to the LLM in the next chat turn
USE_CAPTURED_IMAGE_IN_CHAT=true
```

With both flags set, pressing the button twice while idle will capture a photo. The next message you speak will include the captured image in the prompt sent to Qwen3-VL:2b, and the model will be able to describe or reason about it.

---

### Environment Configuration

After setting up the services above, configure the environment variables in the `.env` file.

**Option 1 — Qwen3-1.7b (text-only, custom LLM8850 API):**

```
ASR_SERVER=llm8850whisper
LLM_SERVER=llm8850
TTS_SERVER=llm8850melotts

# default settings for LLM8850 services, you can change them if needed
LLM8850_LLM_HOST=http://localhost:8000
LLM8850_LLM_TEMPERATURE=0.7
LLM8850_WHISPER_HOST=http://localhost:8801
LLM8850_MELOTTS_HOST=http://localhost:8802
```

**Option 2 — Qwen3-VL:2b (multimodal, OpenAI-compatible API, camera image in chat):**

```
ASR_SERVER=llm8850whisper
LLM_SERVER=openai
TTS_SERVER=llm8850melotts

OPENAI_API_KEY=placeholder
OPENAI_API_BASE_URL=http://localhost:8000/v1
OPENAI_LLM_MODEL=AXERA-TECH/Qwen3-VL-2B-Instruct
OPENAI_ENABLE_TOOLS=false
OPENAI_MAX_MESSAGES_LENGTH=20

LLM8850_WHISPER_HOST=http://localhost:8801
LLM8850_MELOTTS_HOST=http://localhost:8802

ENABLE_CAMERA=true
USE_CAPTURED_IMAGE_IN_CHAT=true
```

### Note

The services need some time to initialize when system boots up. Even when the screen shows that the chatbot is ready, the LLM8850 services may not be ready yet. So please wait for a while (about one minute) after system startup before talking to the chatbot.

> The memory is limited on LLM8850, you can only run either Qwen3-1.7b or Qwen3-VL:2b, not both at the same time. Make sure to stop the service of one model before starting the other.
