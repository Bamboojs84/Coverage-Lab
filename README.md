# Coverage Lab — Deployment

This folder contains everything needed to put Coverage Lab on the open web:
just `index.html`. No build step, no server, no dependencies to install —
it's a single static file (Three.js loads from a CDN at runtime).

## Before you deploy: one thing to know

Saved plays now live in the visitor's own browser (`localStorage`) instead
of Claude's artifact storage. That means:
- Saves are **per device/browser** — a play saved on a laptop won't show up
  on a phone.
- Clearing browser data/cache wipes saved plays.
- There's no login and no account — anyone who opens the link gets their
  own private set of saved plays, automatically.

That's normal for a free static site and fine for this use case. If you
later want plays to sync across devices or be shareable by link, that
needs a real backend (see "Later" at the bottom).

## Fastest option: Netlify Drop (no account required)

1. Go to **https://app.netlify.com/drop**
2. Drag this whole folder (or just `index.html`) onto the page
3. It gives you a live URL in about 10 seconds (something like
   `random-name-123.netlify.app`)
4. Optional: make a free Netlify account afterward to keep the site and
   pick a custom subdomain

Good for: getting a link in front of coaches today with zero setup.

## GitHub Pages (free, keeps a URL long-term)

1. Create a new GitHub repo (public)
2. Upload `index.html` to it (GitHub's web UI lets you drag-and-drop files
   in, no git command line needed)
3. Repo → Settings → Pages → Source: "Deploy from a branch" → branch
   `main`, folder `/ (root)` → Save
4. Your site is live at `https://<your-username>.github.io/<repo-name>/`
   within a minute or two

Good for: a stable long-term link, easy to update by re-uploading the file.

## Vercel (free, nicest custom-domain support)

1. Go to **https://vercel.com**, sign up (GitHub login is easiest)
2. "Add New Project" → import the GitHub repo from the step above (or drag
   the folder into a new project)
3. Deploy — Vercel auto-detects a static site, no configuration needed

Good for: if you want a custom domain (e.g. `plays.yourteam.com`) later —
Vercel's domain setup is the smoothest of the three.

## Updating the site later

Whichever option you pick, updating just means replacing `index.html` with
a new version and re-deploying (Netlify Drop: drag the new file on again;
GitHub Pages/Vercel: push the updated file to the repo and it redeploys
automatically).

## Later, if this gets real traction

Things worth adding once real coaches are using it and it's worth the
extra setup:
- **A backend for saved plays** (e.g., Supabase or Firebase's free tier) —
  lets a play save on one device and open on another, and enables actual
  play-sharing via link.
- **A custom domain** — cheap (~$10-15/yr), makes it look like a real
  product instead of a `*.netlify.app` URL.
- **Basic analytics** (Plausible or Netlify's built-in analytics) — so you
  can see whether coaches are actually using "Analyze playbook" or bouncing
  before they get there.

None of that is needed to put a working link in front of people today —
it's all upgrade path, not blockers.
