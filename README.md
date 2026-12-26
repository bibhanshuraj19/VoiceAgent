<div align="center">

# Voice Agent

**Talk to it in English or Hindi, cut it off mid-sentence, and have it manage your calendar.**

A real-time voice assistant in Python. It is set up as an education counselor for Indian students, and you can make it anything by editing one prompt.

<img src="docs/demo.gif" width="520" alt="The Voice Agent web UI: an orb changes as the agent listens, thinks and speaks, with a live transcript of someone booking and then moving a session">

<sub>The web UI, recorded with sample text.</sub>

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Deepgram nova-3](https://img.shields.io/badge/Speech_to_text-Deepgram_nova--3-13EF93)
![Llama 3.3 70B](https://img.shields.io/badge/LLM-Llama_3.3_70B-7C3AED)
![ElevenLabs Flash v2.5](https://img.shields.io/badge/Text_to_speech-ElevenLabs_Flash_v2.5-111111)

[Quick start](#quick-start) &nbsp;&nbsp; [How it works](#how-it-works) &nbsp;&nbsp; [Google Calendar](#connect-google-calendar) &nbsp;&nbsp; [Settings](#settings) &nbsp;&nbsp; [Troubleshooting](#troubleshooting)

</div>

## What it can do

- **Stop when you interrupt.** Start talking while it speaks and it goes quiet, then answers what you just said.
- **Speak English and Hindi.** It detects the language of each message, including Hindi transcribed in Latin letters, like "kal kitne baje", and replies to match.
- **Book, move and cancel events** in Google Calendar by voice. It remembers the last event, so "make it 5 PM instead" works.
- **Start talking early.** English answers are spoken sentence by sentence while the model is still writing.
- **Recover from problems.** It asks you to repeat if it hears speech but no words, retries failed requests to the model and voice services, and says so out loud when the model is down.
- **Show what it's doing** in a local web page with a live transcript.

### Try saying

| Say | What happens |
|---|---|
| "What specializations exist under B.Tech Computer Science?" | Answers out loud |
| "Schedule a counseling session tomorrow at 3 PM." | Creates the event |
| "Move it to 5." | Updates the event it just made |
| "मेरी मीटिंग रद्द कर दो।" | Cancels it and confirms in Hindi |

## Quick start

You need **Python 3.12**, a microphone, and API keys for [Deepgram](https://console.deepgram.com), [Nebius](https://studio.nebius.com) and [ElevenLabs](https://elevenlabs.io).

> [!IMPORTANT]
> Python 3.13 and newer won't work yet. The agent uses `audioop`, which was removed from Python in 3.13.

**1. Install PortAudio**, which handles the microphone and speaker.

```bash
brew install portaudio            # macOS
sudo apt install portaudio19-dev  # Ubuntu or Debian
```

**2. Get the code and its packages.**

```bash
git clone https://github.com/bibhanshuraj19/VoiceAgent.git
cd VoiceAgent
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**3. Add your keys.** Copy the example file, then fill in the first four values.

```bash
cp .env.examples .env
```

| Key | Where it comes from |
|---|---|
| `DEEPGRAM_API_KEY` | Deepgram console |
| `NEBIUS_API_KEY` | Nebius console |
| `ELEVENLABS_API_KEY` | ElevenLabs account settings |
| `ELEVENLABS_VOICE_ID` | The ID of any voice in your ElevenLabs library |

**4. Run it.**

```bash
python main.py
```

Wait for the greeting, then start talking. Open the web UI at **http://127.0.0.1:8765** and press `Ctrl+C` to stop.

> [!TIP]
> Use headphones. Without them, the microphone can pick up the agent's own voice and treat it as an interruption.

## How it works

```mermaid
flowchart LR
    Mic([Microphone]) --> STT[Deepgram<br/>speech to text]
    STT --> Lang{Language}
    Lang --> LLM[Llama 3.3 70B<br/>on Nebius]
    LLM -- answer --> TTS[ElevenLabs<br/>text to speech]
    LLM -- tool call --> Cal[Google Calendar]
    Cal -- confirmation --> TTS
    TTS --> Out([Speaker])
    Mic -. you interrupt .-> Out
```

**Interruptions.** While the agent is busy, each 20 ms of microphone audio is checked for loudness. Three loud frames in a row cancel the reply, clear the speaker and send your audio to Deepgram.

```mermaid
sequenceDiagram
    participant You
    participant Agent
    participant Calendar
    You->>Agent: Schedule a session tomorrow at 3
    Agent->>Calendar: create_calendar_event
    Calendar-->>Agent: ok
    Agent->>You: Done. I've added...
    You->>Agent: Wait, make it 5
    Note over Agent: Stops speaking at once
    Agent->>Calendar: update_calendar_event
    Calendar-->>Agent: ok
    Agent->>You: Updated. It is now at 5 PM.
```

**Tool calls.** The model asks for a calendar action by writing one tagged line. The parser catches it in the stream, so it is never read aloud:

```text
<tool>{"name": "create_calendar_event", "args": {"title": "Counseling", "start_iso": "2026-01-15T15:00:00+05:30"}}</tool>
```

The spoken confirmation is a fixed template filled with what Google Calendar returned. It tells you what was actually saved, or that it didn't go through.

**Hindi.** Hindi replies and calendar requests are spoken once the full reply is ready. If the model answers a Hindi question in English, the reply is translated first.

## Connect Google Calendar

This is optional. Without it the agent still talks, but calendar requests fail with a spoken error.

1. In [Google Cloud Console](https://console.cloud.google.com), create a project and enable the **Google Calendar API**.
2. Set up the OAuth consent screen and add yourself as a test user.
3. Create an **OAuth client ID** of type *Web application*, with `https://developers.google.com/oauthplayground` as an authorized redirect URI.
4. In the [OAuth Playground](https://developers.google.com/oauthplayground), open the settings, turn on **Use your own OAuth credentials** and paste the client ID and secret.
5. Authorize the scope `https://www.googleapis.com/auth/calendar.events`, then exchange the code for tokens.
6. Put the client ID, client secret and refresh token in `.env`:

```ini
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GOOGLE_REFRESH_TOKEN=...
GOOGLE_CALENDAR_TIMEZONE=Asia/Kolkata
```

## Make it your own

Everything about its personality is in [`prompts.py`](prompts.py): the greeting, what it will talk about, its tone and its safety rules. Change those and you have a different agent.

The prompt and its clock use Indian time. To run it somewhere else, change `+05:30` and `Asia/Kolkata` there as well as `GOOGLE_CALENDAR_TIMEZONE`.

## Settings

The defaults work. Change these in `.env` if you need to.

| Setting | Default | What it does |
|---|---|---|
| `BARGE_IN_ENABLED` | `true` | Lets you interrupt |
| `BARGE_IN_RMS_THRESHOLD` | `950` | How loud you must be to interrupt |
| `BARGE_IN_FRAMES_REQUIRED` | `3` | How many loud frames in a row it takes |
| `DEEPGRAM_ENDPOINTING_MS` | `600` | How long a pause ends your turn |
| `NO_TRANSCRIPT_NUDGE_SECONDS` | `4.0` | Wait before asking you to repeat |
| `VOICE_UI_ENABLED` | `true` | Turns the web page on or off |
| `VOICE_UI_PORT` | `8765` | Tries the next 19 ports if this one is taken |

<details>
<summary><b>Models and timeouts</b></summary>

<br>

| Setting | Default |
|---|---|
| `DEEPGRAM_STT_MODEL` | `nova-3` |
| `DEEPGRAM_STT_LANGUAGE` | `multi` |
| `NEBIUS_BASE_URL` | `https://api.studio.nebius.com/v1/` |
| `NEBIUS_LLM_MODEL` | `meta-llama/Llama-3.3-70B-Instruct` |
| `NEBIUS_LLM_TEMPERATURE` | `0.3` (also the maximum used for replies) |
| `NEBIUS_LLM_MAX_TOKENS` | `320` (replies are capped at 260) |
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
prompts.py       Greeting and system prompt
AGENT/           The main loop, settings and language detection
AUDIO/           Microphone and speaker
STT/             Deepgram streaming
LLM/             Nebius client, tool-call parser, spoken confirmations
TTS/             ElevenLabs streaming and sentence splitting
CALENDAR/        Create, find, update and delete events
SESSION/         Saves each conversation
UI/              Web page and its live event stream
```

Each conversation is saved to `Zessions/` as JSON when you stop the agent. That folder is ignored by Git because it holds what people said.

## Troubleshooting

| Problem | Try this |
|---|---|
| `No module named 'audioop'` | You are on Python 3.13 or newer. Switch to 3.12. |
| `pyaudio` won't install | Install PortAudio first (step 1). |
| `DEEPGRAM_API_KEY is required` | `.env` is missing, or that key is empty. |
| It interrupts itself | Wear headphones, or raise `BARGE_IN_RMS_THRESHOLD`. |
| It ignores your interruptions | Lower `BARGE_IN_RMS_THRESHOLD`. |
| It answers before you finish | Raise `DEEPGRAM_ENDPOINTING_MS`. |
| "Missing Google Calendar credentials" | Finish [connecting Google Calendar](#connect-google-calendar). |

## License

MIT. Built by [Bibhanshu Raj](https://raj-gg.vercel.app).
