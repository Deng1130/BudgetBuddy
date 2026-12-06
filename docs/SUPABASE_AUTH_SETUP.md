# Supabase Auth Setup Guide

Follow these steps to configure authentication for your own BudgetBuddy deployment.

> **Note:** BudgetBuddy does **not** use Supabase Storage buckets or Edge Functions. Authentication and the PostgreSQL schema in `supabase/migrations/001_initial_schema.sql` are the only Supabase services required.

## 1. Enable Email/Password Auth
1. Go to your [Supabase Dashboard](https://supabase.com/dashboard).
2. Navigate to **Authentication** → **Providers**.
3. Ensure the **Email** provider is enabled (enabled by default on new projects).
4. Expand **Email** settings:
   - **Local development:** You may temporarily disable **Confirm email** to test sign-ups without clicking confirmation emails.
   - **Production:** Keep **Confirm email** enabled and make sure `NEXT_PUBLIC_SITE_URL` is set in your `.env.local` / Vercel environment variables so email confirmation links redirect back to `/auth/callback`.

## 2. Enable Google OAuth (Optional)
If you want users to sign in with Google (or skip this if using Email/Password only):
1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Navigate to **APIs & Services** → **Credentials**.
3. Click **Create Credentials** → **OAuth client ID** (configure the OAuth consent screen first if prompted).
4. Set Application type to **Web application**.
5. Under **Authorized redirect URIs**, add your Supabase project's callback URL:
   ```text
   https://<your-supabase-project-id>.supabase.co/auth/v1/callback
   ```
   *(Find your Project ID / URL in Supabase Dashboard → **Project Settings** → **API**.)*
6. Copy the generated **Client ID** and **Client Secret**.
7. In Supabase Dashboard → **Authentication** → **Providers** → **Google**, toggle it **On**, paste the **Client ID** and **Client Secret**, and click **Save**.

## 3. Configure Site URL & Redirect URLs
Supabase must allowlist every origin your app redirects back to after sign-in or email verification.

1. In Supabase Dashboard, go to **Authentication** → **URL Configuration**.
2. **Site URL:**
   - Local only: `http://localhost:3000`
   - Production (Vercel): `https://<your-vercel-app>.vercel.app`
3. **Redirect URLs:** Add all applicable callback URLs:
   - `http://localhost:3000/auth/callback`
   - `https://<your-vercel-app>.vercel.app/auth/callback`
   - *(Optional for Vercel preview branches)* `https://*.vercel.app/auth/callback`

Your Supabase project is now ready to authenticate users!
