# StudySaathi
Voice-first inclusive learning prototype for Indian students.

## Features
- Hindi, Punjabi and English response language selection
- Browser speech input where supported, with text fallback
- Spoken answer playback using speech synthesis
- Mobile-friendly interface and sample explanations for probability and photosynthesis

## Run
Open `index.html` in a modern browser. For microphone access, use HTTPS or localhost and allow microphone permission.

## Docker
Run `docker compose up --build` and open http://localhost:8080.

## Important limitation
This is a front-end proof of concept. It uses a small built-in sample-answer library and browser speech services; it is not connected to a live AI/LLM. Browser voice support varies by device. No API keys are required.
