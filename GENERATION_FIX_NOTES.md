# Code Architect generation fix

## Changes
- React generation verification now accepts GENERATED as a successful backend status (as well as READY/COMPLETED aliases). This fixes the false failure shown after the backend has saved all generated files.
- The generation POST request now has a 15-minute timeout. Other API requests keep their existing 120-second timeout.
- Updated GeminiCodeServiceImpl from the latest supplied source: retries transient failures, tries configured fallback models, retries RECITATION once with an originality-focused prompt, and generates files in batches of three.
- Added `codearchitect.gemini.fallback-models`, configurable through `GEMINI_FALLBACK_MODELS`.

## Apply
1. Stop the backend and frontend.
2. Replace the project files with this archive (do not overwrite your local `.env`).
3. Keep your existing `GEMINI_API_KEY`, database credentials, JWT secret, and credential-encryption key in your local `.env`.
4. Check that `GEMINI_MODEL` and `GEMINI_FALLBACK_MODELS` are valid model IDs enabled for your Gemini API key. Example property names are shown in `Backend/src/main/resources/application.properties`.
5. Restart backend: `cd Backend` then `./mvnw.cmd spring-boot:run`.
6. Restart frontend: `cd Frontend` then `npm run dev`.

The Gemini provider can still return HTTP 503 during capacity incidents. Automatic fallback reduces avoidable failures but cannot guarantee service availability or make provider-side generation instant.
