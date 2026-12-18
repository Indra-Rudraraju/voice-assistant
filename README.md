# Voice Assistant

Builds a bi-directional Voice-to-Text and Text-to-Voice AI Pipeline using `SpeechRecognition` and `pyttsx3`.

## How it works

Uses a `with sr.Microphone()` context manager to safely access hardware. Adjusts for ambient room noise, streams audio to Google's Speech API, and uses offline `pyttsx3` native OS voices to speak the result.

## Getting started

```bash
git clone https://github.com/Indra-Rudraraju/voice-assistant.git
cd voice-assistant
pip install -r requirements.txt
```

Open `Voice_Assistant.ipynb` in Jupyter Notebook or VS Code.

Needs a microphone, and an internet connection for speech recognition.

## Notes

Connect this transcribed text directly into the Gemini API from Project 8 to create a fully functioning Jarvis-style AI.
