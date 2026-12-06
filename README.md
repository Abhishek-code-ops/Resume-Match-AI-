# ResumeMatch AI

A sleek, dark-mode **AI Resume & Job Description Matcher** powered by **PDF.js**, **Vite**, and **Google Gemini (`@google/genai`)**.

## Overview

ResumeMatch AI parses uploaded PDF resumes directly in the browser using `pdf.js` and evaluates alignment against target job descriptions using Gemini, providing actionable keyword and skill gap insights.

## Key Features

- **Client-Side PDF Parsing:** Extracts resume text directly in the browser via `pdf.js`.
- **AI Match Scoring:** Evaluates resume-to-JD alignment using `@google/genai`.
- **Modern Dark UI:** Glassmorphic dark interface styled with Tailwind CSS v4 and `motion`.

## Tech Stack

- **Frontend:** HTML5, TypeScript, Vite, Tailwind CSS v4, PDF.js
- **AI Integration:** `@google/genai` (Gemini API)
- **Server:** Express, `dotenv`

## Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/Abhishek-code-ops/Resume-Match-AI-.git
cd Resume-Match-AI-

# 2. Install dependencies
npm install

# 3. Configure environment variables
# Add your GEMINI_API_KEY to .env.local (see .env.example)

# 4. Run locally
npm run dev
```

The app will be available at `http://localhost:3000`.
