# SpendFlow: make your own copy (about 15 minutes)

You get your own app, your own link, and your own private data. Nobody else can see it.

## 1. Copy the code (2 min)
1. Sign in at github.com (free account).
2. Open this repo, click the green **Use this template**, then **Create a new repository**.
3. Name it `spendflow`, keep it **Private**, click **Create repository**.

## 2. Make your database (5 min, free)
1. Go to supabase.com, sign up, click **New project**. Pick any name and a strong database password. Wait about 2 minutes.
2. Open **SQL Editor**, then **New query**. Paste everything from `supabase-setup.sql` in your repo. Click **Run**.
3. Open **Project Settings**, then **API**. Copy two things:
   - **Project URL** (looks like `https://abcd.supabase.co`)
   - **Publishable key** (starts with `sb_publishable_`)
   The publishable key is safe to put in code. Never copy the `secret` / `service_role` key anywhere.
4. Open **Authentication**, then **Sign In / Providers**. Turn **Confirm email** off if you want to log in right away. Set **Minimum password length** to 8.
5. Open **Authentication**, then **URL Configuration**. Set **Site URL** to your Vercel link from step 3.4 (come back and do this after step 3).

## 3. Put your database keys in the app and publish it (5 min, free)
1. In your repo, open `index.html`, click the pencil (edit). Press Ctrl+F and search `SUPABASE_URL`.
2. Replace the two values on the next two lines with your Project URL and Publishable key. Click **Commit changes**.
3. Go to vercel.com, sign up with GitHub, click **Add New**, then **Project**, pick your `spendflow` repo, click **Deploy**. No settings to change.
4. Copy your link (`something.vercel.app`). Do step 2.5 now.

## 4. Use it
1. Open your link on your phone.
2. Starting PIN is 1234.
3. Follow the welcome card: Settings, then More, then Cloud sync, then Create account.
4. On iPhone: Safari, Share, **Add to Home Screen**.

## Optional: AI "type it in plain words" feature
It needs an OpenRouter key and costs about 1 paisa per entry.
1. Sign up at openrouter.ai, add a little credit, create an API key.
2. In Vercel: your project, **Settings**, **Environment Variables**. Add:
   - `OPENROUTER_API_KEY` = your key
   - `ALLOWED_EMAILS` = your cloud login email (separate several with commas)
3. **Deployments**, then **Redeploy**.

Never paste your keys in a chat, a screenshot, or into the code.
