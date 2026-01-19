# STT Tool - Speech-to-Text MCP Tool

[![MCP Tool](https://img.shields.io/badge/MCP-Tool-blue)](https://github.com/modelcontextprotocol)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Mac%20%7C%20Linux-green)]()
[![Auto-Install](https://img.shields.io/badge/Dependencies-Auto--Install-brightgreen)]()

## Overview

The STT (Speech-to-Text) tool enables AI agents to receive voice input from users via microphone recording or audio file transcription. It's the companion to the TTS tool, enabling full bidirectional voice communication between AI and users.

## Features

- **🎤 Microphone Recording** - Record user voice with automatic speech detection
- **📁 File Transcription** - Transcribe existing audio files (mp3, wav, m4a, ogg, flac, webm)
- **🔊 Voice Activity Detection** - Intelligent speech start/end detection using WebRTC VAD
- **☁️ Cloud Transcription** - OpenAI Whisper API for best accuracy
- **💻 Local Transcription** - faster-whisper for offline/private use (auto-falls back to CPU if CUDA unavailable)
- **⏱️ Flexible Timeouts** - Configure overall, initial silence, and post-speech silence timeouts
- **🔄 Indefinite Wait** - Wait forever for user response (when user is away)
- **🐛 Debug Features** - Save audio recordings and transcripts to files
- **📦 Auto-Installation** - Dependencies are installed automatically on first use

## Installation

**No manual installation required!** Dependencies are automatically installed on first use:

| Dependency | Installed When | Package |
|------------|----------------|---------|
| sounddevice | First `listen` or `list_input_devices` call | `sounddevice` |
| numpy | First `listen` or `list_input_devices` call | `numpy` |
| webrtcvad | First `listen` or `list_input_devices` call | `webrtcvad-wheels` |
| openai | First cloud transcription | `openai` |
| faster-whisper | First `use_local_model: true` call | `faster-whisper` |

For manual installation:

```bash
# Core dependencies
pip install sounddevice numpy webrtcvad-wheels

# Cloud transcription (OpenAI Whisper API)
pip install openai

# Local transcription (faster-whisper)
pip install faster-whisper
```

## Quick Start

### Basic Voice Input

```json
{
  "input": {
    "operation": "listen",
    "timeout_seconds": 60,
    "silence_timeout_seconds": 2.0,
    "tool_unlock_token": "<token>"
  }
}
```

### Wait Indefinitely for User

Perfect for when the user might be away:

```json
{
  "input": {
    "operation": "listen",
    "timeout_seconds": 0,
    "initial_silence_timeout_seconds": 0,
    "tool_unlock_token": "<token>"
  }
}
```

### Use Local Model (No API Key Needed)

```json
{
  "input": {
    "operation": "listen",
    "use_local_model": true,
    "local_model_size": "small",
    "tool_unlock_token": "<token>"
  }
}
```

### Transcribe a File

```json
{
  "input": {
    "operation": "transcribe_file",
    "audio_file_path": "C:/recordings/meeting.mp3",
    "language": "en",
    "tool_unlock_token": "<token>"
  }
}
```

## Operations

| Operation | Description |
|-----------|-------------|
| `readme` | Get documentation and unlock token |
| `listen` | Record from microphone until speech ends, then transcribe |
| `transcribe_file` | Transcribe an existing audio file |
| `list_input_devices` | List available microphones with IDs |
| `stop_listening` | Stop an active recording session |
| `get_status` | Check if currently recording/processing |

## Parameters

### Recording Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `timeout_seconds` | int | 60 | Max recording time (0 = indefinite) |
| `silence_timeout_seconds` | float | 2.0 | Silence duration to end recording after speech |
| `initial_silence_timeout_seconds` | int | 30 | Max wait for first speech (0 = indefinite) |
| `min_speech_duration_seconds` | float | 0.5 | Minimum speech before silence ends recording |
| `input_device` | string | null | Microphone device ID or name substring |
| `vad_aggressiveness` | int | 2 | VAD sensitivity 0-3 (higher = more aggressive) |

### Transcription Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `language` | string | null | Language hint (ISO-639-1 code like 'en', 'es', 'fr') |
| `use_local_model` | bool | false | Use local faster-whisper instead of OpenAI |
| `local_model_size` | string | "base" | Model: tiny, base, small, medium, large-v3, turbo |
| `openai_api_key` | string | null | API key (if not using env/config) |

### Debug Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `save_audio_to_file` | string | Path to save recorded audio as WAV |
| `save_transcript_to_file` | string | Path to save transcript as text |

## Response Format

### Successful Transcription

```json
{
  "status": "success",
  "transcript": "Hello, this is what the user said.",
  "duration_seconds": 3.5,
  "language_detected": "en",
  "engine_used": "openai_whisper",
  "audio_saved_to": "C:/temp/recording.wav",
  "transcript_saved_to": "C:/temp/recording.txt"
}
```

### Timeout (No Speech)

```json
{
  "status": "timeout",
  "message": "No speech detected within timeout period",
  "waited_seconds": 30
}
```

### Recording Stopped

```json
{
  "status": "stopped",
  "message": "Recording was stopped by user request"
}
```

### Get Status Response

```json
{
  "status": "recording",
  "is_recording": true,
  "session_id": "rec_1234567890",
  "elapsed_seconds": 5.2,
  "speech_detected": true
}
```

## Use Cases

### 1. Interactive Voice Commands

```json
{
  "input": {
    "operation": "listen",
    "timeout_seconds": 10,
    "silence_timeout_seconds": 1.5,
    "initial_silence_timeout_seconds": 5,
    "tool_unlock_token": "<token>"
  }
}
```

### 2. User Away - Wait for Return

```json
{
  "input": {
    "operation": "listen",
    "timeout_seconds": 0,
    "initial_silence_timeout_seconds": 0,
    "use_local_model": true,
    "tool_unlock_token": "<token>"
  }
}
```

The agent can display a notification via TTS, popup, or other means that it's waiting for input.

### 3. Provide API Key Directly

```json
{
  "input": {
    "operation": "listen",
    "openai_api_key": "sk-...",
    "timeout_seconds": 30,
    "tool_unlock_token": "<token>"
  }
}
```

### 4. Debug Recording Issues

```json
{
  "input": {
    "operation": "listen",
    "save_audio_to_file": "C:/temp/debug.wav",
    "save_transcript_to_file": "C:/temp/debug.txt",
    "tool_unlock_token": "<token>"
  }
}
```

## Transcription Engines

### OpenAI Whisper API (Default)

- **Accuracy**: Best in class
- **Cost**: ~$0.006/minute
- **Languages**: 97+ languages
- **API Key Sources** (in priority order):
  1. `openai_api_key` parameter (directly in call)
  2. `OPENAI_API_KEY` environment variable
  3. Config file (`settings[0].api_keys.OPENAI_API_KEY`)

### Local faster-whisper

- **Privacy**: No data leaves your machine
- **Cost**: Free
- **GPU**: Automatically uses CUDA if available, falls back to CPU
- **Models**: tiny (fastest) → base → small → medium → large-v3/turbo (most accurate)

| Model | Parameters | Speed | Accuracy |
|-------|-----------|-------|----------|
| tiny | 39M | Fastest | Good for quick commands |
| base | 74M | Fast | Good balance |
| small | 244M | Moderate | Better accuracy |
| medium | 769M | Slower | High accuracy |
| large-v3 | 1550M | Slowest | Best accuracy |
| turbo | 809M | Fast | Optimized large model |

## Voice Activity Detection

The tool uses WebRTC VAD for intelligent speech detection:

1. **Waiting**: Listens for any speech to start recording
2. **Recording**: Captures audio while speech is detected
3. **Silence Detection**: Ends recording after `silence_timeout_seconds` of silence

```
Aggressiveness 0: Least aggressive (catches more speech, more false positives)
Aggressiveness 1: Moderate
Aggressiveness 2: Default (good balance)
Aggressiveness 3: Most aggressive (may miss soft speech)
```

## Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| Windows | ✅ Full | Primary development platform |
| macOS | ✅ Supported | Requires microphone permissions |
| Linux | ✅ Supported | Works with PulseAudio/ALSA |

## CUDA / GPU Support

The local transcription engine (faster-whisper) automatically:
1. Checks if CUDA is available
2. Tests that CUDA actually works
3. Falls back to CPU if CUDA fails (e.g., driver mismatch)

No manual configuration needed - it just works!

## Tips for Best Results

1. **Use a good microphone** - USB headsets or dedicated mics work best
2. **Minimize background noise** - VAD helps but quiet environments are better
3. **Speak clearly** - Normal pace, don't speak too fast
4. **Set appropriate timeouts** - Shorter for commands, longer for dictation
5. **Use language hints** - Improves accuracy when you know the expected language
6. **Use "small" model** - Best balance of speed and accuracy for local transcription

## Related Tools

- **TTS (chrome_browser)** - Text-to-Speech for speaking to users
- **user** - UI popups and notifications
- **system** - System-level operations including audio device management

## License

Proprietary - © 2025 Christopher Nathan Drake. All rights reserved.
