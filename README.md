# PrivacyGuard

A React + Vite privacy analysis dashboard that inspects application data exposure, sanitizes sensitive PII, stores scan history locally, and answers privacy questions via an integrated AI assistant.

## Features
- **Privacy Scanner:** Evaluates data exposure vectors (location, contacts, browsing, identifiers, microphone, camera, financial, health) and assigns risk levels.
- **Data Sanitizer:** Client-side regex redaction for emails, phone numbers, SSNs, and credit card numbers.
- **Local Vault:** Stores and displays saved scan summaries locally in the browser.
- **PrivacyGuard AI ChatBot:** Answers questions about scan results using the Gemini API.

## Tech Stack
- **Frontend:** React 18, Vite, Tailwind CSS, Framer Motion, Lucide React
- **AI:** Google Gemini API (`VITE_GEMINI_API_KEY`)

## Getting Started
```bash
npm install
cp .env.example .env
# Add your Gemini API key in .env
npm run dev
```
