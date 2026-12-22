# Vain Discord Bot

A modular Python Discord bot for moderation, security, and community automation.

## Features

- Prefix and slash commands through `discord.py` hybrid commands
- Timeout, kick, ban, purge, warn, slowmode, lock, and unlock
- Warning database and moderation settings
- Invite, external link, and caps-lock auto moderation
- Welcome and autorole automation
- Server and member information
- Modular cogs for adding command families

## Setup

1. Create a Discord application and bot.
2. Enable **Server Members Intent** and **Message Content Intent** in the Developer Portal.
3. Invite the bot with bot and application commands scopes.
4. Install and configure:

```bash
cd /root/discord-all-in-one
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Set `DISCORD_TOKEN` and any optional settings in `.env`, then run:

```bash
python bot.py
```

## VPS deployment

Docker:

```bash
docker compose up -d --build
docker compose logs -f
```

Systemd:

```bash
sudo useradd --system --home /opt/discord-all-in-one discord
sudo cp -a . /opt/discord-all-in-one
sudo chown -R discord:discord /opt/discord-all-in-one
sudo cp deploy/discord-bot.service /etc/systemd/system/discord-bot.service
sudo systemctl daemon-reload
sudo systemctl enable --now discord-bot
```

Keep `.env` private and restrict Discord permissions to only what the server needs.
