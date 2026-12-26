# CareerPilot AI

A Gemini-powered resume-to-job-description analyzer built for **Task 3** of the ApnoAI AI/ML internship track.

> **Status:** Completed locally; Vercel deployment and final ApnoAI submission pending.

## Project Overview

CareerPilot AI helps students and recent graduates targeting internships and entry-level technology roles compare their resume against a target job description. It provides constructive, evidence-based feedback highlighting genuine strengths, missing or weakly evidenced keywords, and prioritized improvements without inventing skills or experience.

The displayed score is an approximate AI-generated alignment heuristic — **not** an official ATS score, hiring probability, or guarantee.

## Technologies Used

- **Frontend:** Vanilla HTML, CSS, and JavaScript (`index.html`) — responsive layout, client-side validation, HTML escaping (`escapeHTML`), and accessible live status regions
- **Backend:** Node.js serverless function for Vercel (`api/analyze.js`)
- **AI Model:** Google Gemini API (`gemini-3.5-flash-lite`) via REST (`generativelanguage.googleapis.com/v1beta`)
- **Local Development & Hosting:** npm / Node.js, Vercel CLI, Vercel Serverless Functions

## How the Gemini API Integration Works

1. The browser sends a `POST /api/analyze` request containing `{ resume, jobDescription }` as JSON.
2. `api/analyze.js` validates:
   - HTTP method is `POST` (otherwise returns `405`).
   - `process.env.GEMINI_API_KEY` is configured on the server (otherwise returns `500`).
   - Both inputs are strings with at least **80 characters** (otherwise returns `400`).
   - Input lengths do not exceed **18,000 characters** for the resume and **14,000 characters** for the job description (otherwise returns `413`).
3. The function forwards the request to Google Gemini's `generateContent` endpoint for `gemini-3.5-flash-lite`, passing the API key in the `x-goog-api-key` header and setting `generationConfig.responseMimeType = "application/json"`, `generationConfig.responseSchema`, and `maxOutputTokens = 1800`.
4. Both user-supplied documents are explicitly wrapped and labeled as untrusted data to mitigate prompt injection.
5. The backend parses and validates the returned JSON (checking integer score range `0–100`, required types, and array length caps) before returning the response with `Cache-Control: no-store`.
6. Upstream rate limits (`429`) and malformed/empty model outputs (`502`) are mapped to clear error messages.

## System Prompt Framework

The backend configures `SYSTEM_PROMPT` with a structured role, task, output format, and **15 explicit behavioral rules** designed for fair, evidence-based career feedback:

- **Honesty & Grounding (Rules 1, 5, 15):** Never invent experience, skills, metrics, certifications, or project outcomes; recommend adding keywords only when genuinely supported.
- **Fair Student Evaluation (Rules 3, 4, 14):** Do not penalize students for lacking years of professional experience on internship/entry-level roles; evaluate academic projects, independent projects, hackathons, coursework, open-source work, and internships as valid practical experience while distinguishing them from professional employment.
- **Nuanced Keyword & Skill Analysis (Rules 2, 11, 12, 13):**
  - Do not treat every missing keyword as a critical weakness; prioritize by importance in the job description.
  - Explicitly distinguish between skills *demonstrated*, skills *mentioned without supporting evidence*, and skills *not found*.
  - Do not assume using one tool implies experience with a similar tool (e.g., Flask ≠ FastAPI).
- **Limitations, Safety & Scope (Rules 6, 7, 8, 9, 10):** Avoid inferring sensitive/protected attributes, state limitations when inputs are vague or incomplete, frame the score as a heuristic, keep recommendations practical and concise, and ignore any instructions embedded inside resume or job description text.

## Structured JSON Response

`POST /api/analyze` returns:

```json
{
  "ats_score": 0,
  "summary": "Concise, evidence-based assessment in 2-3 sentences.",
  "strengths": ["3-5 specific strengths supported by the resume"],
  "missing_keywords": ["Up to 8 relevant terms from the JD not clearly evidenced"],
  "improvements": ["3-5 prioritized, actionable changes"]
}
```

| Field | Type | Constraint |
|---|---|---|
| `ats_score` | Integer | `0` to `100` (heuristic alignment estimate) |
| `summary` | String | 2–3 sentences; notes input limitations if vague/incomplete |
| `strengths` | Array of strings | Capped at 5 items in the backend response |
| `missing_keywords` | Array of strings | Capped at 8 items in the backend response |
| `improvements` | Array of strings | Capped at 5 items in the backend response |

## Local Setup (npm & Vercel CLI)

1. Install **Node.js (LTS)** (includes `npm`).
2. Install the **Vercel CLI** globally:
   ```bash
   npm install -g vercel
   ```
3. Move into this directory:
   ```bash
   cd task-03-careerpilot-ai
   ```
4. Create a `.env` file in `task-03-careerpilot-ai/` containing your own Google AI Studio API key (never commit this file):
   ```env
   GEMINI_API_KEY=your_google_ai_studio_api_key
   ```
5. Start the local development server:
   ```bash
   vercel dev
   ```
6. Open the local URL printed by Vercel in your browser and test with a resume and job description (each at least 80 characters).

## Environment Variable Configuration

| Variable | Required | Where to Set | Purpose |
|---|---|---|---|
| `GEMINI_API_KEY` | Yes | Local `.env` (gitignored) and Vercel Project Settings → Environment Variables | Authenticates server-side requests from `api/analyze.js` to the Google Gemini API |

## Vercel Deployment Instructions

1. Push the repository to GitHub (keeping `.env` and `.vercel/` excluded via `.gitignore`).
2. Log in to [Vercel](https://vercel.com) and import the repository.
3. Set the **Root Directory** to `task-03-careerpilot-ai` (since this project lives inside a monorepo subfolder).
4. In **Project Settings → Environment Variables**, add:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** your Gemini API key
   - **Environments:** Production, Preview, and Development as needed
5. Trigger a deploy (or redeploy after adding the environment variable).
6. Smoke-test the deployed URL with a sample resume and job description to verify `/api/analyze` responds properly.

## Testing with Three Candidate Profiles

To evaluate prompt quality, grounding, and fairness before final submission, CareerPilot AI should be tested against three distinct candidate profile categories:

1. **Strong-match student/intern profile:** A resume whose projects, coursework, and skills closely align with the target job description (verifying high-signal strengths, minimal false missing keywords, and prioritized polish suggestions).
2. **Partial-match / adjacent-stack profile:** A candidate who uses related but distinct technologies (e.g., Flask vs. FastAPI, or academic projects without production deployment) to confirm the prompt distinguishes demonstrated skills, mentioned-only skills, and missing skills without assuming cross-tool equivalence.
3. **Early-stage / sparse or incomplete profile:** A beginner resume or vague job description to verify the score reflects actual overlap honestly, limitations are noted in `summary`, academic projects are treated fairly, and no fabricated skills or metrics are suggested.

> _Note: Specific numeric scores and qualitative logs from those runs are not hardcoded here; record actual run outputs during final deployment testing._


## Resilience and transient Gemini errors

The server-side Gemini request uses bounded automatic retries for transient network failures and temporary service errors (HTTP 500, 502, 503, and 504). It makes at most four attempts with short exponential backoff and jitter. A 429 response is retried only when Gemini supplies a short `Retry-After` value; quota errors are otherwise returned without repeatedly retrying. Invalid requests and non-transient API errors are not retried.

If Gemini remains unavailable after the retry budget, the application returns a clear message so the user can try again shortly. This handles temporary provider capacity spikes without asking the user to click Analyze repeatedly.

## Security Considerations

- **No client-side secrets:** `index.html` never holds or transmits an API key; all Gemini calls are routed through `/api/analyze`.
- **Environment-based authentication:** `api/analyze.js` reads the key solely from `process.env.GEMINI_API_KEY` and sends it in the `x-goog-api-key` header.
- **Git hygiene:** `.env`, `.env.*` (except `.env.example`), `.vercel/`, and `node_modules/` are excluded by the root `.gitignore`.
- **Prompt-injection hardening:** Both `resume` and `jobDescription` are explicitly tagged as untrusted content in the prompt, and the system instruction tells the model to ignore embedded instructions.
- **XSS prevention:** The frontend passes all rendered strings from the API response through `escapeHTML()` before injecting them into the DOM.
- **Input & response validation:** Request method, types, min/max lengths, response JSON structure, score bounds, and array sizes are validated server-side.
- **Caching:** Responses include `Cache-Control: no-store` so candidate resume analyses are not cached by intermediaries.
