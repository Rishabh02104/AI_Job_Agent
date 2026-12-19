![ AI Job Agent | Search, ranking and application tracking ](assets/cover.svg)

# AI Job Agent

[Dashboard](https://frontend-two-sigma-88.vercel.app/) · [Backend](backend/) · [Database migrations](supabase/migrations/)

A job-search assistant for collecting listings, comparing job descriptions with a resume, drafting application materials and tracking outcomes. The hosted frontend is not a hosted browser worker.

## A job search has more than one finish line

A relevant listing, a prepared application and a confirmed submission are three different outcomes. I started building this project to reduce the repeated work between them. The hardest part has been deciding what the software can honestly report after a browser interaction.

```mermaid
flowchart TD
  A[Adzuna and Internshala] --> B[Stored listings]
  B --> C[Similarity scoring]
  D[Resume profile] --> C
  C --> E{Meets threshold?}
  E -->|No| F[Keep in feed]
  E -->|Yes| G[Queue and prepare materials]
  G --> H[Review]
  H --> I[Supported application form]
  I --> J{Evidence of receipt?}
  J -->|Yes| K[Confirmed outcome]
  J -->|Missing| L[Needs follow-up]
```

The last decision describes the reporting rule I'm working toward. The current branch does not reliably verify every external submission.

## How it works

1. **Discover:** collect listings from configured sources. Availability varies by source and credentials.
2. **Rank:** compare resume and job embeddings using cosine similarity. Semantic overlap helps order the queue; it does not establish eligibility.
3. **Prepare:** tailor application materials and stage drafts for review.
4. **Apply and track:** Playwright assists on supported forms. Verification, sign-in and employer-specific questions can still require intervention.

## What counts as sent?

A file upload or a click on Submit does not prove the employer received an application. In local development I separated attempts, manual submissions and agent confirmations. The reporting changes are not all in this branch. Automated submission remains experimental; no application volume or success rate is guaranteed.

## Inside the ranking stage

The [scorer](backend/agents/scorer.py) compares a job description vector with the latest resume vector. The base score is their dot product divided by the product of their lengths. An optional model review can suggest an adjustment. When that review is used, the result is bounded to the interval from zero to one.

**Worked example, not a hiring probability:** a similarity of 0.76 plus an adjustment of 0.06 gives 0.82. That clears the fallback threshold of 0.80. Changing the configured threshold to 0.85 keeps the same listing below the queue cutoff. A shared technology stack can still hide a mismatch in seniority or work location.

## Follow one listing through the code

| Stage | Implementation | What to check |
| --- | --- | --- |
| Discovery | [Scout](backend/agents/scout.py) | Did the provider return a title, URL and useful description? |
| Matching | [Scorer](backend/agents/scorer.py) | Is there a resume vector and which threshold is active? |
| Drafting | [Resume](backend/agents/resume_opt.py) and [letter](backend/agents/cover_letter.py) | Do the claims come from the candidate's profile? |
| Packaging | [Packager](backend/agents/packager.py) | Are the intended documents available for review? |
| Follow-up | [Tracker](backend/agents/tracker.py) | Can the event be tied to the correct employer and role? |

### Where the interface fits

The [job feed](frontend/src/app/feed/page.tsx), [review queue](frontend/src/app/review/page.tsx) and [tracker](frontend/src/app/tracker/page.tsx) are separate views. The API and workers run outside the Next.js frontend. Opening the dashboard alone does not start a scheduler or launch a browser.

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

## Troubleshooting a quiet dashboard

- **Jobs appear but nothing queues:** check the active threshold, the resume embedding and whether the listings have already been scored. A total listing count includes older records.
- **The queue grows but drafts don't:** inspect backend logs for the failing stage and verify provider configuration. A drafting failure is not a rejection from an employer.
- **A form opens but stops:** check for account sign-in, required answers or a verification challenge. Inspect the employer's application history before retrying to avoid duplicates.

For a first code review, start with the [orchestrator](backend/orchestrator.py), then follow a single stage into its tests. Avoid using live employer forms as test fixtures.

---

[Rishavendra Sharma](https://github.com/Rishabh02104) · [Portfolio V2](https://rishavendra-os-v2.vercel.app/) · [Kaggle learning notes](https://rishavendra-os-v2.vercel.app/#kaggle-hub)
