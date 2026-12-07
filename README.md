# WordWing | Voice Vocabulary Coach

A single-page browser prototype for practicing vocabulary. It reads out a word, listens for a spoken meaning and pronunciation, and shows a session score. The vocabulary is built into the page.

## Try it locally

From the repository directory, run `python3 -m http.server 8000` and open `http://localhost:8000` in a browser that supports speech recognition. Start a session and allow microphone access when the browser asks. The page also has Repeat and Skip controls.

## Limits

- Speech recognition and speech synthesis use the browser's Web Speech API. Availability and processing depend on the browser; this is not a promise of offline or local-only recognition.
- Pronunciation feedback compares recognized text with the target word. It does not score phonemes, fluency, or accent.
- Scores are for the current session. This is a prototype, not a validated language assessment.
