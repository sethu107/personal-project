# Changes in this revision

## Security / config
- Removed `Backend/.env` (it contained live secrets) and added `Backend/.env.example`. **Rotate** the Gemini key, DB password, JWT secret and encryption key that were in the old file.
- `application.properties` now accepts `CREDENTIAL_ENCRYPTION_KEY` and the older `CODEARCHITECT_CREDENTIALS_ENCRYPTION_KEY`.
- Unauthenticated / expired-token requests now return 401 (was 403), so the frontend session cleanup fires; the client redirects to /login.

## Workspace AI assistant (new)
- `POST /api/v1/projects/{id}/assistant/chat` returns `{ reply, edits[] }`. It reads the project file list, the open editor buffer (including unsaved changes) and files mentioned by name. It never writes anything.
- Workspace panel is now a real chat. Suggested edits show a preview and are applied with "Apply to project" (existing save/create file endpoints).
- Fixed: the old panel's Generate button ignored the prompt and re-ran full project generation, which deleted all files and edits.

## Vercel
- Page now saves the token via the credentials API (before, the token typed on the page was ignored, so deploys failed with "credential not configured").
- Frontend folder is detected (`frontend/`, `client/`, `web/` or root) and set as `rootDirectory` with the right framework preset; projects with no frontend get a clear 400 instead of a blank deployment.
- A failed status poll no longer marks a healthy deployment FAILED; the page polls until READY/ERROR.
- Prefers the project alias URL (unique deployment URLs are behind Vercel auth); optional project name is honoured; duplicate file uploads are skipped; manual Content-Length header removed; project-not-found is a 404; a stuck DEPLOYING project can be redeployed.

## Other fixes
- `debugFix` URL corrected to `/debug/fix`.
- Removed the console-logging response interceptor.
- Deleting a project also deletes its notifications; download of a missing project returns 404.
- Gemini model defaults are consistent (gemini-2.5-flash / -flash-lite).
- Removed empty `Security.java`.

## Not changed
- The test runner is still a simulation (see IMPLEMENTATION_STATUS.md).
- Code generation still runs inside one long HTTP request with no guard against two simultaneous runs.
- Gemini still uses the server-wide key, not the per-user key.
- Backend was syntax-checked only (no JDK/Maven in the review environment); run `./mvnw test` locally. Frontend `npm run build` passes.
