# Apex Discord Bot

Apex combines server moderation, safety tools, community utilities, and quick games in one Discord bot. The repository also includes a web dashboard and API.

## Run the bot

1. Install Python 3.10 or newer and the project dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

2. Create a Discord application and bot, then enable the privileged **Server Members**, **Message Content**, and **Presence** gateway intents in the Discord Developer Portal. The bot currently requests all intents.

3. Set the bot token in your terminal and start the bot:

   ```powershell
   $env:DISCORD_TOKEN = "your bot token"
   python discord_bot.py
   ```

   Keep the token private and do not commit it to the repository. Slash commands sync when the bot connects.

The bot uses `discord.py` 2.4 or newer, `aiohttp`, and `flask` from `requirements.txt`. The requirement pins the compatible major version range.

## Moderation and safety

Moderation commands use Discord permissions and role hierarchy checks. The bot includes kick, ban, softban, unban, timeout, channel slowmode/lock controls, role changes, warnings, message cleanup, and moderation case history. Actions create numbered cases; staff can use `/moderation mod-case` with **View Audit Log** to inspect one.

Run `/moderation set-mod-log` and select a channel hidden from `@everyone` to enable case logs and private member reports. Other safety tools are `/moderation unwarn`, `/moderation purge-user`, `/moderation automod-status`, and `/moderation report`. The bot needs **View Channel**, **Send Messages**, and **Embed Links** in the staff channel.

The existing dashboard stores per-server word filter, anti-spam, and anti-link settings in `automod_settings.json`. These checks start disabled. Enable the protections you want in the dashboard; `/moderation automod-status` shows the saved settings and `/deploy-rules` publishes or updates the configured word filter as a Discord AutoMod rule. Run `/deploy-rules` again after disabling the dashboard word filter to disable its native rule too. Message filtering needs **View Channel**, **Manage Messages**, and the Message Content intent.

## Entertainment

The bot includes social prompts, trivia, dice, and other existing fun commands, plus `/game tictactoe` and a private `/game quiz`. Related moderation and game commands are grouped to stay within Discord's slash-command registration limit. In Discord, type `/` and search for a command to see its options.

## Bot permissions

Grant only the server permissions the features you plan to use. Moderation actions need their matching permissions, such as **Kick Members**, **Ban Members**, **Moderate Members**, **Manage Messages**, **Manage Channels**, and **Manage Roles**. Native AutoMod rule deployment needs **Manage Server**. The bot also needs **View Channel**, **Send Messages**, and **Embed Links** for normal replies and staff logs.

The bot stores warnings, settings, and moderation cases in JSON files beside `discord_bot.py`; keep those files on persistent storage and back them up with the deployment.
