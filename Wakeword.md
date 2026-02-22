You can use openwakeword to trigger the chatbot with a wake word. This allows you to interact with the chatbot hands-free, making it more convenient to use in various scenarios.

More details can be found in the [openwakeword GitHub repository](https://https://github.com/dscripka/openWakeWord)

### Install openwakeword

Whisplay Chatbot use the openwakeword Python package >= 0.6.0, you can install it using pip:

```bash
pip install openwakeword --break-system-packages
```

The official Raspberry Pi OS image may have an older version of openwakeword, so you may need to upgrade it to the latest version using the command above.

```bash
pip install openwakeword==0.6.0 --break-system-packages --no-deps
```

### download wake word models

You can download the pre-trained wake word models from the openwakeword GitHub repository or use your own custom models. The default wake word is "hey_jarvis", and you can specify multiple wake words if needed.

```bash
python -c "import openwakeword.utils as u; u.download_models()"
```

### Configure Whisplay AI Chatbot to use openwakeword

`.env` file settings:

```bash
## Wake word
# enable wake word detection. This feature depends on the openwakeword, you need to install the openwakeword 0.6.0 or above and set up the wake word models correctly for it to work.
WAKE_WORD_ENABLED=true
# Wake word names (comma-separated) or custom model paths (comma-separated)
WAKE_WORDS=hey_jarvis
# WAKE_WORD_MODEL_PATHS=/path/to/custom.tflite
# Detection threshold and cooldown (seconds)
# WAKE_WORD_THRESHOLD=0.5
# WAKE_WORD_COOLDOWN_SEC=1.5
# Auto listening limits (seconds)
# WAKE_WORD_IDLE_TIMEOUT_SEC=60
# WAKE_WORD_RECORD_MAX_SEC=60
# End conversation keywords (comma-separated, case-insensitive)
# WAKE_WORD_END_KEYWORDS=byebye,goodbye,stop
```

Restart the chatbot after updating the `.env` file, and it will start listening for the specified wake words. When a wake word is detected, the chatbot will become active and ready to respond to your commands or queries. You can adjust the detection threshold, cooldown period, and other parameters by modifying the corresponding environment variables in the `.env` file.

### Note

Once the device is awake, it will play a chime sound to indicate that it is ready to listen. The session will automatically end after a period of inactivity (default is 60 seconds). If voice activity is detected, the session will continue until there is a period of silence (default is 1.5 seconds) or if an end conversation keyword is detected in the user's speech.

The auto listening will start again after the llm answer is finished, you can end the conversation by saying the end conversation keywords (e.g. "byebye", "goodbye", "stop"), or just let it idle until the idle timeout is reached. If end word is detected, the chatbot will sleep after the current response is finished.