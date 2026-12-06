# Code Architect — implementation status

This package is an updated development baseline based on the supplied CodeArchitect ZIP. It is **not certified production-ready**. Do not deploy it with real user data until the remaining items below are completed and tested.

## Changes included
- Added a first-run workspace setup dialog on Dashboard (per-browser completion marker).
- Replaced Dashboard's static AI/GitHub/deployment counters with counts derived from the current project list.
- Added a backend DELETE call before removing a project from My Projects.
- Corrected GitHub and Vercel frontend request URLs to match the existing project-scoped backend controllers.
- Reworked GitHub and Vercel pages to select an existing project and submit the request fields expected by the backend.
- Added API timeout and 401 session cleanup behavior.
- Removed the uploaded backend `.env` from this distributable. Use `.env.example` as a template.

## Important limitations still requiring implementation
- Onboarding profile fields are currently saved in browser storage only. A backend profile/onboarding endpoint is not yet implemented.
- The Gemini key field is deliberately not persisted. The current backend generation service uses a server-wide `GEMINI_API_KEY` and supports mock mode by default. Secure per-user encrypted Gemini credentials and live key validation are not implemented.
- The workspace AI assistant is implemented (chat + proposed edits applied by the user). It uses the server-wide Gemini key and has no per-user rate limiting yet.
- The test runner (`POST /projects/{id}/test`) is a simulation, not a real test execution. Running generated code needs a sandbox and is not implemented.
- GitHub and Vercel tokens are stored encrypted per account (saved from their pages); OAuth connection flows, repo browsing/import, deployment history, and full status/log screens remain outstanding.
- Settings profile changes are not yet database-backed; notification preferences and support-ticket submission are not implemented.
- Dashboard activity/history and some workspace operations remain incomplete.
- Password reset and social OAuth are not implemented.

## Build/test status
- Source changes were packaged.
- Frontend production build could not be verified in this environment because the supplied `node_modules` is missing the platform-specific Rollup binary (`@rollup/rollup-linux-x64-gnu`). Run `npm ci` on the target machine before `npm run build`.
- Backend end-to-end tests and external Gemini/GitHub/Vercel calls were not run in this environment.

## Run locally
1. Copy `Backend/.env.example` to `Backend/.env` and set local database/JWT/Gemini settings.
2. Start MySQL and create the database configured in `Backend/src/main/resources/application.properties`.
3. In `Backend`, run `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`).
4. In `Frontend`, run `npm ci`, then `npm run dev`.

Never commit `.env`, API keys, access tokens, database passwords, or JWT signing secrets.
