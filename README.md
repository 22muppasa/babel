# Babel

**Speech-to-text and multilingual translation, from a browser.**

Babel is a full-stack speech-processing prototype that turns an audio recording or uploaded file into a transcript and a translated version of that transcript. A Django REST API coordinates audio preprocessing, local Whisper inference and external translation and speech synthesis; a React interface exposes the workflow without a command line.

`Python` · `Django REST Framework` · `Whisper` · `React` · `FFmpeg`

## What it does

- Record audio through the browser or submit an audio file.
- Transcribe speech using the Whisper **base** model.
- Select a translation language and view both the transcript and translation in the interface.
- Request synthesized speech as an MP3 response.
- Submit a video URL through a separate experimental ingestion route for media that you own or have permission to process.

The interface defines ten selectable output languages: English, Spanish, French, German, Italian, Portuguese, Russian, Japanese, Korean and Simplified Chinese. Translation and synthesis depend on external providers and their availability.

## Architecture

```mermaid
flowchart LR
    UI["React interface"] --> REST["Django REST API"]
    REST --> PRE["Audio preprocessing"]
    PRE --> ASR["Whisper base inference"]
    ASR --> TX["Translation provider"]
    TX --> OUT["Transcript + translation"]
    OUT --> UI
    UI --> TTS["Text-to-speech provider"]
    TTS --> UI
```

| Component | Implementation |
|---|---|
| Client | React 17, Material UI, Axios; recording, upload, language selection and result display |
| API | Django 5.1 and Django REST Framework; multipart ingestion, JSON responses and MP3 output |
| Audio pipeline | pydub decodes supported formats, converts stereo to mono, resamples to 16 kHz and converts/normalizes the sample array |
| Inference | Whisper base, loaded in the backend process |
| Translation | deep-translator's GoogleTranslator |
| Speech synthesis | gTTS, rendered into an in-memory MP3 response |

### Engineering decisions

**One normalized input format.** Audio preprocessing isolates differences between supported input formats from the speech recognition stage. [Implementation](transcription_project/backend/utils/transcription.py)

**Separate inference and translation.** The application returns both source transcription and translated text; these are distinct steps, rather than discarding the original transcript. [API orchestration](transcription_project/backend/transcription_api/views.py)

**Explicit client state.** The browser keeps the original transcript, translated output and target language separately. [Application entry point](transcription_project/frontend/src/App.js)

## Local development

Use a compatible Python environment, Node.js/npm and FFmpeg on the system PATH. Whisper may download model weights on its first run; translation and text-to-speech need internet access. Run locally with non-sensitive sample audio only.

```bash
git clone https://github.com/22muppasa/babel.git
cd babel/transcription_project/backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Windows PowerShell activation: `.\.venv\Scripts\Activate.ps1`.

In a separate terminal, from the repository root:

```bash
cd transcription_project/frontend
npm install
npm start
```

The client targets the Django API at `http://localhost:8000/api/`. The React development server normally runs at `http://localhost:3000`. These instructions describe the source configuration; a clean-room installation has not yet been validated.

## API

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/` | List API routes |
| POST | `/api/transcribe/` | Multipart audio + target language → transcript and translation |
| POST | `/api/translate/` | Text + target language → translated text |
| POST | `/api/youtube-transcribe/` | Process an authorized media URL |
| POST | `/api/text-to-speech/` | Text + language → MP3 |

Example using a recording you have permission to process:

```bash
curl -X POST http://localhost:8000/api/transcribe/ \
  -F "audio=@sample.wav" \
  -F "target_language=es"
```

## Repository map

```text
transcription_project/
  backend/
    transcription_api/   REST views and route definitions
    utils/               Audio, translation and ingestion helpers
    backend/             Django configuration
    requirements.txt     Python dependencies
  frontend/
    src/components/      Input and output components
    src/App.js           Application state and language selector
    package.json         React dependencies and commands
```

## Status and next steps

This is an early functional-design prototype, not a production-ready or fully offline service. No throughput, latency or accuracy benchmark is claimed. A Channels/WebSocket scaffold exists but live streaming recognition has not been validated.

- Establish reproducible installs, exclude checked-in virtual environments and resolve overlapping Whisper package dependencies.
- Validate short/silent/invalid inputs, enforce upload size and duration limits, and return structured errors without exposing transcript content in logs.
- Move development configuration to environment-based secrets, narrow CORS and disable debug mode before public deployment.
- Evaluate word error rate and processing time on consented test recordings, then compare inference configurations.
- Add API integration tests with mocked external translation and synthesis calls.

## Dependencies and attribution

Speech recognition uses [OpenAI Whisper](https://github.com/openai/whisper); translation and TTS use third-party services through deep-translator and gTTS. Babel integrates these components and does not claim to train its own speech recognition model.
