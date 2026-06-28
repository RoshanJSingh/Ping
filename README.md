# Keep "SupMol" Hugging Face Space Awake

This repo runs a free GitHub Actions cron job that **restarts your Space every 24 hours**
so it never hits the 48-hour inactivity sleep. It runs in GitHub's cloud — your PC can be
off.

- **Space:** https://huggingface.co/spaces/Roshan2911/SupMol
- **Workflow:** [`.github/workflows/keep-awake.yml`](.github/workflows/keep-awake.yml)
- **Schedule:** daily at 06:00 UTC (change the `cron:` line to adjust)

---

## One-time setup (about 5 minutes)

### 1. Get a Hugging Face access token
1. Go to https://huggingface.co/settings/tokens
2. Click **New token** (or **Create new token**).
3. Type: **Write** (a "Write" or fine-grained token with permission to manage this Space).
4. Copy the token (starts with `hf_...`). You won't see it again.

### 2. Put this repo on GitHub
1. Create a new repo at https://github.com/new (private is fine), e.g. `supmol-keepalive`.
2. Push these files to it:
   ```bash
   git init
   git add .
   git commit -m "Add Space keep-alive workflow"
   git branch -M main
   git remote add origin https://github.com/<your-username>/supmol-keepalive.git
   git push -u origin main
   ```

### 3. Add the token as a GitHub secret
1. In your new GitHub repo: **Settings → Secrets and variables → Actions → New repository secret**.
2. **Name:** `HF_TOKEN`  (must be exactly this)
3. **Value:** paste your `hf_...` token.
4. Save.

### 4. Test it now
1. Go to the repo's **Actions** tab.
2. Pick **"Restart Hugging Face Space"** → **Run workflow** → **Run**.
3. Open the run and confirm you see `✅ Restart request accepted.` and HTTP `200`.

That's it. From now on it restarts the Space automatically every day.

---

## Things to know

- **Adjust the time:** edit the `cron: "0 6 * * *"` line. Format is `minute hour day month weekday`
  in **UTC**. Example: `"30 18 * * *"` = 18:30 UTC daily. Helper: https://crontab.guru
- **Manual run anytime:** Actions tab → Run workflow.
- **GitHub disables cron on idle repos:** if a repo has **no commits for 60 days**, GitHub
  pauses its scheduled workflows (it emails you a re-enable link). To avoid that, just push a
  tiny commit occasionally, or click "Run workflow" by hand once in a while.
- **If the restart ever fails with HTTP 401/403:** your token expired or lacks write access —
  generate a new one and update the `HF_TOKEN` secret.
- **Ping-only alternative:** if you ever want to just *wake* the Space instead of restarting
  it (no token needed), the second workflow step already visits the app URL; you could remove
  the restart step and keep only that.
