# TARA AI – Personal AI Desktop Assistant

TARA AI is a Python-based personal desktop assistant that uses Google Gemini for conversational responses through voice interaction. The project is actively being developed on Windows.

> **Project status:** Working voice-assistant prototype; custom wake-word training is in progress.

## Working Features

- Microphone-based voice input using SpeechRecognition
- Speech-to-text through Google's speech recognition service
- Gemini-powered responses using the `gemini-3.5-flash-lite` model
- Gemini streaming response generation
- Sentence-by-sentence response playback to reduce perceived waiting time
- Telugu text-to-speech using Microsoft Edge TTS (`te-IN-ShrutiNeural`)
- Audio playback using Pygame
- Basic conversational interaction and exit commands

## Wake-Word Development

The next feature is a custom **“Hey TARA”** wake word.

Progress:
- [x] Installed `openwakeword` in the project virtual environment
- [x] Verified `openwakeword` and `onnxruntime` imports
- [x] Downloaded the available pretrained openWakeWord model assets
- [x] Opened the official custom-model training notebook and configured the target phrase
- [ ] Complete custom “Hey TARA” model training
- [ ] Download and validate the trained model
- [ ] Integrate local wake-word detection with the existing voice assistant

The pretrained models downloaded so far do **not** include “Hey TARA”. The custom phrase must be trained and tested before it can be advertised as a working feature. Until then, wake-word activation is not yet implemented in the assistant.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application |
| Google Gemini API | AI response generation |
| SpeechRecognition | Microphone speech recognition |
| Microsoft Edge TTS | Telugu voice output |
| Pygame | Audio playback |
| openWakeWord | Planned local wake-word detection |
| ONNX Runtime | Wake-word model inference |

## Development Environment

- Windows 11
- Python 3.13
- Project virtual environment: `venv`

## Setup

Create and activate a virtual environment, then install the required packages used by the prototype:

```bash
python -m venv venv
venv\\Scripts\\activate
python -m pip install google-genai SpeechRecognition edge-tts pygame pyaudio openwakeword
```

Set the Gemini API key as an environment variable before running the assistant:

**Windows Command Prompt (current session):**
```cmd
set GEMINI_API_KEY=your_api_key
python tara_voice.py
```

Keep your real API key private. Do not commit it to GitHub.

## Roadmap

- [x] Microphone voice input
- [x] Gemini response generation
- [x] Telugu voice output
- [x] Streaming Gemini responses with sentence-wise voice playback
- [ ] Custom “Hey TARA” wake-word activation
- [ ] Computer automation with confirmation for sensitive actions
- [ ] Screen understanding
- [ ] Local conversation memory
- [ ] Web search and productivity tools
- [ ] Desktop dashboard
- [ ] Packaging and release documentation

## Security

- Keep API keys in environment variables.
- Never commit `.env` files, API keys, passwords, or other private credentials.
- Review computer-automation actions carefully and require confirmation for sensitive operations.

## Vision

Build a helpful, intelligent, voice-controlled desktop assistant that makes everyday computer tasks easier.

---

*Built and maintained as an ongoing personal AI project.*
