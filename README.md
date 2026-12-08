# Pulse Android starter — Supabase configured

Android app starter targeting Android 8.1 (minSdk 27). Supabase Project URL and client-side publishable key are configured in `app/src/main/assets/config.js`.

## Supabase setup
The app expects these tables and policies to exist: `profiles`, `posts`, `likes`, and `comments`. Run the SQL in `supabase_schema.sql` in Supabase SQL Editor if you have not already created the same schema. If you already ran the SQL supplied in the setup instructions, do not run it again.

In Supabase Authentication settings, configure the Site URL / redirect settings as appropriate. For initial testing, you may temporarily disable email confirmation in Authentication > Providers > Email, or keep it enabled and confirm each signup email.

## Build APK using GitHub Actions
1. Create a new GitHub repository named `pulse-android`.
2. Upload the contents of this folder to the repository root (not the ZIP file itself).
3. Open the repository's Actions tab. The workflow `Build Pulse APK` starts on push to `main`; you can also select it and press `Run workflow`.
4. When it finishes, open the workflow run, scroll to Artifacts, and download `Pulse-debug-apk`.
5. Extract the downloaded artifact ZIP. Install `app-debug.apk` on an Android 8.1+ device. You may need to allow installation from that browser/file manager.

## Security
The configured key is a Supabase publishable key and is suitable for client-side apps when Row Level Security is enabled. Never put a `service_role` key or secret key in the Android app or a public repository.

## Prototype scope
This starter currently includes email signup/sign-in, a text-post feed, creating posts, likes, comments, and basic profile editing. It is an initial prototype, not a production-ready social network. It still needs full testing, follow relationships, comment display, image uploads/storage, moderation, abuse controls, and a signed release build before public distribution.
