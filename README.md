# dsw

Python script that bulk deletes your own Discord messages, found through the message search API.

> [!WARNING]
> Deletion is permanent, there is no preview or confirmation, and it starts as soon as you run it.
> Automating a user account is against Discord's terms of service and can get the account banned.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cp .env.example .env               # fill it in
python main.py
```

## Credentials

1. Open [Discord Canary](https://canary.discord.com) in your browser and press **F12**.
2. **Network** tab: reload, open a request to `@me` or `profile`, copy the `authorization` request header.
3. **Application** tab, **Cookies**: copy `__dcfduid`, `__sdcfduid`, and `cf_clearance` and
   `__stripe_mid` if present.

Both are secrets that give access to your account. `.env` is gitignored.

## Configuration (.env)

| Variable | Required | Description |
|---|---|---|
| `DISCORD_TOKEN` | yes | the `authorization` header |
| `DISCORD_USER_ID` | yes | your user ID (Developer Mode, right click your profile) |
| `COOKIE_DCFduid` | yes | `__dcfduid` |
| `COOKIE_SDCFduid` | yes | `__sdcfduid` |
| `COOKIE_CF_CLEARANCE` | no | `cf_clearance` |
| `COOKIE_STRIPE_MID` | no | `__stripe_mid` |
| `Excluded_channels` | no | channel or user IDs to keep, e.g. `['123456789']` |
| `LOG_LEVEL` | no | `debug`, `info` (default), `warning`, `error`, `critical` |

## Behavior

- Searches messages authored by `DISCORD_USER_ID`, 25 per page, newest first, following the cursor.
- Skips call records (message type 3) and excluded channels.
- Waits about 2 seconds between deletions and backs off when rate limited.
- Logs each message and prints a summary at the end. Log messages are in Spanish.

## License

[MIT](LICENSE)
