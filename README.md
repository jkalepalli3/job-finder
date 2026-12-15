# Job Tracker – Jagadeesh Kalepalli

Finds performance engineering jobs four times a day (about 10 AM, 1 PM, 4 PM and 8 PM IST), scores them, writes cover letters and shows everything on a dashboard.

Based on **job-finder** by [Sandeep Miriyala](https://github.com/sandeep-miriyala/job-finder), licensed under [CC BY-NC 4.0](LICENSE) (non-commercial use only). Changes are listed below.

## Setup

1. **Repo:** create a **Public** GitHub repo named `job-finder` and upload everything in this folder, including `.github`. The branch must be `main`.
2. **Groq key:** https://console.groq.com → API Keys → Create API Key.
3. **Secret:** repo Settings → Secrets and variables → Actions → New repository secret. Name `GROQ_API_KEY`, value = your key.
4. **Pages:** repo Settings → Pages → Source: **GitHub Actions**.
5. **First run:** Actions → **Job Agent** → Run workflow. The first run takes about 3–6 minutes.
6. Open `https://YOUR-USERNAME.github.io/job-finder/` and click **Last 10 days**.

After that it runs by itself.

## What is public

The repo and the dashboard are public web pages. Anyone can read `profile.json`, the job list and the cover letters. Keep salary, phone number and API keys out of these files.

`email` in `profile.json` is empty, so cover letters end with your name only. Add it if you are fine with it being public.

## Change what it searches for

Edit `profile.json`:

- `searches`: one Google-style search per line. Each run uses one LinkedIn line and one other line, and the 8 PM run adds one `remote` line. All lines are covered in about 4 days.
- `core_skills` / `ai_skills`: a job must mention at least one of these, or it is dropped.
- `exclude`: words that push a job's score down.
- `min_score_for_cover_letter`: cover letters are written from this score up.

## Changes from the original

- Profile, searches and dashboard name are set for Jagadeesh.
- Fixed a crash when a posting date or link contained characters such as a long dash.
- `email` is optional.
- Naukrigulf, Bayt, GulfTalent, SEEK, JobStreet and MyCareersFuture are recognised as job sites.
- The fork and star report workflow is removed.

More detail on every feature (Find jobs now button, Sync, Google Alerts): [original README](docs/original-README.md).

Icons: YuktAI brand mark, from the original project.
