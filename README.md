# CodeViva
An AI examiner that checks whether you understand your own code.

## Deploy
1. Create a free API key at https://aistudio.google.com
2. Push these files to a GitHub repository (keep `api/examine.js` inside `api/`).
3. Import the repository at https://vercel.com
4. Add the environment variable `GEMINI_API_KEY`, then deploy.
   Optional: `GEMINI_MODEL` to use a different model.

Never put the key in the code. Do not paste secrets or private code:
free-tier prompts may be used by Google to improve its products.

## Limits
AI grading can be wrong. The map is kept only until the page is refreshed.

## AI tools used
- Claude (code generation)
- Google Gemini API (questions and grading)
