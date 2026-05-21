# FIN Crew Selector — Installable App (PWA)

This bundle turns https://harujk.github.io/mytool/ into an installable app that users can add to their iPhone/Android home screen and launch fullscreen, with its own icon, no browser bar.

## What's in here

- `index.html` — app shell that loads your tool inside a fullscreen wrapper with a splash screen
- `manifest.webmanifest` — tells the browser this is an installable app
- `service-worker.js` — required for installability; also caches the shell so the app opens instantly
- `icons/` — three icon sizes required by iOS and Android

## How to deploy (GitHub Pages, 2 minutes)

You have two options. Pick one.

### Option A — Replace the current tool deploy

If you want users to install the app version when they visit `harujk.github.io/mytool/`:

1. In your `mytool` repo, **upload these files to the repo root** (alongside your existing tool files). Don't delete anything that's already there — but if there's already an `index.html`, rename your current one to `tool.html` first, then upload this one.
2. In `index.html`, change the iframe `src` from `https://harujk.github.io/mytool/` to `tool.html` (so it loads the local copy instead of itself).
3. Commit and push. Pages will redeploy in ~30 seconds.

### Option B — Host the app separately (recommended)

Keep your existing tool URL untouched and host the app at a new path like `harujk.github.io/mytool-app/`.

1. Create a new repo called `mytool-app` (or any name).
2. Upload all the files in this bundle to that repo.
3. Settings → Pages → Source: `main` branch, root folder. Save.
4. Wait ~1 minute. Your installable app is at `https://harujk.github.io/mytool-app/`.

No edits needed — it loads your existing tool from its current URL.

## How users install it

**iPhone (Safari):**
Open the URL → tap the Share button → "Add to Home Screen" → Add.

**Android (Chrome):**
Open the URL → an "Install" banner appears at the bottom after ~2 seconds → tap Install. (Or use the ⋮ menu → "Install app".)

**Desktop (Chrome/Edge):**
Open the URL → install icon (⊕) appears in the address bar → click it.

Once installed, it launches like any other app — fullscreen, own icon, own window.

## Things to know

- **HTTPS is required.** GitHub Pages is HTTPS by default, so you're fine.
- **The service worker only activates on the deployed URL**, not when opening `index.html` from your computer directly. Test from the live URL.
- **To update the app**, change the cache version in `service-worker.js` (e.g. `fin-selector-v1` → `fin-selector-v2`) any time you push changes. Otherwise users may see the old cached version.
- **iOS limitations**: Apple doesn't support automatic install prompts. The app shows a hint telling users to use the Share → Add to Home Screen flow.
- **Want a real App Store / Play Store app?** Take the deployed URL and run it through [PWABuilder](https://www.pwabuilder.com/). It generates Xcode and Android Studio projects you can submit to the stores. Free.

## Customizing

- **App name**: edit `name` and `short_name` in `manifest.webmanifest`, plus the `<title>` and apple-mobile-web-app-title in `index.html`.
- **Colors**: edit the `--bg`, `--surface`, `--accent` CSS variables at the top of `index.html`, and the matching `background_color` / `theme_color` in the manifest.
- **Icons**: replace the three PNG files in `icons/`. Keep the same dimensions and filenames.
- **Splash screen**: edit the `.splash` section of `index.html`.
