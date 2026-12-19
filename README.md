# AI Job Agent

[Dashboard](https://frontend-two-sigma-88.vercel.app/) · [Backend](backend/) · [Database migrations](supabase/migrations/)

A job-search assistant for collecting listings, comparing job descriptions with a resume, drafting application materials and tracking outcomes. The hosted frontend is not a hosted browser worker.

## How it works

1. **Discover:** collect listings from configured sources. Availability varies by source and credentials.
2. **Rank:** compare resume and job embeddings using cosine similarity. Semantic overlap helps order the queue; it does not establish eligibility.
3. **Prepare:** tailor application materials and stage drafts for review.
4. **Apply and track:** Playwright assists on supported forms. Verification, sign-in and employer-specific questions can still require intervention.

## What counts as sent?

A file upload or a click on Submit does not prove the employer received an application. In local development I separated attempts, manual submissions and agent confirmations. The reporting changes are not all in this branch. Automated submission remains experimental; no application volume or success rate is guaranteed.

## Run locally

Create a Supabase project and apply the SQL files in [migrations](supabase/migrations/) in filename order. Copy the [backend environment template](backend/.env.example) to `backend/.env` and configure Supabase, Groq and any optional job providers. Never expose a service-role key to the frontend.

In a Python virtual environment:

```sh
cd backend
pip install -r requirements.txt
playwright install chromium
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

In a separate terminal from the project root:

```sh
cd frontend
npm ci
npm run dev
```

Use sample data and keep automatic submission off while testing. See [backend tests](backend/tests/) for parser, scorer and tracker checks. External integrations may require credentials and network access.
