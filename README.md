# PLAiR

**Personalized Localized Adaptive Interactive Radio.** Every listener gets their own radio station with two AI hosts. The
hosts play and curate the music, talk between tracks, take requests by voice or text, and know what's on near the listener.

**Status:** in active development. It runs on its own GPU hardware, so it is brought online at plair.live for demos on
request rather than hosted all the time. Built solo by Simon Che de Boer.

The first PLAiR ran on Spotify's APIs and stopped working when Spotify closed them in November 2024. This is the independent
rebuild: the catalog, search, audio pipeline and voices are all in-house.

## What it does

- **Two AI hosts (Jess and Leo):** a tool-calling DJ agent that controls playback, curates the station and answers the
  listener. It runs like a real station, with stings, time checks and talk breaks.
- **Self-hosted voices:** the hosts speak through a local Chatterbox-Turbo engine (`tts_chatterbox/`). It has its own batched
  CUDA-graph decoder and batched vocoder: up to 8 sentences at once, 0.41 s to first audio and about 6.4x real time on one
  Quadro P6000. It replaced ElevenLabs and then an earlier self-hosted Orpheus engine (`tts_server/`). A semantic clip cache
  reuses lines the hosts have already said.
- **Local knowledge (City Pulse):** after one opt-in, the station knows where the listener is and what's on nearby: gigs,
  places, news, weather and air quality. Sources include Google Places, Ticketmaster, news feeds and its own schema.org/iCal
  event crawler. Other listeners only ever see a suburb or a rough distance, never an exact location.
- **Listeners on air:** shoutouts, replies and reviews from listeners go to air, with speech enhancement on recorded voice.
- **Own catalog and search:** AI-generated (Suno) and uploaded human music, with semantic search over track embeddings
  (`all-mpnet-base-v2`, Annoy and numpy).
- **Audio pipeline:** source separation (Demucs, RoFormer), restoration (ClearVoice, Apollo, SonicMaster), mastering to
  -16 LUFS, Chromaprint duplicate detection, and MP3/Opus streaming.
- **Player:**
  - a dual-buffer audio engine for gapless crossfades
  - audio-reactive GLSL/WebGL visuals and 3D parallax artwork made from AI depth maps
  - multi-device sync over WebSockets, with the backend owning playback state
  - offline mode
- **Accounts:** passkeys or passwords, with Stripe for payments.

## Stack

| Part | Technology |
|------|------------|
| Backend | Python 3.11, FastAPI, async SQLAlchemy, PostgreSQL 18 (four databases), WebSockets |
| AI | Google Gemini (role chains) and DeepSeek, faster-whisper, sentence-transformers embeddings, Suno |
| Voice | Chatterbox-Turbo on its own batched CUDA engine, running as a separate process |
| Frontend | React 18, Vite, Three.js / GLSL |
| Infrastructure | Windows, nginx with Let's Encrypt, one NVIDIA GPU |

Roughly 75,000 lines of Python and 50,000 of JavaScript/JSX.

## Layout

```
server/          FastAPI app: routers/, services/, services_radio/ (DJ agent, segments, City Pulse, stings), database/, config/
client/          React + Vite player
tts_chatterbox/  the voice engine (own process, own venv)
tts_server/      the earlier Orpheus engine, kept for reference
tests/           smoke test, voice and engine bake-offs, GPU benchmarks
scripts/         quality checks, music-lab and voice-restoration tools
docs/            design notes (ARCHITECTURE_SSOT.md, CITY_PULSE.md, DJ_AUTONOMY.md, TTS_ENGINE_RESEARCH.md, ...)
```

`PROJECT_OVERVIEW.md` is the longer technical overview.

## Running it

PLAiR is built for one Windows machine with an NVIDIA GPU. The music catalog lives outside the repo (`CATALOG_DIR`), so a
fresh clone starts with an empty station.

1. Copy `.env.example` to `.env` and fill in the database password and the API keys you have (Gemini is required; Places,
   Ticketmaster, weather, Suno and Stripe are optional).
2. Run PostgreSQL 18 on the port set in `.env` (5433 by default) with four empty databases: `ai_radio`,
   `ai_radio_catalog`, `ai_radio_user_content` and `ai_radio_embeddings`. The backend creates the tables at startup.
3. Backend: `pip install -r server/requirements.txt` and `pip install --no-deps -r server/requirements-nodeps.txt`, then
   `python server/start.py`.
4. Voice engine: set up its own venv as described in `tts_chatterbox/README.md`. The backend starts and stops it.
5. Client: `npm install` and `npm run dev` in `client/`.
6. `python tests/smoke_test.py` checks health, catalog, streaming, search, the voice engine and a DJ conversation.

`external_components/plair_start.bat` is the production start script for the original machine (nginx, frontend build,
backend, smoke test) and has that machine's setup in it.
