# Troubleshooting

## Configuration errors

The bot checks `config.toml` at start. When a setting is wrong, it prints the problem and stops. For example:

```text
DISCORD_TOKEN is not set
/config/config.toml: unknown setting 'intervall'; did you mean 'interval'?
/config/config.toml: missing required setting(s) ['guild_id']
/config/config.toml: missing required setting(s) ['outputs']
/config/config.toml: [[outputs]] entry 1.channel: expected integer; Discord channel id.
['shown'] sit under [tasks.rename]; move them above it, into [tasks]
```

A setting that sits under a table header belongs to that table. Put the plain keys of a table above its sub-tables (see [Configuration](Configuration)).

A problem with `config_format` stops the bot. The log shows the path of `config.toml`, then the error:

| Error | Fix |
|---|---|
| `configuration requires a bounded positive integer format` | Add `config_format = 1` at the top of `config.toml`. |
| `configuration format is unsupported; no upgrade step is available` | Use a `config.toml` that this version supports, or install a release that reads this format. |
| `configuration was written by a newer Shazzzbot` | Upgrade the bot, or use a `config.toml` for this version. |

The container restarts on its own, so the same error repeats in the log until you correct the file. After each change to `config.toml`, recreate the bot container:

```bash
docker compose up -d --force-recreate shazzzbot
```

## Setup stops with a recovery command

When an earlier setup run stopped part way, the next run can stop and print a command with `--recover` in it. Run that command in a terminal. Before it restores anything, setup checks the backup. See [Recovery after an interrupted 1.0.x run](Upgrade-and-recovery#recovery-after-an-interrupted-10x-run).

## Logs

For a Compose install, run these commands in the install directory on the server:

```bash
docker compose ps
docker compose logs -f shazzzbot
docker compose logs docker-proxy
```

For the log of the host helper, see [Host helper](Host-helper#logs).

To get more detail for a bug report:

1. In `config.toml`, set `log_level = "debug"`.
2. Restart the bot. For a Compose install, run `docker compose restart shazzzbot` in the install directory. For a `docker-run` or `bot-only` install, run `docker restart shazzzbot`.
3. Make the problem occur again.
4. Save the log at once. For a Compose install, run `docker compose logs --since 1h shazzzbot > shazzzbot.log`. For a `docker-run` or `bot-only` install, run `docker logs --since 1h shazzzbot > shazzzbot.log 2>&1`.

> [!NOTE]
> Docker keeps about 30 MB of log for each container and then deletes the oldest lines. Debug lines fill that space faster, so save the log soon after the problem occurs. Debug turns itself off after `debug_hours` (24 by default).

Remove tokens, keys, Discord ids, host names, and IP addresses from a log before you share it (see [Share a log](#share-a-log)).

| Symptom | Cause |
|---|---|
| Docker Compose says `required variable SHAZZZBOT_INSTALL_ID is missing a value`, or the same for `HELPER_SOCKET_DIR` | `.env` does not set that variable. Run `setup.sh`, or see [Installation](Installation). |
| `panel channel 123456789012345678 not found` in the log | The channel id of an output is wrong, or the bot cannot see the channel. |
| No slash commands in Discord | The invite did not include the `applications.commands` scope. Invite the bot again. |
| A command gets no reply | See [Commands with no answer](#commands-with-no-answer). |
| `Not allowed.` | Your role or user id is not in a tier that allows the command. |
| `Maintenance mode is on: only admins can use commands.` | An admin turned on maintenance mode. It stops at its end time, or when an admin runs `/maintenance off`. |
| `maintenance state unreadable; maintenance stays on until an admin turns it off` in the log | The maintenance entry in `state_file` was not readable, so the bot turned maintenance mode on. An admin can run `/maintenance off`. |
| `The host helper is not set up.` | The `/parity` and `/vm` commands need the `[helper]` table (see [Host helper](Host-helper)). |
| `The audit channel is not set or not reachable, so changes are turned off.` | Set `audit_channel_id`, and give the bot View Channels and Send Messages in that channel. |
| `` `name` is not in restarts.allow. `` | Add a pattern for the container to `[restarts] allow` (see [Restarts](Configuration#restarts)). |
| `Docker is not configured.` | Set `[host] docker_proxy`. |
| `Blowup is not configured.` | Set `blowup_user_id`. |
| `needs the shazzzbot helper` in the Tasks section | The `[helper]` table is not set, or the bot cannot get data from the helper. Without a `[helper]` table, this row is normal. |
| `helper is unavailable or its tasks could not be read` in the log | The helper does not run, the key in `.env` does not agree with `api.key`, or `tasks` is not in `enabled`. Read the helper log. |
| `helper failed: phase=config ValueError` or a similar line from the helper | A check of the helper failed (see [Configuration check](Host-helper#configuration-check)). |
| Every service shows `missing` | `[host] docker_proxy` is not set, or the bot cannot reach the proxy. |
| `403` lines in the `docker-proxy` log | The proxy refused a request that is not on its allowlist. |

If you delete a status message, the bot posts a new one at the next update.

## Share a log

`logscrub.py` takes private values out of a saved log, so you can attach that log to an issue. It needs nothing but `python3`, and there is nothing to install. On the server, go to the directory that holds `shazzzbot.log` and run this line:

```bash
set -o pipefail; curl -fsSL https://raw.githubusercontent.com/mrchrisneal/shazzzbot/v1.1.0/shazzzbot/logscrub.py | python3 -I -B - shazzzbot.log > shazzzbot-clean.log
```

This line downloads the scrubber from release `v1.1.0` and writes its output to `shazzzbot-clean.log`. It does not change `shazzzbot.log`.

The scrubber replaces these values:

| Value | Replacement |
|---|---|
| Discord bot tokens, Discord webhook tokens, and GitHub tokens | `[token]` |
| `Authorization` header values, the user and password in a URL, URL query values with a name that contains `key`, `token`, `pass`, `secret`, `auth`, or `sig`, and the value after a name such as `token=` or `api_key:` | `[redacted]` |
| Discord ids (17 to 20 digits) after a word such as `channel`, `user`, or `role`, after a name that ends in `_id`, in a mention, or in a Discord API path | `<id-1>`, `<id-2>`, and up |
| IP addresses, except loopback addresses and `0.0.0.0` | `<ip-1>`, `<ip-2>`, and up |
| MAC addresses | `<mac-1>`, `<mac-2>`, and up |
| Email addresses | `<email-1>`, `<email-2>`, and up |
| Each `--term` value | `<term-1>`, `<term-2>`, and up |

In one run, a value always gets the same number. So `<ip-1>` on two lines means the same address.

The scrubber does not detect host names, server names, or user names. Give each one with `--term`. A term must match the log text exactly, including uppercase and lowercase. For example:

```bash
set -o pipefail; curl -fsSL https://raw.githubusercontent.com/mrchrisneal/shazzzbot/v1.1.0/shazzzbot/logscrub.py | python3 -I -B - --term Tower --term chris shazzzbot.log > shazzzbot-clean.log
```

At the end, the scrubber prints a summary in the terminal with the number of replacements in each category: `token`, `auth`, `userinfo`, `query`, `assignment`, `id`, `ip`, `mac`, `email`, and `term`. When it cannot read the log, it prints `Could not read 'shazzzbot.log'.` and exits with code `2`.

> [!IMPORTANT]
> Read `shazzzbot-clean.log` before you share it. The scrubber finds only the values in the table above. Paths stay in the file, and so do names that you did not give with `--term`.

## Commands with no answer

A command shows only loading dots, or Discord reports that the application did not respond. Either the bot is not running or it cannot reach Discord. Check the log (see [Logs](#logs)).

Discord shows the commands of every bot in every channel. The bot answers only in its commands channel, or in its status channels if `commands_channel_id` is not set. In any other channel, it sends a private reply that names its channels, and its autocomplete shows nothing.

When one Discord server has two Shazzzbot instances, both of them register the same commands. A member can pick a command that belongs to the other bot.

To fix this, limit the commands of each bot to its own channels (see [Command channels](Installation#command-channels)). If this setting is missing or wrong, the bot logs a warning at start and posts the fix to the audit channel.
