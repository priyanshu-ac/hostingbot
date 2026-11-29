# 🤖 Script Hosting Telegram Bot

Host and run **Python (`.py`), JavaScript (`.js`) and `.zip`** scripts straight from Telegram.
Users upload a file, the bot installs the packages, starts it, and gives Start / Stop / Restart / Delete / Logs buttons.

## ✨ Features
- 📤 Upload `.py`, `.js` or `.zip` and run it instantly (all missing packages are installed automatically)
- 📂 Manage files: Start, Stop, Restart, Delete, Logs
- ♻️ Same file name uploaded again → the old file is renamed, the new one takes the name
- 🔁 Scripts that were running are restarted automatically after the server restarts
- 💳 Subscriptions, 📢 broadcast, 🔒 bot lock, 👑 multiple admins
- ✏️ Owner username can be changed from the **Admin Panel** (no code edit needed)
- 🎨 Colored buttons (blue / green / red)
- 👋 New users see the updates channel once on their first `/start`

## ⚙️ Settings (.env)
Only two values are required:

| Name | What it is |
|------|-----------|
| `BOT_TOKEN` | Token from [@BotFather](https://t.me/BotFather) |
| `ADMIN_ID` | Your numeric Telegram ID (get it from [@userinfobot](https://t.me/userinfobot)) |

Optional: `OWNER_USERNAME`. After the bot runs, use **Admin Panel → ✏️ Set Username** instead.

## 💻 Run on your computer / phone (Termux)
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
pip install -r requirements.txt
cp .env.example .env      # then open .env and fill BOT_TOKEN and ADMIN_ID
python main.py
```

## 🚀 Deploy on Render (step by step)

1. **Push the code to GitHub**
   - Create a new repository on GitHub.
   - Upload `main.py`, `requirements.txt`, `.gitignore`, `.env.example`, `README.md`.
   - ❌ Do **not** upload your real `.env` file (`.gitignore` already blocks it).
2. **Create a Render account** at [render.com](https://render.com) and log in with GitHub.
3. Click **New +** → **Web Service** → choose your repository (give Render access if asked).
4. Fill the form:
   - **Name:** anything, e.g. `script-host-bot`
   - **Region:** nearest to you
   - **Branch:** `main`
   - **Runtime:** `Python 3`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `python main.py`
   - **Instance Type:** `Free`
5. Scroll to **Environment Variables** → **Add Environment Variable**:
   - `BOT_TOKEN` = your bot token
   - `ADMIN_ID` = your Telegram numeric ID
   - `PYTHON_VERSION` = `3.11.9`
6. Click **Create Web Service**. Wait until the log shows **"Starting polling..."**.
7. Open your bot in Telegram and send `/start`. 🎉
8. Open **Admin Panel → ✏️ Set Username** and set your username.

### Keep it awake (free plan)
Render's free web service sleeps after about 15 minutes without visits.
1. Copy your service URL from the Render dashboard (like `https://your-app.onrender.com`).
2. Make a free monitor at [uptimerobot.com](https://uptimerobot.com) → **HTTP(s)** → paste the URL → interval **5 minutes**.

### ⚠️ Good to know
- On the free plan the disk is **temporary**: uploaded files and the database are lost when the service redeploys. For permanent storage use a paid Render **Disk** mounted at the project folder.
- Free instances have limited RAM (512 MB). Keep hosted scripts small.
- `.js` scripts need Node.js on the server. If your Render environment has no Node.js, only Python scripts will run.
- If you change `BOT_TOKEN` or `ADMIN_ID`, edit them in Render → **Environment**, then redeploy.
- Never share your token. If it leaks, revoke it in @BotFather (`/revoke`).

## 🔒 Please keep the credit
Please keep the credit and the updates-channel link inside the code. The bot checks its own configuration and will refuse to start if that part is removed or changed.

## 🙏 Credits
Made by **ZERO CODE** — AI-built apps and games, no coding needed.
📢 Telegram: [t.me/zerocodeyt](https://t.me/zerocodeyt)
