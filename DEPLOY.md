# Deploy Runbook — The Audible Team Dashboard

End-to-end deployment. ~15 minutes total.

---

## Prereqs

- GitHub access to create a repo under `the-audible` org (or personal until org is set up)
- Netlify account (free tier is fine)
- A strong shared team password chosen

---

## Step 1 — Set the dashboard password

The default password in `gate.html` is `audible2026`. **Change it before deploying.**

1. Pick a strong password (passphrase recommended, e.g. `clarity-beats-charisma-2026`).
2. Generate its SHA-256 hash:
   ```bash
   # Mac / Linux
   echo -n "your-new-password" | shasum -a 256 | awk '{print $1}'

   # Windows PowerShell
   $bytes = [System.Text.Encoding]::UTF8.GetBytes("your-new-password")
   [System.BitConverter]::ToString([System.Security.Cryptography.SHA256]::Create().ComputeHash($bytes)).Replace("-","").ToLower()
   ```
3. Open `gate.html`, find the line:
   ```js
   const EXPECTED_HASH = '9994a10aeb90c388a50b505eacd5b47c53cf465ea65cd2f2744700a5ffd70e69';
   ```
4. Replace with your new hash. Save.

> Store the password in 1Password / Bitwarden under "The Audible — Team Dashboard."

---

## Step 2 — Deploy dashboard to Netlify

**Option A — Drag & drop (fastest):**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag the `audible-dashboard` folder onto the page.
3. Netlify gives you a random URL like `https://glittery-pancake-12345.netlify.app`.
4. (Optional) In Netlify site settings → Domain → change to a memorable subdomain (e.g. `audible-dash.netlify.app`) or attach a custom domain (`dash.the-audible.com`).

**Option B — Connect to Git (auto-deploy on push):**
1. Push `audible-dashboard/` to a private repo: `the-audible/team-dashboard`.
2. Netlify → Add new site → Import from Git → select repo.
3. Build command: leave blank. Publish directory: `/` (root). Deploy.
4. Every push to `main` re-deploys automatically.

---

## Step 3 — Push the skills repo to GitHub

The skills repo at `~/the-audible-claude-skills/` is git-init'd locally but has no remote yet.

1. **Create the GitHub repo** — go to [github.com/new](https://github.com/new):
   - Owner: `the-audible` (or your username if org isn't set up)
   - Repo name: `claude-skills`
   - Visibility: **Private**
   - Do NOT initialize with README (we already have one)
   - Click Create

2. **Push from your machine:**
   ```bash
   cd "/c/Users/George Fisher/the-audible-claude-skills"
   git remote add origin git@github.com:the-audible/claude-skills.git
   git commit -m "Initial commit: the-audible-design, adobe-sign, securetech"
   git push -u origin main
   ```

3. **Add teammates** — repo Settings → Collaborators → invite each `@the-audible.com` user.

---

## Step 4 — Onboard the team

Send this in `#general` or via email:

> **Team — new internal tool:**
> **Dashboard:** `<your Netlify URL>` (password in 1Password under "The Audible — Team Dashboard")
> **Setup:** click Setup on the dashboard for the one-time install (~20 min). Ping George if anything breaks.

---

## Step 5 — Maintain it

**Add a new card:** edit `index.html`, find the role's `cards: []` array, add a new entry following the existing schema. Re-deploy (drag-drop the folder, or `git push` if you used Option B).

**Update a skill:** edit the skill in `~/the-audible-claude-skills/<skill>/`, then:
```bash
cd ~/the-audible-claude-skills
git add -A && git commit -m "Update <skill>: <what changed>" && git push
```
Tell the team to run `cd ~/.claude/skills && git pull` to receive the update.

**Rotate the dashboard password:** repeat Step 1, redeploy. Notify team.

**Revoke a teammate's access:** GitHub → Settings → Collaborators → remove. Then rotate the password (Step 1) so the dashboard is closed off too.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Dashboard loads but always asks for password | Browser blocks `localStorage` (private mode or strict cookies). Use a normal browser window. |
| Card opens Claude but says "skill not found" | User hasn't run setup. Send them to the `Setup` page. |
| Password page accepts wrong password | You forgot to update `EXPECTED_HASH` in `gate.html`. Step 1, redo. |
| Netlify URL is too long/random | Site settings → Domain → change site name. |

---

## File map

```
audible-dashboard/
├── gate.html         ← password screen (entry point)
├── index.html        ← dashboard (auth-gated)
├── setup.html        ← branded setup guide (auth-gated)
├── SETUP.md          ← markdown source for setup.html
└── DEPLOY.md         ← this file
```

Source of truth for the SETUP content is `SETUP.md` — if you edit `setup.html`, mirror the change in `SETUP.md` so the GitHub repo's README stays in sync.
