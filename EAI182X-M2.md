The EASY EAI EAI182X-M2 lets Whisplay run local chat, photo understanding, and speech recognition on the RK1828. With EAI182X-M2 support, Whisplay defaults to English [VITS LJSpeech](#run-english-tts-with-vits-ljspeech) when you set `TTS_SERVER=eai182x`. VITS works on the card with RKNN3 1.2.0. The tested Qwen3-TTS models fail on that stack. For offline Mandarin speech synthesis, [Piper is verified on the Pi 5 CPU](#run-services-on-the-pi-cpu). Whisplay selects the chat, vision, ASR, and TTS providers independently, so you can run some services on the card and others on the Raspberry Pi.

## Measured RK1828 memory and deployment choices

Tested on a Raspberry Pi 5 with a 5,120 MB RK1828, PCIe driver 3.3.1, RKNN3 runtime and firmware 1.2.0, and `rknn-smi` 1.3.0. Values are total card memory used in MB, including the 36 MB idle baseline. They exclude Raspberry Pi RAM. Memory was sampled about every 200 ms. The chat servers used a 4,096-token context and received one short Chinese text request and one question about a red JPEG. The original ASR tests ran once per clip. The standalone VITS test used a resident demo worker. Shorter peaks may fall between samples.

| On-card workload | Server ready | After text | After photo | Sampled peak | Result |
| --- | ---: | ---: | ---: | ---: | --- |
| Qwen3.5-2B | 1,868 | 4,888 | 4,888 | 4,888 | Returned a Chinese greeting and identified the red image |
| Qwen3.5-4B | 2,985 | 4,812 | 4,812 | 4,812 | Returned a Chinese greeting and identified the red image. First attempt exceeded a 35-second startup timeout |
| InternVL3-2B | 1,339 | 1,795 | 1,795 | 1,795 | Returned a Chinese greeting and identified the red image |
| Qwen3-ASR-0.6B | — | — | — | 1,834 | Returned a Chinese transcript with a recognition error in the test phrase |
| InternVL3-2B + Qwen3-ASR-0.6B | — | — | — | 3,844 | ASR returned a transcript while the vision server was still resident after the photo request |
| VITS LJSpeech (English TTS) | 116 | — | — | 116 | Produced a 5.22-second WAV. Usage stayed at 116 MB after synthesis and returned to 36 MB when the worker exited |
| InternVL3-2B + Qwen3-ASR-0.6B + VITS LJSpeech | — | 3,926 | 3,926 | — | All three models stayed resident and completed English voice chat and photo questions |

The standalone VITS worker used 80 MB above the idle baseline. In a separate English TTS run, VITS LJSpeech raised sampled card usage from 1,868 MB with Qwen3.5-2B resident to 1,949 MB. This test ran before a new chat or photo request, while the card still had that measured starting headroom.

For the three-model English test, card usage was 3,470 MB after the first ASR request, 3,926 MB after text chat and TTS, and 3,926 MB after the photo question, TTS, and a repeat ASR request. These readings are point-in-time snapshots.

After the standalone test processes exited, usage returned to 36 MB. After ASR alone exited in the combined run, the resident InternVL3 server returned to 1,795 MB.

- **Qwen3.5 chat and photos on the card**. Qwen3-ASR failed to initialize alongside both Qwen3.5 variants in separate tests. Use CPU Zipformer for speech recognition and CPU Piper for playback if you want these Qwen models for offline voice chat.
- **Chat, photos, and ASR on the card**. InternVL3-2B and Qwen3-ASR completed the co-residency smoke test. Piper can provide speech synthesis on the Pi.
- **ASR on the card and chat on the Pi**. Qwen3-ASR and Ollama `gemma4:e2b` completed a short Chinese ASR-to-chat test. On this Pi the ASR call took 15.1 seconds and the Ollama response took 17.3 seconds. Ollama reported 100% CPU. Piper provides a CPU option for playback.

After installing the providers you want, run `sudo rknn-smi info` before starting them and again after a chat turn, a photo question, and a speech request. Check for a real transcript, reply, or WAV from each enabled provider. Allocations can increase on the first request, and co-residency depends on the runtime and model versions.

## Install the driver and runtime

Use a Raspberry Pi 5 with a 64-bit OS and a working PCIe connection to the card. Follow the EASY EAI host setup, then download the ARM64 M.2 package `rknn3-rk182x-m2_v1.2.0_arm64.deb` from the Rockchip RKNN3 SDK resources. The PCIe module needs headers for the running kernel.

```bash
sudo apt update
sudo apt install dkms "linux-headers-$(uname -r)" pciutils
sudo apt install ./rknn3-rk182x-m2_v1.2.0_arm64.deb
```

Reboot if the installer requests it. Check that the PCIe device is bound to the driver and that `rknn-smi` reports the card before loading any models.

```bash
lspci -nnk
systemctl is-active rknn3
sudo rknn-smi info
```

[EASY EAI host setup](https://www.easy-eai.com/document_details/38/1664) · [EASY EAI model documentation](https://www.easy-eai.com/document_details/38/1666) · [Rockchip RKNN3 SDK downloads](https://github.com/airockchip/rknn3-toolkit#cloud-drive-resources)

## Install a chat and vision model

Each package contains a chat model and an image encoder. Select one row and copy its repository and variant into the download commands. The commands use Hugging Face CLI (`hf`) and the RKNNAI `v1.1.0` release. The same models are available from ModelScope.

| Model | Repository | Variant |
| --- | --- | --- |
| Qwen3.5-2B | [RKNNAI/RK182X-VLM-Qwen3.5-2B](https://www.modelscope.cn/models/RKNNAI/RK182X-VLM-Qwen3.5-2B) | `Qwen3.5-2B-384x384-w4a16-8-64000` |
| Qwen3.5-4B | [RKNNAI/RK1828-VLM-Qwen3.5-4B](https://www.modelscope.cn/models/RKNNAI/RK1828-VLM-Qwen3.5-4B) | `Qwen3.5-4B-384x384-w4a16-8-28672` |
| InternVL3-2B | [RKNNAI/RK182X-VLM-InternVL3-2B](https://www.modelscope.cn/models/RKNNAI/RK182X-VLM-InternVL3-2B) | `InternVL3-2B-448x448-w4a16-8-4096` |

```bash
work="$HOME/eai182x"
model=Qwen3.5-2B
repo=RKNNAI/RK182X-VLM-Qwen3.5-2B
variant=Qwen3.5-2B-384x384-w4a16-8-64000
hf download "$repo" --revision v1.1.0 \
  --include "$variant/**" --local-dir "$work/models"
(cd "$work/models/$variant" && sha256sum -c SHA256SUMS) || exit 1
```

For Qwen3.5-4B set `model=Qwen3.5-4B` and use the 4B repository and variant. For InternVL3-2B set `model=InternVL3-2B` and use the InternVL repository and variant. [Hugging Face CLI installation](https://huggingface.co/docs/huggingface_hub/guides/cli)

Start one RKLLM3 server in a separate terminal, using the same settings from the download. Loading the model can take over 35 seconds on the Pi.

```bash
size=384
image_start='<|vision_start|>'
image_end='<|vision_end|>'
image_content='<|image_pad|>'
if [ "$model" = InternVL3-2B ]; then
  size=448
  image_start='<img>'
  image_end='</img>'
  image_content='<IMG_CONTEXT>'
fi

cd "$work/models/$variant" || exit 1
rkllm3-server --host 127.0.0.1 --port 8080 --alias "$model" \
  --model "${model}-llm.rknn" --weight "${model}-llm.weight" \
  --vocab "${model}-llm.tokenizer.gguf" --embed "${model}-llm.embed.bin" \
  --model2 "${model}-vision.rknn" --weight2 "${model}-vision.weight" \
  --img-start "$image_start" --img-end "$image_end" --img-content "$image_content" \
  --img-width "$size" --img-height "$size" \
  --reasoning off --reasoning-format deepseek --ctx-size 4096 --n-predict 96
```

From another terminal, check readiness and try a text request. Match `model` to the server alias. [RKLLM3 Server manual](https://github.com/airockchip/rknn3-toolkit/blob/main/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf)

```bash
curl -fsS http://127.0.0.1:8080/health
curl -fsS http://127.0.0.1:8080/v1/models
curl -fsS http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"Qwen3.5-2B","messages":[{"role":"user","content":"请用中文打个招呼。"}],"max_tokens":64}'
```

The native `eai182x` providers require a Whisplay build with EAI182X-M2 support (developed on `support/EAI182X-M2`). In its `.env` set the following values and swap in your chosen model alias. Restart Whisplay, ask a short question, then take a photo and ask about something visible in it. With both providers set to `eai182x` and the same alias, Whisplay attaches the photo to the next question.

```dotenv
LLM_SERVER=eai182x
VISION_SERVER=eai182x
ENABLE_CAMERA=true
EAI182X_API_BASE_URL=http://127.0.0.1:8080/v1
EAI182X_LLM_MODEL=Qwen3.5-2B
EAI182X_CONTEXT_SIZE=4096
EAI182X_ENABLE_TOOLS=false
```

You can also connect Whisplay's OpenAI-compatible chat provider to the RKLLM3 server. `local` is a placeholder for the client when the loopback server has no API key.

```dotenv
LLM_SERVER=openai
OPENAI_API_BASE_URL=http://127.0.0.1:8080/v1
OPENAI_API_MODE=chat-completions
OPENAI_LLM_MODEL=Qwen3.5-2B
OPENAI_API_KEY=local
```

## Install Qwen3-ASR-0.6B

For either speech model, install the demo build dependencies and get Rockchip's model zoo. Run this setup once if you plan to build both speech demos. The SDK's `rk3588` target selects its Linux aarch64 demos. `DISABLE_RGA=ON` builds them for use on the Pi.

```bash
work="$HOME/eai182x"
mkdir -p "$work"
sudo apt install git build-essential cmake ffmpeg alsa-utils
git clone --depth 1 --branch V1.2.0 https://github.com/airockchip/rknn3-model-zoo.git \
  "$work/rknn3-model-zoo"
```

Download the offline ASR variant and build the native demo. Use a short recording to check for a transcript under `text res:` before enabling the provider.

```bash
variant=Qwen3-ASR-0.6B-w4a16-8-offline
hf download RKNNAI/RK182X-ASR-Qwen3-ASR-0.6B --revision v1.1.0 \
  --include "$variant/**" --local-dir "$work/models"
(cd "$work/models/$variant" && sha256sum -c SHA256SUMS) || exit 1

cd "$work/rknn3-model-zoo" || exit 1
DISABLE_RGA=ON bash build-linux.sh -t rk3588 -a aarch64 -d Qwen3_ASR
cd install/rk3588_linux_aarch64/rknn_Qwen3_ASR_demo || exit 1
ffmpeg -i /path/to/question.wav -ac 1 -ar 16000 -c:a pcm_s16le "$work/asr-test.wav"
prefix="$work/models/$variant/Qwen3-ASR-0.6B"
timeout 90 ./rknn_qwen3_asr_demo \
  "$prefix-encoder.rknn" "$prefix-encoder.weight" \
  "$prefix-llm.rknn" "$prefix-llm.weight" \
  "$prefix-llm.tokenizer.gguf" "$prefix-llm.embed.bin" 0xff 0xff "$work/asr-test.wav"
```

Set the paths in `.env` to match your installation. The demo loads its models for each completed recording. [Qwen3-ASR model](https://www.modelscope.cn/models/RKNNAI/RK182X-ASR-Qwen3-ASR-0.6B) · [Rockchip ASR demo](https://github.com/airockchip/rknn3-model-zoo/tree/V1.2.0/examples/Qwen3_ASR)

```dotenv
ASR_SERVER=eai182x
EAI182X_ASR_BINARY=/home/pi/eai182x/rknn3-model-zoo/install/rk3588_linux_aarch64/rknn_Qwen3_ASR_demo/rknn_qwen3_asr_demo
EAI182X_ASR_MODEL_DIR=/home/pi/eai182x/models/Qwen3-ASR-0.6B-w4a16-8-offline
```

## Qwen3-TTS-1.7B on RK1828 (unavailable on the tested stack)

**Use Piper on the Pi 5 CPU for offline Mandarin speech synthesis with RKNN3 1.2.0.** The official Qwen3-TTS-12Hz-1.7B-Base `v1.1.0` model and Model Zoo V1.2.0 demo failed on the EAI182X-M2 with RKNN3 runtime and card firmware 1.2.0. The failure reproduced with TTS running alone, at 1,896 MB of 5,120 MB card memory. All 12 model files used by the demo passed their published SHA256 checks. [Piper setup](#run-services-on-the-pi-cpu)

Talker completed prefill, then the built-in sampler failed before the first codec token. The demo stayed in its completion wait after reporting `TALKER Error occurred during inference`. A host-side sampler generated the first token on the same hardware, but the subsequent Code Predictor still failed and no WAV was produced. Rockchip's issue tracker records the same initial failure. [Rockchip issue #34](https://github.com/airockchip/rknn3-model-zoo/issues/34)

The official 0.6B Base variant also failed at the first Talker inference when tested alone on the same 1.2.0 stack. The process timed out without a WAV. [Qwen3-TTS-0.6B model card](https://huggingface.co/RKNNAI/RK182X-TTS-Qwen3-TTS-12Hz-0.6B-Base)

The model card lists Runtime 1.1.0 as the validated version. A complete 1.1.0 stack remains unverified on the Pi 5. Swapping just the client library to 1.1.0 caused a protocol fingerprint mismatch with the 1.2.0 transfer proxy. Use matching runtime components when testing another version. [Qwen3-TTS model card](https://huggingface.co/RKNNAI/RK182X-TTS-Qwen3-TTS-12Hz-1.7B-Base/tree/v1.1.0)

The commands below are for reproducing the test or verifying a different runtime and model combination. Complete the speech demo build setup in the ASR section first.

```bash
work="$HOME/eai182x"
variant=Qwen3-TTS-12Hz-1.7B-Base-w4a16-8
hf download RKNNAI/RK182X-TTS-Qwen3-TTS-12Hz-1.7B-Base --revision v1.1.0 \
  --include "$variant/**" --local-dir "$work/models"
(cd "$work/models/$variant" && sha256sum -c SHA256SUMS) || exit 1

cd "$work/rknn3-model-zoo" || exit 1
DISABLE_RGA=ON bash build-linux.sh -t rk3588 -a aarch64 -d Qwen3_TTS

# The V1.2.0 demo expects flat, unprefixed model filenames.
mkdir -p "$work/models/tts-demo"
for file in "$work/models/$variant"/*/Qwen3-TTS-12Hz-1.7B-Base-*; do
  name=${file##*/}
  case "$name" in
    *.rknn|*.weight|*.bin|*tokenizer.json)
      ln -sfn "$file" "$work/models/tts-demo/${name#Qwen3-TTS-12Hz-1.7B-Base-}"
      ;;
  esac
done

cd install/rk3588_linux_aarch64/rknn_Qwen3_TTS_demo || exit 1
out=$(mktemp -d)
timeout 120 ./rknn_qwen3_tts_demo "$work/models/tts-demo" girl_base "$out" '你好。' &&
  test -s "$out/output.wav" && aplay "$out/output.wav"
```

[Qwen3-TTS model](https://www.modelscope.cn/models/RKNNAI/RK182X-TTS-Qwen3-TTS-12Hz-1.7B-Base) · [Rockchip TTS demo](https://github.com/airockchip/rknn3-model-zoo/tree/V1.2.0/examples/Qwen3_TTS)

Set the card TTS provider only after the native demo returns successfully and produces a playable WAV.

```dotenv
TTS_SERVER=eai182x
EAI182X_TTS_ENGINE=qwen3
EAI182X_TTS_BINARY=/home/pi/eai182x/rknn3-model-zoo/install/rk3588_linux_aarch64/rknn_Qwen3_TTS_demo/rknn_qwen3_tts_demo
EAI182X_TTS_MODEL_DIR=/home/pi/eai182x/models/tts-demo
EAI182X_TTS_SPEAKER=girl_base
```

## Run English TTS with VITS LJSpeech

The Rockchip VITS demo generated a 5.10-second, 22,050 Hz mono WAV in 0.77 seconds of inference on Pi 5 with RKNN3 1.2.0. It used official LJSpeech example assets converted with Toolkit 1.2.0. The demo also documents the English VCTK multi-speaker model. These steps install the native demo used by the Whisplay VITS provider. [Rockchip VITS example](https://github.com/airockchip/rknn3-model-zoo/tree/V1.2.0/examples/vits)

On a machine with [RKNN3 Toolkit 1.2.0](https://github.com/airockchip/rknn3-toolkit/tree/v1.2.0) and the V1.2.0 Model Zoo, download and convert the VITS example. The `rk1820` target is used for these model files on the RK1828.

```bash
(cd examples/vits/model && bash download_model.sh)
cd examples/vits/python || exit 1
python convert_step1.py ../model/vits_ljs_step1_slid.onnx rk1820 fp
python convert_step2.py ../model/vits_ljs_step2_slid.onnx rk1820 fp
```

Copy the four `vits_ljs_*_slid_fp.rknn` and `vits_ljs_*_slid_fp.weight` files to `$HOME/eai182x/models/vits` on the Pi. From the V1.2.0 Model Zoo checkout on the Pi, build and run its C++ demo. The `cstring` compiler flag supplies the header required by `strlen` with the tested Pi compiler.

```bash
DISABLE_RGA=ON CXXFLAGS="-include cstring" bash build-linux.sh -t rk3588 -a aarch64 -d vits
cd install/rk3588_linux_aarch64/rknn_vits_demo || exit 1
models="$HOME/eai182x/models/vits"
LD_LIBRARY_PATH="$PWD/lib" ./rknn_vits_demo \
  --step1_model "$models/vits_ljs_step1_slid_fp.rknn" \
  --step1_weight "$models/vits_ljs_step1_slid_fp.weight" \
  --step2_model "$models/vits_ljs_step2_slid_fp.rknn" \
  --step2_weight "$models/vits_ljs_step2_slid_fp.weight" \
  --text 'Hello! This is an offline speech synthesis test.' \
  --output "$PWD/vits-test.wav"
aplay "$PWD/vits-test.wav"
```

With a Whisplay build containing the VITS integration, set the following values in `.env` and restart Whisplay. VITS LJSpeech speaks English. Existing configurations with Qwen-specific `EAI182X_TTS_BINARY`, `EAI182X_TTS_MODEL_DIR`, or `EAI182X_TTS_SPEAKER` keep using the Qwen3 demo until you explicitly select VITS.

```dotenv
TTS_SERVER=eai182x
EAI182X_TTS_ENGINE=vits
EAI182X_VITS_BINARY=/home/pi/eai182x/rknn3-model-zoo/install/rk3588_linux_aarch64/rknn_vits_demo/rknn_vits_demo
EAI182X_VITS_MODEL_DIR=/home/pi/eai182x/models/vits
```

## Run ASR and TTS on the card with Ollama on the Pi

This combination passed a Whisplay smoke test on Pi 5 and RK1828 with RKNN3 1.2.0. A recorded Mandarin question went through Qwen3-ASR on the card, Gemma 4 answered in English on the Pi CPU, and VITS returned a 22,050 Hz mono WAV. Ollama reported 100% CPU and a 2,048-token context.

Install [Qwen3-ASR](#install-qwen3-asr-06b) and [VITS LJSpeech](#run-english-tts-with-vits-ljspeech) and keep the model paths from those sections. Start a local Ollama that supports Gemma 4 and run `ollama pull gemma4:e2b`. If you previously ran RKLLM3 Server for chat, stop its model service to release card memory for speech. Set the Ollama endpoint to the local port you actually use.

```dotenv
ASR_SERVER=eai182x
LLM_SERVER=ollama
TTS_SERVER=eai182x
EAI182X_TTS_ENGINE=vits
OLLAMA_ENDPOINT=http://127.0.0.1:11434
OLLAMA_MODEL=gemma4:e2b
OLLAMA_ENABLE_TOOLS=false
ENABLE_THINKING=false
SYSTEM_PROMPT="You are an offline voice assistant. Understand the user's language and reply in concise spoken English."
```

## Run services on the Pi CPU

- **Chat with Ollama**. Install Ollama for ARM64, start the local service, run `ollama pull gemma4:e2b`, and set `LLM_SERVER=ollama`, `OLLAMA_ENDPOINT=http://127.0.0.1:11434`, and `OLLAMA_MODEL=gemma4:e2b` in Whisplay. [Ollama Linux installation](https://docs.ollama.com/linux) · [Gemma 4](https://ollama.com/library/gemma4:e2b)
- **ASR with Zipformer**. Install the Python runtime and a model following the Zipformer guide, then set `ASR_SERVER=zipformer`. The small bilingual pack supports Chinese and English. [Zipformer setup](ASR-Zipformer) · [Small bilingual model](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-streaming-zipformer-small-bilingual-zh-en-2023-02-16.tar.bz2)
- **TTS with Piper**. Extract the ARM64 binary and put the voice's `.onnx` and matching `.onnx.json` together. Set `TTS_SERVER=piper`, `PIPER_BINARY_PATH` to the executable, and `PIPER_MODEL_PATH` to the voice's `.onnx` file. [Piper ARM64 release](https://github.com/rhasspy/piper/releases/tag/2023.11.14-2) · [Chinese Huayan voice](https://huggingface.co/rhasspy/piper-voices/tree/v1.0.0/zh/zh_CN/huayan/medium)
