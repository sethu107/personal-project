Code Architect - Vercel workflow update

Copy these files into your project, preserving the folder structure:
- Frontend/src/pages/Vercel.jsx
- Frontend/src/pages/ManageVercel.jsx

App.jsx is included to show the required route. It uses /vercel/manage/:id and matches ManageVercel's useParams().

New flow:
1. Click Deploy Project on a Vercel project card. This only opens Manage Deployment; it does NOT call the deployment API.
2. Click Deploy Project inside Manage Deployment to start the deployment.
3. The page then tracks status for a returned deployment ID.
4. Failed attempts show Retry Deployment. Successful deployments show Redeploy and View Live.

This frontend change does not fix the separate Vercel upload error `invalid_digest: File digest missing`.

## v2 setup notes

New backend environment variables (`Backend/.env`):

| Variable | Purpose |
|---|---|
| `FRONTEND_URL` | Origin used in verification / reset links (default `http://localhost:5173`) |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` | SMTP for verification and password-reset emails. Leave `MAIL_HOST` empty in development: the email (with its link) is printed to the backend log instead. |

Optional frontend variable (`Frontend/.env`): `VITE_SUPPORT_EMAIL` — address used by the Help & Support contact buttons.

Behaviour changes:
- New accounts must verify their email before logging in. Existing accounts are treated as verified.
- Changing or resetting a password signs out every other session.
- A user's saved Gemini key (Account Settings) now takes precedence over the server `GEMINI_API_KEY`.
- `spring-boot-starter-mail` was added to `pom.xml`; run `./mvnw clean package` once to fetch it.

## v3 features and settings

New optional backend variables:

| Variable | Purpose |
|---|---|
| `BACKEND_URL` | Public backend origin, used to build OAuth redirect URIs (default `http://localhost:1234`) |
| `GITHUB_OAUTH_CLIENT_ID` / `GITHUB_OAUTH_CLIENT_SECRET` | "Continue with GitHub". Callback: `${BACKEND_URL}/api/auth/oauth/github/callback` |
| `GOOGLE_OAUTH_CLIENT_ID` / `GOOGLE_OAUTH_CLIENT_SECRET` | "Continue with Google". Callback: `${BACKEND_URL}/api/auth/oauth/google/callback` |
| `AI_PER_MINUTE_LIMIT` (10) / `AI_DAILY_REQUEST_LIMIT` (100) | Per-user AI limits; the daily cap applies only to users without their own Gemini key |

Features: two-factor login (TOTP + recovery codes), GitHub/Google sign-in, file version history with diff/restore,
diff review for AI edits, in-browser live preview, pull-request pushes, GitHub repo import, project templates,
Vercel deployment history and build logs, email/Slack deployment alerts, AI usage tracking, and team sharing (Editor/Viewer).

The live preview loads Babel from unpkg.com and npm packages from esm.sh in a sandboxed iframe, so it needs internet access.
