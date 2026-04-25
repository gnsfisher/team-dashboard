# Claude Setup for The Audible

One-time setup so your dashboard buttons actually do something. Plan ~20 minutes.

---

## 1. Install Claude Code

**Mac:** `curl -fsSL https://claude.ai/install.sh | bash`
**Windows:** Download the installer at [claude.ai/download](https://claude.ai/download).

Sign in with your `@the-audible.com` Google account when prompted.

---

## 2. Install The Audible's custom skills

Custom skills (`the-audible-design`, `adobe-sign`, `securetech`) live in a private GitHub repo. Clone it into your Claude skills directory.

**Mac / Linux:**
```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/gnsfisher/The-audible.git .
```

**Windows (PowerShell):**
```powershell
mkdir $HOME\.claude\skills -Force
cd $HOME\.claude\skills
git clone https://github.com/gnsfisher/The-audible.git .
```

> **First time?** Ping George for repo access and SSH-key help.

To pull updates later: `cd ~/.claude/skills && git pull`.

The built-in skills (`sales:*`, `marketing:*`, `legal:*`, `customer-support:*`, `engineering:*`, `data:*`, `common-room:*`, `slack-by-salesforce:*`) ship with Claude Code — you do not install those.

---

## 3. Connect required MCPs

Open Claude Code → Settings → Connectors. Connect these based on your role:

| Role        | Required                                          | Optional                          |
|-------------|---------------------------------------------------|-----------------------------------|
| **Sales**   | Fathom, Common Room, HubSpot, Gmail, Calendar     | Slack                             |
| **Marketing** | HubSpot, Gmail, Slack                           | Canva, Common Room                |
| **Ops**     | Adobe Sign (env vars), HubSpot, Gmail             | Slack, Calendar                   |
| **Support** | HubSpot, Gmail, Slack                             | Fathom                            |

**Adobe Sign** needs Python + `.env` setup in the skill folder. See `~/.claude/skills/adobe-sign/README.md`.

---

## 4. Verify it works

Open Claude Code and run each of these:

```
/sales:daily-briefing
/the-audible-design
/marketing:brand-review hello world
```

If all three respond without "skill not found," you're set.

---

## 5. Use the dashboard

Bookmark the team dashboard URL (ask George if you don't have it). Click any card → it opens Claude with the prompt prefilled. The card also copies the prompt to your clipboard as a fallback.

---

## Troubleshooting

- **"Skill not found"** → re-run `git pull` in `~/.claude/skills`. Make sure the folder name matches exactly (e.g., `the-audible-design`, not `audible-design`).
- **MCP connection fails** → re-auth in Settings → Connectors. For Adobe Sign, check `.env` values.
- **Dashboard button does nothing** → confirm you are signed in to `claude.ai` in the same browser.

Questions: `#claude-help` in Slack or DM George.
