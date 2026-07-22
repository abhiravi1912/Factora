# Factora

Factora is a modern React + Vite application for article verification and misinformation analysis.
It helps users evaluate news articles by scoring credibility, detecting bias, spotting emotional language, highlighting unsourced claims, and generating a chat-based review assistant.

## Key features

- Analyze article text or verify a URL using Gemini AI
- Score credibility and estimate bias, tone, and reading level
- Detect emotional language, absolute statements, and unsourced claims
- Show missing context and annotated excerpts for quick review
- Interactive assistant for follow-up questions and claim verification
- Share analysis via copyable report links or plain-text exports
- Built with React, Vite, Tailwind CSS, and Lucide icons

## Getting started

### Prerequisites

- Node.js 18+ installed
- npm (included with Node.js)
- A Gemini API key 

### Setup

1. Open a terminal in the `Factora` folder.
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the project root with:

```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

4. Start the development server:

```bash
npm run dev
```

5. Open the local URL shown by Vite (usually `http://localhost:5173`).

## Available scripts

- `npm run dev` - start the development server
- `npm run build` - create a production build
- `npm run preview` - preview the production build locally
- `npm run lint` - run ESLint checks

## How to use

1. Paste article text into the analyzer input or switch to URL mode.
2. Click `Verify URL` or analyze the pasted text.
3. View the analysis results on the `Analysis`, `Article View`, and `Sources` tabs.
4. Use the chat assistant to ask follow-up questions and inspect claims.
5. Copy the report or generate a shareable link for easy sharing.

## Project structure

- `src/App.jsx` - main application shell and UI state management
- `src/main.jsx` - React entry point
- `src/components/` - reusable UI components and panels
- `src/hooks/useGeminiAnalysis.js` - Gemini inference and analysis logic
- `src/utils/` - shared helpers for fetching, parsing, and sharing reports
- `public/` - static assets and manifest

## Notes

- The app uses Gemini AI for analysis, so the API key is required to run the core verification features.
- URL verification is optimized for news articles, with fallback text analysis when direct URL fetching is unavailable.

## License

This project is currently private and configured for local development.
