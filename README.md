# AI Chat (ChatGPT Clone)

A modern, real-time AI Chat application built with React, Vite, Tailwind CSS, and powered by Google's Gemini API and Firebase.

## Features

- **Real-Time Streaming**: Messages generate character-by-character instantly using Server-Sent Events (SSE) directly from the Gemini API.
- **Multimodal AI**: Supports standard text generation, intent classification, and AI Image Generation via Google's Imagen model.
- **Microservices Architecture**: Gracefully handles automatic fallback caching for large images and rate-limit backoffs.
- **Rich Markdown UI**: Beautiful message parsing including code blocks, syntax highlighting, and inline formatting.
- **Voice Recognition**: Built-in speech-to-text integration using the Web Speech API.
- **Live Local Info**: Automatically injects dynamic tools like live weather and local time.
- **Persistent Storage**: All chats, histories, and generated images are permanently stored per-session using Firebase Firestore. 
- **Anonymous Authentication**: Frictionless onboarding using Firebase Anonymous Auth.

## Tech Stack

- **Frontend**: React 18, Vite, Tailwind CSS v4, Lucide React (Icons)
- **Backend/DB**: Firebase (Firestore, Auth)
- **AI Models**: 
  - `gemini-2.5-flash` (Text, Streaming, Intent Logic)
  - `imagen-4.0-generate-001` (Image Generation)

## Prerequisites

Before running the app, you need:
1. Node.js installed.
2. A Firebase Project URL with Anonymous Authentication and Firestore enabled.
3. A Google Cloud/Gemini API key.

## Installation

1. Clone the repository:
```bash
git clone https://github.com/shaz-06/chatgpt-clone.git
cd chatgpt-clone
```

2. Install dependencies:
```bash
npm install
```

3. Configure Environment Variables:
Copy the example environment file:
```bash
cp .env.example .env
```
Inside your new `.env` file, populate `VITE_FIREBASE_CONFIG` and `VITE_GEMINI_API_KEY` with your actual project keys.

4. Start the development server:
```bash
npm run dev
```

5. Open [http://localhost:5173/](http://localhost:5173/) in your browser.

## Built With

Developed using standard **ES6+ Javascript** leveraging modern React hooks (`useState`, `useEffect`, `useRef`) combined with asynchronous Firebase listeners (`onSnapshot`) to maintain purely real-time application state.
