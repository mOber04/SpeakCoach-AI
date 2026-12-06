# ProPodium AI

**A smart speech coach and intelligent teleprompter**

ProPodium AI is a real-time speech coaching app built for Hoya Hacks 2026. It uses **Next.js 15** and **Google Gemini 2.5 Flash** to compare your spoken practice against a written script. It then gives instant, actionable feedback on accuracy, pacing, and tone.

![SpeakCoach-AI practice session screen](https://github.com/user-attachments/assets/a7490cbe-4044-4381-8610-8066f87203cd)

## The Problem

Practicing a speech alone is hard because you cannot easily hear your own mistakes. ProPodium AI listens to your recording, checks it against your script, and tells you what to fix.

## Features

- **AI reference audio (ElevenLabs).** Paste your script and generate a "Perfect Delivery" example, so you can hear how it should sound before you record.
- **Multimodal audio analysis.** Sends raw voice recordings directly to Gemini for analysis.
- **Script comparison.** Detects missed words, filler words, and deviations from your provided text.
- **Pacing and tone insights.** Analyzes your delivery speed and emotional resonance.
- **Compact UI.** Clean dark-mode interface with readable typography for the Coach's Notes.

## Tech Stack

- **Frontend** built with Next.js 15 (App Router), TypeScript, and Tailwind CSS
- **AI engine** using Google Gemini 2.5 Flash (multimodal)
- **Voice generation** using ElevenLabs
- **API layer** using edge-compatible route handlers with an extended 60 second timeout
- **Audio capture** using the browser MediaRecorder API (WebM)

## Getting Started

### Prerequisites

- Node.js 20 or newer
- A Google AI Studio API key ([get one here](https://aistudio.google.com/))
- An ElevenLabs API key ([get one here](https://elevenlabs.io/))

### Installation

```bash
git clone https://github.com/mOber04/SpeakCoach-AI.git
cd SpeakCoach-AI
npm install
```

### Configuration

Create a file named `.env.local` in the project root and add your API keys.

```bash
GEMINI_API_KEY=your_google_ai_studio_key
ELEVENLABS_API_KEY=your_elevenlabs_key
```

### Run the App

```bash
npm run dev
```

Then open http://localhost:3000 in your browser and allow microphone access when prompted.

## Usage

1. Paste your script into the text box.
2. Optionally generate the AI reference audio to hear a model delivery.
3. Record yourself reading the script.
4. Review the Coach's Notes for missed words, fillers, pacing, and tone.

## Testing

This project does not have automated tests yet. To check it manually, run the app, record a short script with a few deliberate mistakes, and confirm the feedback flags them.
