# ev loader bot - free Render deploy

Your developer's Telegram shop bot, rebranded to **ev loader**, with every secret
moved out of the files and into Render environment variables.

## What changed vs. the original zip

| File | Change |
|---|---|
| `config.py` | `BOT_TOKEN`, `ADMIN_ID`, `ADMIN_IDS`, `ADMIN_PIN`, `PANEL_PIN`, `API_MID`, `UPI_ID`, `QR_API_URL`, `VERIFY_API_URL`, `BOT_NAME`, `ADMIN_USERNAME`, `PANEL_LOGO_URL` all read from environment variables. `BOT_NAME` defaults to `ev loader`. `ADMIN_PORT` follows Render's `PORT`. |
| `bot.py` | Stops with a clear message if `BOT_TOKEN` is missing. |
| `admin.py` | Flask session secret is random instead of the hardcoded string. |
| `Dockerfile` | Health check uses `$PORT` instead of a fixed 3000. |
| `render.yaml` | `plan: free`, no paid disk, secrets declared with `sync: false`. |

The shop logic, pricing, emojis and admin pages are unchanged.

## Environment variables to set in Render -> Environment

| Key | Value |
|---|---|
| `BOT_TOKEN` | your token from @BotFather |
| `ADMIN_ID` | your own numeric Telegram ID (from @userinfobot) |
| `ADMIN_IDS` | same ID, or `111,222` for several admins |
| `ADMIN_PIN` | a new PIN for the web panel |
| `API_MID` | your PayTM merchant MID |
| `UPI_ID` | the UPI ID that must receive customer money |
| `PAYTM_MERCHANT_KEY` | your PayTM secret key - required, the new verify.php needs it |
| `ADMIN_USERNAME` | your Telegram @handle, without the @ (optional) |
| `FLASK_SECRET` | optional; any long random string |

## Local test (optional)

```bash
pip install -r requirements.txt
BOT_TOKEN="123:abc" ADMIN_ID="123" ADMIN_PIN="pin" python start.py
```

## Data on the free plan

`/app/data` is wiped whenever the service restarts or redeploys. The bot zips
that folder and sends it to your admin chat every hour. After a restart, send
that zip back to the bot and use `/newdata` to restore.
