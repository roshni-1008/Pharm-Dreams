# PharmDreams

A study website for PharmD students: animated tutor-style videos with voice in English, Hindi and Telugu,
quizzes, flashcards, the 5-year syllabus, free study links, exam notes from uploaded photos and PDFs,
YouTube-to-notes, and a chat buddy.

**The AI key lives on the server** (a Vercel environment variable). Friends who open your link are never
asked for a key, and nobody can copy it from the page.

---

## 1. Get a free AI key (once)
1. Open https://aistudio.google.com/apikey and sign in with Google.
2. Press **Create API key** and copy it.

## 2. Put the project on GitHub
1. Make a free account at https://github.com and create a new repository (for example `pharmdreams`).
2. Upload everything from the project folder: `app`, `components`, `lib`, `public`, `package.json`,
   `next.config.mjs`, `.gitignore`, `.env.example` and `README.md`.
3. Do NOT upload `.env.local` or the `node_modules` folder. They are private or huge.

## 3. Deploy on Vercel
1. Go to https://vercel.com, sign in with GitHub, press **Add New > Project** and pick your repository.
2. Vercel detects **Next.js** by itself. Leave the build settings alone.
3. Under **Environment Variables** add:
   - `GEMINI_API_KEY` = your key from step 1
   - (optional) `GEMINI_MODEL` = `gemini-3.8-flash`. If a model is busy, the site automatically tries other models.
4. Press **Deploy**. You get a link like `https://your-project.vercel.app`. Share it with friends.

If you add or change an environment variable later, go to **Deployments** and press **Redeploy**.

## 4. Make sign-in work on every phone and computer (free database)
Without a database, accounts are saved only inside each person's own browser, so an account made on one
phone does not exist on another.
1. In your Vercel project open the **Storage** tab (or Marketplace) and add **Upstash Redis** (free plan).
2. Connect it to the project. Vercel adds `KV_REST_API_URL` and `KV_REST_API_TOKEN` for you.
3. **Redeploy.** In the site's **Settings** page you should see "Accounts: saved on the server".

## Run it on your own computer (optional)
1. Install Node.js (LTS) from https://nodejs.org. If the installer asks about "tools for native modules",
   leave that box unticked.
2. In the project folder run: `npm install`
3. Copy `.env.example` to `.env.local` and paste your key after `GEMINI_API_KEY=`
   (the file must be named exactly `.env.local`, not `.env.local.txt`).
4. Run `npm run dev` and open http://localhost:3000. Restart `npm run dev` after any change to `.env.local`.

> **Do not run `npm audit fix --force`.** It upgrades Next.js to a version this project was not built for
> and will break the site. This project uses Next.js **14.2.35** with React **18.3.1**.

## Optional: Google sign-in
Email sign-up works without this. To add the Google button:
1. Go to https://console.cloud.google.com, create a project, open **APIs & Services > Credentials** and
   create an **OAuth client ID** of type **Web application**.
2. Under **Authorized redirect URIs** add `https://YOUR-SITE.vercel.app/api/auth/callback/google`
   (and `http://localhost:3000/api/auth/callback/google` for local testing).
3. If the consent screen is in "Testing" mode, add your friends' emails as test users or press **Publish app**.
4. In Vercel add these variables, then Redeploy:
   - `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`
   - `NEXTAUTH_SECRET` = any long random text (about 40 random letters and numbers)
   - `NEXTAUTH_URL` = `https://YOUR-SITE.vercel.app`

## What works without a key
The 4 animated demo videos in 3 languages, quizzes, flashcards, the syllabus and the free library.
The chat answers from built-in notes. The key adds full chat answers, videos on any topic, AI quizzes,
important questions, YouTube notes and exam notes from your files.

## Exam notes from your files
On the home page open **Exam notes from your files**, upload photos or PDFs, choose the language and
style, and press **Make my notes**. Then press **Save as PDF** and choose "Save as PDF" in the print window.
Limits: up to 8 files and about 4 MB in total (a Vercel limit). Split big PDFs into parts.
Always check the notes against your textbook.

## Protecting your free key
- The key never reaches the browser. The page talks to `/api/ai`, which calls Google for it.
- Each visitor is limited to 15 AI requests per minute (change with `AI_RATE_PER_MIN`).
- Everyone who uses your link shares the free Google quota. If many people use it at once, some will see
  "The AI is very busy right now. Please try again in a minute." Share the link with friends, not publicly.

## Good to know
- Quiz streaks and saved links are stored in each person's own browser and do not sync between devices.
  Accounts sync only after the database in step 4 is connected.
- Videos play inside the website (they are not MP4 files). To keep one, screen-record it.
- Hindi and Telugu voices depend on the phone having those voices installed. Captions always show.
- This is a study aid, not medical advice. Check the syllabus against your university's latest one.

## Where things are
- `app/` the Next.js pages and API routes (`app/api/ai`, `app/api/account`, `app/api/auth`)
- `lib/` the database and login-cookie helpers
- `components/LegacyApp.js` page shell that loads the site engine
- `public/js/` the site itself: `data.js` (syllabus, quiz questions, links), `demos.js` (animated videos),
  `video.js` (player), `pages.js` (all pages), `core.js`, `fx.js`
- `app/globals.css` all styling
