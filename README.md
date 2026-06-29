# Coming-soon site template

A self-contained Firebase Hosting project for a single coming-soon page. **Copy this whole folder once per project**, edit a few marked spots, and deploy.

```
this-folder/
├── public/
│   └── index.html     ← the page (all edits live here)
├── firebase.json      ← hosting config (serves /public)
├── .gitignore         ← keeps junk & secrets out of git
└── README.md          ← you are here
```

## Where to edit

Open `public/index.html`. Five zones are tagged `✏️ EDIT` in the code:

| Zone | What it controls |
|------|------------------|
| **1 — `<head>`** | Page title + the description Google and link previews show |
| **2 — `:root`** | Brand colours (change six values, whole page re-themes) |
| **3 — `.top`** | Wordmark / brand name |
| **4 — `.stage`** | Status line, headline, one-line description |
| **5 — `.cta`** | Button label + the `mailto:` email address |

Nothing outside those zones needs changing.

## Use it for a new project

```bash
# 1. copy the template into a new folder
cp -R firebase-site-template web/reroot

# 2. point that copy at its own Firebase project
cd web/reroot
firebase use --add        # pick the project, alias it "default"

# 3. edit public/index.html (the 5 zones above)

# 4. deploy
firebase deploy --only hosting
```

> `.firebaserc` (which records the project) is created by `firebase use --add`, so it isn't in the template — that's deliberate, so two copies can't accidentally point at the same project.

## Git / GitHub

Each copy is its own repo (one repo per project keeps them cleanly separable for later hand-off):

```bash
cd web/reroot
git init
git add .
git commit -m "Initial coming-soon page"
# then create an empty repo on GitHub and:
git remote add origin git@github.com:YOU/reroot-site.git
git push -u origin main
```

Optional auto-deploy on every push to `main`:

```bash
firebase init hosting:github
```

This wires up GitHub Actions — Firebase adds a deploy secret to the repo and commits two workflow files (preview deploys on pull requests, live deploys on merge to `main`).
