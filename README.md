# Zara external watchdog

A **free, off-phone** uptime monitor for the Zara bot. It runs on GitHub's
servers, so it can tell you the phone/bot is dead **even when the phone is
completely dead** — the alert path is GitHub → Telegram cloud → your phone's
Telegram app, never touching Termux.

## Pieces
- **`.github/workflows/uptime.yml`** — GitHub **Actions** cron (every 10 min).
  Curls the bot's `GET /ping` (through the `zara` cloudflared tunnel), and
  Telegram-messages you **only when the state flips** up↔down. (GitHub Pages
  is static and can't run a check — Actions is the engine; Pages is just the
  dashboard.)
- **`index.html` + `status.json`** — GitHub **Pages** dashboard showing a
  🟢/🔴 live status. `status.json` is rewritten by the workflow each run.

## One-time setup
1. Put this `watchdog/` folder in its **own GitHub repo** (public is fine;
   `/ping` returns no secrets). e.g. `owner/zara-watchdog`.
2. **Make an alert bot** (separate from your telethon account):
   Telegram → **@BotFather** → `/newbot` → copy the token. Then DM your new
   bot once (so it can message you), and get your numeric id from
   **@userinfobot**.
3. Repo → **Settings → Secrets and variables → Actions → New secret**, add:
   - `ZARA_PING_URL`  = `https://example.com/ping`
   - `ALERT_BOT_TOKEN` = the BotFather token
   - `ALERT_CHAT_ID`   = your numeric Telegram id
4. Repo → **Settings → Pages** → Source = **Deploy from a branch** →
   `main` / root. Dashboard is then at `https://<user>.github.io/zara-watchdog/`.
5. Repo → **Actions** tab → enable workflows → run **zara-uptime** once via
   **Run workflow** to seed `status.json` and confirm the Telegram alert.

## Notes
- GitHub's cron floor is ~5 min and can lag a few minutes under load — fine
  for "is the bot alive" monitoring.
- It only flips the alert on a **state change**, so no every-10-min spam:
  one 🔴 when it goes down, one 🟢 when it comes back.
- Tunnel must be up for `/ping` to be reachable. If cloudflared dies but the
  phone lives, the watchdog reports DOWN — which is still correct (you can't
  reach the bot), and tells you to restart the tunnel.
