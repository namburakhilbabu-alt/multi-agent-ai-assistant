# Deploy Maestro — quick steps

Streamlit Community Cloud builds the app **straight from GitHub**, so deploying needs no upload command: you push to GitHub and Streamlit picks up the change.
Running locally first is optional, but it's a good 2-minute check.

---

## Part 1 — Update your local copy (VS Code terminal)

Open the project folder in VS Code → **Terminal → New Terminal** (PowerShell), then:

```powershell
cd D:\JOB\Maestro\multi-agent-ai-assistant
git fetch origin
git reset --hard origin/main
```

You should see `HEAD is now at …`, with the same commit as the top of the repo on GitHub.

> Use `reset --hard` instead of `git pull`: the GitHub history was cleaned up once, so an old copy can't pull normally. `reset --hard` makes the folder match GitHub. It discards edits to tracked files and leaves untracked folders like `.venv` alone.

---

## Part 2 — Run it locally (optional check)

```powershell
Remove-Item -Recurse -Force .venv -ErrorAction SilentlyContinue
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
copy .streamlit\secrets.toml.example .streamlit\secrets.toml
code .streamlit\secrets.toml
```

In the file that opens, replace `gsk_your_key_here` with your Groq key and save (Ctrl+S). Then:

```powershell
.venv\Scripts\python -m streamlit run streamlit_app.py
```

The browser opens at http://localhost:8501. Try **"What is 15% of 240?"**, then stop the app with **Ctrl+C** in the terminal.

These commands call `.venv\Scripts\python` directly, so you never need `Activate.ps1` and the usual "running scripts is disabled" error can't happen.
`.streamlit/secrets.toml` is git-ignored, so your key is never pushed.

---

## Part 3 — Deploy on Streamlit Community Cloud (free)

1. **Groq key:** https://console.groq.com/keys → **Create API Key** → copy it (starts with `gsk_`). You can reuse the one from DataMind.
2. Go to **https://share.streamlit.io** → **Continue with GitHub** → allow access.
3. Click **Create app** → **Deploy a public app from GitHub**.
4. Fill in:
   | Field | Value |
   |---|---|
   | Repository | `namburakhilbabu-alt/multi-agent-ai-assistant` |
   | Branch | `main` |
   | Main file path | `streamlit_app.py` |
   | App URL | pick a name, e.g. `maestro-agents` |
5. Click **Advanced settings**:
   - **Python version:** `3.12`
   - **Secrets:** paste this line with your key:
     ```toml
     GROQ_API_KEY = "gsk_your_real_key"
     ```
   - **Save**
6. Click **Deploy**. The first build takes about 2–4 minutes. Then open `https://<your-name>.streamlit.app`.
7. **Test:** click an example, or ask *"What is 15% of 240?"*. The sidebar should say **Backend: Groq**, and the answer shows *Handled by Math Agent* with the calculator tool call.

### Updating later
Edit the code, then:
```powershell
git add -A
git commit -m "what changed"
git push origin main
```
Streamlit redeploys automatically within about a minute.

### Changing the key or model later
App page → **⋮ (bottom right) → Settings → Secrets** → edit → **Save**. The app restarts by itself.

---

## If something goes wrong

| Where | Problem | Fix |
|---|---|---|
| Terminal | `python` is not recognized | Use `py` instead of `python` in Part 2 (`py -m venv .venv`) |
| Terminal | `git fetch` says "not a git repository" | `cd D:\JOB\Maestro` then `git clone https://github.com/namburakhilbabu-alt/multi-agent-ai-assistant.git`, `cd multi-agent-ai-assistant`, and continue from Part 2 |
| Terminal | `pip install` fails on an old Python | Install Python 3.12 from python.org (tick **"Add python.exe to PATH"**), close and reopen VS Code, and redo Part 2 |
| Terminal | "Port 8501 is already in use" | Add `--server.port 8502` to the run command, or close the other terminal running Streamlit |
| Terminal | Browser doesn't open | Open http://localhost:8501 yourself |
| App | "No GROQ_API_KEY found" | Locally: check `.streamlit\secrets.toml` was saved. Cloud: add it under Settings → Secrets |
| App | `401 Invalid API Key` | The key was mistyped or deleted. Create a new one at console.groq.com |
| App | "model … decommissioned / not found" | Add `GROQ_MODEL = "llama-3.3-70b-versatile"` to Secrets |
| App | "Rate limit" / 429 | Groq free-tier limit. Wait a minute and retry |
| Cloud | Build fails | App page → **Manage app** (bottom right) shows the log. Check that Python is 3.12 (to change it: delete the app and redeploy with the right version) |
| Cloud | "This app has gone to sleep" | Free apps sleep after a few days without visits. Click **"Yes, get this app back up!"** and wait about 30 seconds |
| Cloud | Repo not in the dropdown | share.streamlit.io → your avatar → **Settings → Linked accounts** → re-authorize GitHub, or paste the repo URL |
