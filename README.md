<div align="center">

# Voice Agent

**Talk to it in English or Hindi, interrupt it mid-sentence, and let it manage your calendar.**

A local, real-time voice assistant in Python that orchestrates three specialised providers — Deepgram for speech recognition, Llama 3.3 70B on Nebius for reasoning and tool use, and ElevenLabs for speech synthesis.

<img src="docs/demo.gif" width="520" alt="The Voice Agent web UI: an orb changes as the agent listens, thinks and speaks, with a live transcript of someone booking and then moving a session">

<sub>The local web UI, recorded with sample text.</sub>

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Deepgram nova-3](https://img.shields.io/badge/Speech_to_text-Deepgram_nova--3-13EF93)
![Llama 3.3 70B](https://img.shields.io/badge/LLM-Llama_3.3_70B-7C3AED)
![ElevenLabs Flash v2.5](https://img.shields.io/badge/Text_to_speech-ElevenLabs_Flash_v2.5-111111)

[Features](#features) &nbsp;&nbsp; [Architecture](#architecture) &nbsp;&nbsp; [Quick start](#quick-start) &nbsp;&nbsp; [Google Calendar](#connect-google-calendar) &nbsp;&nbsp; [Configuration](#configuration) &nbsp;&nbsp; [Limitations](#current-limitations) &nbsp;&nbsp; [Troubleshooting](#troubleshooting)

</div>

## Overview

Voice Agent is configured by default as an education counsellor for Indian students, but its role, tone and rules live in one prompt file, so it can be adapted to another use case without changing the voice pipeline.

It runs locally using your microphone and speaker. An optional local web page shows the agent's state and a live transcript. Google Calendar integration is optional: without it, the agent can still hold a conversation, but calendar requests will fail with a spoken error.

| Stage | Provider | Role |
|---|---|---|
| Speech to text | Deepgram `nova-3` | Streaming transcription |
| Reasoning and tools | Llama 3.3 70B on Nebius | Replies, language handling and calendar actions |
| Text to speech | ElevenLabs Flash v2.5 | Streaming spoken replies |
| Calendar | Google Calendar API | Create, find, update and delete events |

## Features

- **Barge-in interruption** — start speaking while the agent is talking and it stops, clears the pending reply and listens to the new request.
- **English and Hindi** — detects the language of each message, including Hindi written in Latin letters such as "kal kitne baje", and replies in the matching language.
- **Voice-controlled calendar** — book, move and cancel Google Calendar events by speaking. It remembers the most recent event, so follow-ups such as "make it 5 PM instead" work.
- **Streaming English replies** — speech begins sentence by sentence while the model is still generating the rest of the answer.
- **Failure recovery** — asks you to repeat yourself when speech is detected without a usable transcript, retries failed model and voice-service requests, and announces when the model is unavailable.
- **Live local UI** — shows whether the agent is listening, thinking or speaking, together with the conversation transcript.
- **Session records** — saves each conversation locally as JSON when the agent stops.

### Try saying

| Say | What happens |
|---|---|
| "What specializations exist under B.Tech Computer Science?" | Answers out loud |
| "Schedule a counseling session tomorrow at 3 PM." | Creates the event |
| "Move it to 5." | Updates the event it just created |
| "मेरी मीटिंग रद्द कर दो।" | Cancels it and confirms in Hindi |

## Architecture

```mermaid
flowchart LR
    Mic([Microphone]) --> Barge{Barge-in<br/>detector}
    Mic --> STT[Deepgram<br/>streaming STT]
    Barge -. interrupt .-> Speaker([Speaker])
    STT --> Lang{Language<br/>detection}
    Lang --> LLM[Llama 3.3 70B<br/>on Nebius]
    LLM -- streamed answer --> Split[Sentence<br/>splitter]
    Split --> TTS[ElevenLabs<br/>streaming TTS]
    TTS --> Speaker
    LLM -- tagged tool call --> Parser[Tool-call<br/>parser]
    Parser --> Cal[Google Calendar]
    Cal -- actual result --> Confirm[Confirmation<br/>template]
    Confirm --> TTS
    LLM -. events .-> UI[Local web UI]
    LLM -. transcript .-> Session[Session JSON]
```

### Turn-taking and interruption

While the agent is speaking or processing a reply, microphone audio is checked in 20 ms frames. Three consecutive frames above the configured loudness threshold — roughly 60 ms of sustained loud audio — trigger an interruption. The current reply is cancelled, queued speech is cleared and the new audio is sent to Deepgram.

This is deliberately simple RMS-based detection rather than semantic voice-activity detection. It is fast and predictable, but it can be triggered by loud background noise, so headphones are recommended.

### Streaming replies

For English, model output is split into sentences and sent to ElevenLabs as soon as each sentence is complete. The agent therefore starts speaking before the full answer has been generated.

Hindi replies currently wait for the complete model response before synthesis. If the model answers a Hindi request in English, the reply is translated before it is spoken. This keeps the Hindi path more reliable, at the cost of higher first-audio latency than English.

### Calendar tool calls

The model requests a calendar action by emitting one tagged line inside its streamed response:

```text
<tool>{"name": "create_calendar_event", "args": {"title": "Counseling", "start_iso": "2026-01-15T15:00:00+05:30"}}</tool>
```

The parser intercepts that line in the stream, so it is never read aloud. After Google Calendar responds, the spoken confirmation is generated from a fixed template using the actual API result. The agent therefore confirms what was really saved — or reports that the action failed — instead of letting the model claim success on its own.

```mermaid
sequenceDiagram
    participant You
    participant Agent
    participant Calendar
    You->>Agent: Schedule a session tomorrow at 3
    Agent->>Calendar: create_calendar_event
    Calendar-->>Agent: Event created
    Agent->>You: Done. I've added it for 3 PM.
    You->>Agent: Wait, make it 5
    Note over Agent: Stops speaking immediately
    Agent->>Calendar: update_calendar_event
    Calendar-->>Agent: Event updated
    Agent->>You: Updated. It is now at 5 PM.
```

## Quick start

### Prerequisites

- Python **3.12**
- A microphone and speaker; headphones are strongly recommended
- API keys for [Deepgram](https://console.deepgram.com), [Nebius](https://studio.nebius.com) and [ElevenLabs](https://elevenlabs.io)

> [!IMPORTANT]
> Python 3.13 and newer are not supported yet. The agent uses `audioop`, which was removed from Python in 3.13.

### 1. Install PortAudio

PortAudio handles microphone and speaker access.

```bash
brew install portaudio            # macOS
sudo apt install portaudio19-dev  # Ubuntu or Debian
```

### 2. Clone and install

```bash
git clone https://github.com/bibhanshuraj19/VoiceAgent.git
cd VoiceAgent
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure API keys

Copy the example environment file:

```bash
cp .env.examples .env
```

Then fill in these values:

| Key | Where it comes from |
|---|---|
| `DEEPGRAM_API_KEY` | Deepgram console |
| `NEBIUS_API_KEY` | Nebius console |
| `ELEVENLABS_API_KEY` | ElevenLabs account settings |
| `ELEVENLABS_VOICE_ID` | The ID of a voice in your ElevenLabs library |

Never commit your completed `.env` file.

### 4. Run the agent

```bash
python main.py
```

Wait for the greeting, then start talking. Open the local web UI at **http://127.0.0.1:8765**. Press `Ctrl+C` to stop the agent.

> [!TIP]
> Use headphones. Without them, the microphone may hear the agent's own voice and treat it as an interruption.

## Connect Google Calendar

Calendar access is optional. To enable booking, moving and cancelling events:

1. In [Google Cloud Console](https://console.cloud.google.com), create a project and enable the **Google Calendar API**.
2. Configure the OAuth consent screen and add yourself as a test user.
3. Create an **OAuth client ID** of type *Web application*, with `https://developers.google.com/oauthplayground` as an authorized redirect URI.
4. In the [OAuth Playground](https://developers.google.com/oauthplayground), open settings, enable **Use your own OAuth credentials**, and enter the client ID and secret.
5. Authorize the scope `https://www.googleapis.com/auth/calendar.events`, then exchange the authorization code for tokens.
6. Add the resulting values to `.env`:

```ini
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GOOGLE_REFRESH_TOKEN=...
GOOGLE_CALENDAR_TIMEZONE=Asia/Kolkata
```

Treat the client secret and refresh token like passwords.

## Customize the agent

The agent's greeting, role, tone and safety rules are defined in [`prompts.py`](prompts.py). Editing that file changes what the assistant is for without changing the speech pipeline.

The default prompt and clock use Indian time. To run it in another timezone, update `+05:30` and `Asia/Kolkata` in the prompt configuration as well as `GOOGLE_CALENDAR_TIMEZONE` in `.env`.

## Configuration

The defaults are intended to work without tuning. Change them in `.env` when your microphone, room or speaking style requires it.

| Setting | Default | What it does |
|---|---:|---|
| `BARGE_IN_ENABLED` | `true` | Enables interruption while the agent is busy |
| `BARGE_IN_RMS_THRESHOLD` | `950` | Loudness required to interrupt |
| `BARGE_IN_FRAMES_REQUIRED` | `3` | Consecutive loud 20 ms frames required |
| `DEEPGRAM_ENDPOINTING_MS` | `600` | Pause length that ends your turn |
| `NO_TRANSCRIPT_NUDGE_SECONDS` | `4.0` | Wait before asking you to repeat yourself |
| `VOICE_UI_ENABLED` | `true` | Enables the local web page |
| `VOICE_UI_PORT` | `8765` | UI port; tries the next 19 ports if this one is taken |

If the agent interrupts itself, raise `BARGE_IN_RMS_THRESHOLD`. If it ignores genuine interruptions, lower it. If it starts answering before you have finished speaking, raise `DEEPGRAM_ENDPOINTING_MS`.

<details>
<summary><b>Model and timeout settings</b></summary>

<br>

| Setting | Default |
|---|---|
| `DEEPGRAM_STT_MODEL` | `nova-3` |
| `DEEPGRAM_STT_LANGUAGE` | `multi` |
| `NEBIUS_BASE_URL` | `https://api.studio.nebius.com/v1/` |
| `NEBIUS_LLM_MODEL` | `meta-llama/Llama-3.3-70B-Instruct` |
| `NEBIUS_LLM_TEMPERATURE` | `0.3` — also the maximum used for replies |
| `NEBIUS_LLM_MAX_TOKENS` | `320` — replies are capped at 260 |
| `NEBIUS_REQUEST_TIMEOUT` | `30.0` |
| `ELEVENLABS_TTS_MODEL` | `eleven_flash_v2_5` |
| `ELEVENLABS_OUTPUT_FORMAT` | `pcm_16000` |
| `ELEVENLABS_LATENCY_MODE` | `3` |
| `LLM_FIRST_TOKEN_TIMEOUT` | `6.0` |
| `LLM_CONNECT_RETRY_ATTEMPTS` | `1` |
| `TTS_CONNECT_RETRY_ATTEMPTS` | `1` |
| `TOOL_TIMEOUT_SECONDS` | `8.0` |

</details>

## Project layout

```text
main.py          Starts the agent
prompts.py       Greeting, role and system prompt
AGENT/           Main loop, settings and language detection
AUDIO/           Microphone and speaker handling
STT/             Deepgram streaming
LLM/             Nebius client, tool-call parser and confirmations
TTS/             ElevenLabs streaming and sentence splitting
CALENDAR/        Create, find, update and delete events
SESSION/         Conversation persistence
UI/              Local web page and live event stream
```

Each conversation is saved as JSON in `Zessions/` when the agent stops. That folder is ignored by Git because it contains what people said.

## Privacy and data handling

This is a local application, but it is not an offline one:

- Microphone audio is sent to Deepgram for transcription.
- Transcripts and prompts are sent to Nebius for model inference.
- Reply text is sent to ElevenLabs for speech synthesis.
- Calendar requests are sent to Google when Calendar integration is enabled.
- API keys and OAuth credentials stay in your local `.env` file.
- Conversation records are saved locally in `Zessions/` and ignored by Git.

Review each provider's data-retention terms before using the agent for sensitive conversations.

## Current limitations

- **Local desktop use only.** There is no telephony integration, hosted deployment or multi-user server.
- **Python 3.12 only**, because the audio code depends on `audioop`.
- **Headphones are recommended.** RMS-based interruption can false-trigger on loud background noise or speaker echo and may miss quiet speech.
- **Hindi is not sentence-streamed yet**, so Hindi replies generally take longer to start speaking than English replies.
- **Calendar setup is manual** and currently defaults to the `Asia/Kolkata` timezone.
- **Third-party APIs are required.** Provider availability, latency and usage costs depend on Deepgram, Nebius and ElevenLabs.
- **No benchmark results are published yet.** End-to-end latency will vary with network conditions and provider response times.

## Troubleshooting

| Problem | Try this |
|---|---|
| `No module named 'audioop'` | You are using Python 3.13 or newer. Switch to Python 3.12. |
| `pyaudio` will not install | Install PortAudio first, then reinstall the Python requirements. |
| `DEEPGRAM_API_KEY is required` | `.env` is missing, or that value is empty. |
| The agent interrupts itself | Use headphones, or raise `BARGE_IN_RMS_THRESHOLD`. |
| The agent ignores interruptions | Lower `BARGE_IN_RMS_THRESHOLD`, or reduce `BARGE_IN_FRAMES_REQUIRED`. |
| The agent answers before you finish | Raise `DEEPGRAM_ENDPOINTING_MS`. |
| The agent does not hear quiet speech | Move closer to the microphone and check the operating system's input level. |
| "Missing Google Calendar credentials" | Complete the [Google Calendar setup](#connect-google-calendar). |
| The web UI does not open on port 8765 | Check the terminal output; the agent tries the next 19 ports when 8765 is occupied. |

## License

MIT. Built by [Bibhanshu Raj](https://raj-gg.vercel.app).
