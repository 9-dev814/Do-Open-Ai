# Đô Ai Code

Android Compose client + Node.js AI gateway. Gemini is tried first; OpenAI is used as automatic fallback. Provider keys remain on the backend.

## 1. Configure Android
Edit `app/src/main/java/com/doai/code/MainActivity.kt`:
- `BACKEND_URL`: public HTTPS URL of the backend.
- `SUPABASE_URL`: Supabase project URL.

## 2. Configure Supabase OAuth
Create a Supabase project. Enable Google, Facebook and GitHub under Authentication > Providers and enter each provider's OAuth credentials.
Add this redirect URL to Supabase Auth URL configuration:
`doaicode://auth/callback`
For each provider, configure the callback URL shown by Supabase in that provider's developer console. Android receives the returned `access_token` through the app deep link.

## 3. Run backend
In `backend/`, copy `.env.example` to `.env`, fill API keys and Supabase values, then:
```bash
npm install
npm start
```
Deploy behind HTTPS. Do not put Gemini/OpenAI keys in the Android app or public repository.

## 4. Build APK
Push the project to GitHub. Open Actions > Build Do Ai Code APK > Run workflow. Download the `Do-Ai-Code-debug` artifact. It is a debug APK, not a Play Store release.

## Current implementation
- Neon blue/purple Compose chat UI.
- Google/Facebook/GitHub OAuth entry points via Supabase authorize endpoint.
- Chat API with Gemini-first and OpenAI fallback.
- Export latest answer to TXT through Android document picker.
- GitHub Actions debug APK workflow.

## Important configuration
The app is a starter project and requires your own Supabase project, OAuth provider credentials, and deployed backend. The OAuth callback is wired for the access-token fragment; production deployments should use PKCE with a maintained Supabase Android SDK and secure session storage/refresh. The app does not yet compile generated Android projects or package APKs from prompts; it currently generates code as chat text and exports that text. APK generation requires a separate isolated build worker and artifact storage service.
