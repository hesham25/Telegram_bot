# Telegram Bot Starter

A minimal Telegram bot scaffold in Python: admin-only command handling and a resilient send loop that retries until a message goes through.

## What it does

- Restricts commands to a list of admin chat IDs
- Provides a `/help` command handler as the pattern for adding more
- Sends messages with an automatic retry loop, so a transient API error does not drop an alert

## Tech stack

- Python 3
- python-telegram-bot (v13 Updater API)

## Setup

1. Install the dependency:

   ```
   pip install python-telegram-bot==13.15
   ```

2. In `BOT.py`, replace the placeholders with your bot token from BotFather and your chat ID in `ADMIN_LIST`. Never commit a real token.

3. Run it:

   ```
   python BOT.py
   ```

## Tests

No automated tests. This is a small starter kept for reference; the Amazon monitoring repository shows the same bot pattern running a full alerting workload.
