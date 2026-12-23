# Jordanian Speech Emotion Collection App

A mobile-friendly web app that collects short Jordanian Arabic recordings for speech emotion research. Contributors read a sentence with a given emotion, and the recording is sent to a server.

Built with React and Vite. The interface is in Arabic and right-to-left.

## How it works

1. The contributor chooses a gender and receives an anonymous ID such as `M4821` or `F1093`.
2. They pick an emotion: happy, sad, angry, or neutral.
3. They record the sentence in the browser and upload it.
4. The app keeps a running score to encourage more recordings.

## Run it

You need Node.js 18 or later.

```bash
npm install
npm run dev
```

Open the address that Vite prints, usually `http://localhost:5173`. Browsers allow the microphone only on `localhost` or over HTTPS, so testing from a phone needs an HTTPS address.

To build the production version into `dist/`:

```bash
npm run build
```

## Server

The server address is set in `lib/constants/api_constants.js`. The app sends `POST /api/submit-audio` as `multipart/form-data`:

| Field | Content |
|---|---|
| `file` | WAV recording |
| `speaker_id` | Anonymous contributor ID |
| `emotion` | `happy`, `sad`, `angry`, or `neutral` |
| `text` | The sentence that was read |

Any `2xx` response counts as success.

`app.py` is a small FastAPI version of this server for testing on Google Colab. It opens a temporary public address and has no login, so it is not meant for production.

## Structure

```text
lib/
  screens/     gender selection, emotions menu, recording
  widgets/     record button, waveform, emotion card
  services/    recording, upload, app state
  models/      emotions and sentences, speaker, audio data
  constants/   server address and app settings
app.py         test server for Colab
```

The project started as a Flutter app. `android/`, `ios/`, and `pubspec.yaml` remain from that version and are not used by the web app.

## Related

The recordings support the research in [jordanian-speech-emotion-recognition](https://github.com/Aliayman38/jordanian-speech-emotion-recognition).
