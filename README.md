# Brainy — AI Code Bug Predictor

Brainy is a full-stack code review and diagnostic web app where developers create projects, upload or paste source code, and run AI-powered bug analysis before shipping.

## What It Supports

- **Languages:** Python, JavaScript, React (JSX/TSX), Java, C++, C, HTML, CSS, and R
- **Workflow:** Upload a file or paste code inside a project, open the file view to run AI analysis, re-run checks after edits, and download the suggested fix (`fixed_<filename>`)
- **Roles & Views:** Developer workspace (Dashboard, Project files, Analysis view, History, Profile) and Admin control center

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS v4, Axios, React Router 7
- **Backend:** FastAPI (Python), Pydantic Settings, Uvicorn
- **Database & Auth:** Supabase (PostgreSQL, Row-Level Security, database triggers, Storage, Google OAuth)
- **AI Inference:** Groq API (`openai/gpt-oss-120b`)
- **Deployment:** Vercel (frontend) and Render (backend)

## Approach

Instead of relying only on manual spot-checks, the app separates project organization, file storage, authentication, and inference:

1. **Auth & Profile Layer:** Users sign in with email/password or Google OAuth. Supabase handles session tokens and triggers profile provisioning, while FastAPI enforces role checks and per-user data scoping.
2. **Project & File Layer:** Users create a project, then either upload a file (up to 5 MB) or paste code with a language and filename.
3. **Analysis & Telemetry Layer:** Clicking a file opens the split workspace. Triggering analysis sends the code to the backend, stores structured results in PostgreSQL, and renders scores, line-level flags, and a side-by-side rewrite.

## Google Auth Layer

- Frontend initiates OAuth via Supabase and handles the redirect at `/auth/callback`.
- Supabase **Authentication → URL Configuration** needs your app's **Site URL** and **Redirect URLs** (including `/auth/callback` and `http://localhost:5173/auth/callback` for local testing).
- Backend validates Bearer tokens and maps users to their `profiles` record before allowing project or analysis actions.

## AI Inference

- `backend/app/services/groq_service.py` sends the file's `original_code` and `language` to Groq.
- The response is parsed into structured fields (`bug_score`, `complexity_score`, `quality_score`, `bug_severity`, `flagged_lines`, `suggested_fix_text`, and `suggested_code_text`) and saved to `analysis_results`.
- Users can click **Re-run Analysis** anytime to generate a fresh pass or **Download Fix** to save the rewritten file locally.

## Sample Output

Opening `main.js` in the analysis view renders results like this:

- **Bug Score:** `70`
- **Complexity:** `5`
- **Quality:** `60`
- **Severity:** `high`

<img width="1024" height="484" alt="image" src="https://github.com/user-attachments/assets/219e032c-0195-4e40-8480-ef3bd05705bc" />

<img width="1917" height="911" alt="image" src="https://github.com/user-attachments/assets/8c4dee29-d988-4b0e-afc7-a41e1981809c" />
