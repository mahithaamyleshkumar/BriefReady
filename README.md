# BriefReady — private scope intelligence

This version starts with a blank workspace. It analyzes the actual project brief entered by the user; no sample client, demo project, or prefilled findings are included.

## Deploy to Vercel

1. Create a GitHub repository and add the contents of this folder to its root.
2. In Vercel, choose **Add New → Project**, import that repository, and deploy. No build command or framework preset is required for the static frontend and `/api` function.
3. To enable Gemini analysis, add `GEMINI_API_KEY` under **Project → Settings → Environment Variables**, then redeploy. The key is read only by the serverless function. Optionally set `GEMINI_MODEL` (defaults to `gemini-flash-lite-latest`).
4. Without the key, the app analyzes the user-submitted brief with transparent deterministic rules and labels that method in the results.

The browser UI is static and the `/api/analyze` endpoint is a Vercel Node serverless function. Deploying requires access to a Vercel account. This ZIP is not itself a published website.

## Privacy and storage

The active project is stored in the browser's local storage on the device that opened the site. This version has no login or shared database. With Gemini configured, the submitted brief is sent to the serverless function and then to Google's Gemini API for analysis. The Gemini key never goes to browser code. Avoid entering sensitive personal or regulated data unless your organization has approved the provider and configuration.

## Included workflows

- Real-brief intake with no seeded project data
- Model-assisted analysis through a server-only Gemini API function
- Clearly labeled rule-based fallback that analyzes the submitted text
- Source evidence traceability with exact-quote validation
- Requirements, clarification answers, decisions, and acceptance criteria
- Scope-change comparison, living brief, and browser print-to-PDF export
- Responsive dark interface and browser-local workspace persistence
- Direct PDF download for the living project brief

No analysis method is perfect. Review findings with the people who own the project decisions.
