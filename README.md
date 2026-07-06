# Gemini API Tester

Check which Gemini models your API key can call, what each one supports, and test text generation.

- **backend/** — FastAPI (port 8000)
- **frontend/** — Next.js (port 3000)

## Setup

1. Put your Gemini API key in `backend/.env`:

   ```
   GEMINI_API_KEY=your_key_here
   ```

2. Start the backend:

   ```
   cd backend
   .venv/bin/uvicorn main:app --reload --port 8000
   ```

3. Start the frontend (in another terminal):

   ```
   cd frontend
   npm run dev
   ```

4. Open http://localhost:3000

## API endpoints

- `GET /` — health check, shows whether the key is configured
- `GET /models` — every model the key can call, with supported actions (`generateContent`, `embedContent`, etc.) and token limits
- `POST /generate` — `{ "prompt": "...", "model": "gemini-2.0-flash" }` → generated text + token usage
# Personal-AI-Executive-Assistant
