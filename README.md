# SAAR: Ask a Long Video, Jump Straight to the Answer

> **Showcase page.** The source code is private.

Finding one moment in a two-hour video usually means scrubbing back and forth. With **SAAR**, you ask for what you want in plain language and the video opens right at that point.

## How it works

1. **Paste a YouTube link.**
2. **The backend extracts the video's speech as text** (a transcript) using a Google API.
3. **Ask for what you need**, for example: *"Where does he explain the formula?"*
4. **AI (Google Gemini) reads the transcript** and finds the exact line, topic or place you asked about.
5. **The backend returns the video from those timestamps**, so you start watching exactly where your answer is.

## Built with

- **Replit** for the web page and the backend
- **Google Gemini API** for transcription and for understanding the question
- **YouTube** videos as the input

The API key stays on the backend and is never exposed in the browser.

## What I learned

- Connecting a web app to an AI model through an API
- Turning a vague question into an exact position in a long video
- Working with transcripts and timestamps
