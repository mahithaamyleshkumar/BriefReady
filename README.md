# BriefReady

BriefReady helps teams turn a real project brief into a clearer, reviewable scope. It identifies requirements, ambiguities, missing decisions, and questions to resolve before work begins.

**Live website:** [briefready-ecru.vercel.app](https://briefready-ecru.vercel.app)  
**GitHub repository:** [mahithaamyleshkumar/BriefReady](https://github.com/mahithaamyleshkumar/BriefReady)

The workspace starts blank. There are no sample clients, demo projects, or prefilled findings.

## What it includes

- Analyze a user-submitted brief with Gemini or transparent rule-based fallback analysis.
- Review extracted requirements and evidence-linked findings.
- Record clarification answers and stakeholder decisions.
- Compare proposed changes with the current requirements.
- Draft acceptance criteria and maintain a living project brief.
- Download the living brief as a PDF.
- Save the workspace in the current browser.

## Deploy your own copy

This project is a static frontend with a Vercel Node.js function at `/api/analyze`.

1. Import this GitHub repository into [Vercel](https://vercel.com/new).
2. Keep the framework preset set to **Other** (or allow Vercel to detect the project). No build command is needed.
3. Deploy the project. Without a Gemini key, brief analysis uses the rule-based fallback.
4. To enable Gemini, open the Vercel project’s **Settings → Environment Variables** and add `GEMINI_API_KEY` for the environments you use. Redeploy after saving the variable.
5. Optionally set `GEMINI_MODEL`. The default is `gemini-flash-lite-latest`.

Never commit an API key. For local secret files, `.env` and other `.env.*` files are excluded by `.gitignore`; enter production secrets in Vercel’s environment-variable settings instead.

## How analysis works

The frontend sends the submitted brief to `/api/analyze`. When `GEMINI_API_KEY` is configured, the serverless function sends it to Google’s Gemini API and checks model-provided quotations against the original text. The API key stays on the server.

If Gemini is not configured or the request fails, the app analyzes the submitted text with deterministic rules and labels the result accordingly. Findings are decision aids, not confirmed facts; review them with the relevant stakeholders.

## Privacy and data storage

- Project data is saved in browser local storage on the device and browser where it was entered. There is no login or shared project database.
- With Gemini enabled, the submitted brief is sent to Google’s Gemini API for analysis. Do not enter sensitive or regulated information unless your organization has approved that use.
- Anyone using the same browser profile may be able to access its saved workspace. Clear that browser’s site data to remove it.
- The source repository and deployed website are public. Keep credentials and private project information out of source files and public issues.

## Technology

- Vanilla JavaScript, HTML, and CSS
- Vercel Node.js serverless function
- Google Gemini API (optional)
- jsPDF for direct PDF downloads
