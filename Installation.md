# Installation

## Setup script

`setup.sh` installs a bot node or a relay node. A bot node is the Unraid server that the bot reports on. A relay node is a machine outside that network that runs the public service checks. For a bot node, the script also prints the links for step 1 below and does the steps in [Advanced: manual install](#advanced-manual-install). It can also install the [Host helper](Host-helper).

As `root`, copy and run this line. It downloads the source of the latest release to a new folder in `/tmp` and starts `setup.sh`. To read the files first, see [The setup files](#the-setup-files).

```bash
d=$(mktemp -d) && curl -fsSL https://github.com/mrchrisneal/shazzzbot/releases/latest/download/source.tar.gz | tar -xz -C "$d" --strip-components=1 && bash "$d/setup.sh"
```

> [!IMPORTANT]
> `setup.sh` needs the full source tree beside it: `tools/`, `shazzzbot/`, and `shazzzbot-helper-unraid.py`. A copy of `setup.sh` alone stops with an error.

The script also needs `python3` 3.11 or later before it starts. It stops when it runs from `/boot`. It also stops when other users can write to a source file or its directory.

The bot node must be an Unraid server. On any other system, use `--role relay`.

### The setup files

The install line downloads one file, `source.tar.gz`, from the latest release. It holds the full source. These are the files that `setup.sh` loads. Select a file to read it on GitHub.

| File | What it does |
|---|---|
| [`setup.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/setup.sh) | Reads the options, checks the owner and permissions of each installer file, loads the files below, and asks before the first change (`-y` skips the question). |
| [`tools/setup_prereqs.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_prereqs.sh) | Checks the prerequisites, shows the method menu, checks the config in a temporary container, and after a failure puts back the previous files and containers. |
| [`tools/setup_runtime.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_runtime.sh) | Puts a time limit on each docker, git, and curl command, resets Docker, Compose, and Git environment variables, and shows the keep, upgrade, migrate, repair, or reinstall menu. |
| [`tools/setup_install_helper.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_install_helper.sh) | Downloads and verifies the helper, installs it in the helper folder, creates an API key if none exists, writes its User Scripts hook on `/boot`, and asks before it schedules or starts the helper. |
| [`tools/setup_layout.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_layout.sh) | Creates the bot folder, its backups folder, and (for a helper install) the helper folder, and makes a private work folder in `/tmp/shazzzbot-helper`. |
| [`tools/setup_source.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_source.sh) | Downloads and verifies the release source archive, or clones the git repository for compose-build, into the work folder, and for ship.sh writes the supplied .env and config.toml. |
| [`tools/setup_helper_only.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_only.sh) | Runs the `--helper-only` install and the helper checks, and writes the helper key and socket folder into the .env file of the bot. |
| [`tools/setup_session.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_session.sh) | Holds the installer lock file, deletes the temporary files when setup ends, and starts the restore from backup when setup fails. |
| [`tools/setup_detect.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_detect.sh) | Changes nothing: it finds an existing install, sets the default folders, and asks if this machine is a bot node or a relay node. |
| [`tools/setup_configure.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_configure.sh) | Runs the setup questions in a container, writes .env, config.toml, and the data folder, and saves a copy of the answers, token included, in the backups folder. |
| [`tools/setup_deploy.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_deploy.sh) | Writes compose.yaml and `docker-proxy/haproxy.cfg`, pulls or builds the image, replaces the containers of this install with docker compose or docker run, and waits for a healthy report. |
| [`shazzzbot/__init__.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/shazzzbot/__init__.py) | Sets the version number and the source URL, and Python runs it each time setup imports Shazzzbot code. |
| [`shazzzbot/helper/`](https://github.com/mrchrisneal/shazzzbot/tree/main/shazzzbot/helper) | Helper code that setup imports to find the real pool path of appdata, create the helper and `/tmp/shazzzbot-helper` folders, and run testparm for the flash share check. |
| [`shazzzbot/schema.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/shazzzbot/schema.py) | Changes nothing: it lists each config.toml setting with its type and default value for the config check. |
| [`tools/__init__.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/__init__.py) | An empty file that lets Python load the `tools/setup_*.py` files as one package. |
| [`tools/setup_answers.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_answers.py) | Saves the full .env and config.toml text, token included, to `wizard-answers.json` in the backups folder, and reuses it when either file is missing. |
| [`tools/setup_artifacts.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_artifacts.py) | Checks the release manifest and the SHA-256 digest of each download, and unpacks the source archive into the work folder with limits on paths, file count, and size. |
| [`tools/setup_bundle.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_bundle.py) | For `--helper-bundle`, reads a local helper bundle, checks each file against its manifest digest, and copies the files into the work folder. |
| [`tools/setup_config.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_config.py) | Asks the setup questions in a container, checks .env and config.toml, and with the bot token lists Discord servers and channels or, after a yes, sets the bot icon. |
| [`tools/setup_detect.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_detect.py) | Changes nothing: it reads Docker container labels, install files, and the User Scripts schedule to report what is installed, and asks GitHub for the latest release. |
| [`tools/setup_exports.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_exports.py) | Only the tests use it: it lists the SMB and NFS export paths and fails if a private folder is inside one. |
| [`tools/setup_files.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_files.py) | Reads and writes files with safety checks: it refuses symbolic links and files with the wrong owner or with group or other write access, and replaces a file only after the new copy is complete. |
| [`tools/setup_helper.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper.py) | Finds the running helper from its pid file and command line, stops it with SIGTERM, and starts it with the User Scripts hook script. |
| [`tools/setup_helper_env.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_env.py) | Backs up the .env file of the bot, then adds or updates `SHAZZZBOT_HELPER_KEY` and `HELPER_SOCKET_DIR` in it. |
| [`tools/setup_helper_only.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_only.py) | Changes nothing: it checks the identity of the helper folder, compares the installed helper with the new one, and finds if the .env of the bot needs the helper key. |
| [`tools/setup_helper_transaction.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_transaction.py) | For `--helper-only`, keeps the backups and the recovery marker in the `transactions` folder of the helper, and puts the backups back after a failure. |
| [`tools/setup_layout.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_layout.py) | Reads and writes `.setup-state`, names the image tags of this install, and rewrites compose.yaml for the new image or, after a failure, the previous image. |
| [`tools/setup_manage.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_manage.py) | The shell files call it as `fs` for each file step: path and owner checks, safe reads and writes, backups, restores, digest checks, and helper start and stop. |
| [`tools/setup_pack.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_pack.py) | For ship.sh, unpacks the shipped git objects in the source folder under `/tmp` and checks out the given commit with `git reset --hard`. |
| [`tools/setup_schedule.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_schedule.py) | Builds the User Scripts hook script that runs the helper, and adds an At Startup of Array entry for it to the User Scripts `schedule.json` on `/boot`. |
| [`tools/setup_schema.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_schema.py) | Changes nothing: it checks config.toml against the settings schema, reports errors, and builds a copy with the missing defaults added as comments. |
| [`tools/setup_ship.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_ship.py) | Only ship.sh uses it: on the target host it receives the uploaded archive in `/tmp/shazzzbot-helper` and runs setup.sh with compose-build. |
| [`tools/setup_transaction.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_transaction.py) | Backs up each file before setup replaces it, puts the backups back after a failure, writes the migrated config.toml, and keeps only the newest `--keep` backups (default 5). |

> [!NOTE]
> setup.sh imports `shazzzbot/__init__.py`, `shazzzbot/schema.py`, `shazzzbot/helper/`, and `tools/__init__.py`, so the table lists them. It checks the owner of `shazzzbot-helper-unraid.py` and does not run it, because the helper comes from the release download or from `--helper-bundle`. It does not run `tools/build_helper.py`, which appears only in the `--help` text.

### Methods

The script checks every prerequisite and shows the result in one table. Each line is `ok`, or `MISSING` with the command or Unraid step that fixes it. The menu then offers only the methods that have all their prerequisites. Type `r` to check again after a fix, or `c` to stop.

| Method | What it runs | Node |
|---|---|---|
| `compose-image` | Docker Compose with the published image `ghcr.io/mrchrisneal/shazzzbot` | bot or relay |
| `compose-build` | Docker Compose with an image built from a git clone of the `--branch` (default `main`) | bot or relay |
| `docker-run` | `docker run` commands on the `shazzzbot` network, with no Compose | bot or relay |
| `bot-only` | the bot container alone, with no docker-proxy | bot |

The image methods are `compose-image`, `docker-run`, and `bot-only`. They download the source archive of one release and check its SHA-256. They pin the image to the digest of that release. Use `--version vX.Y.Z` to choose the release. Without it, the script uses the latest release. If the latest release is older than the installed one, the script stops unless you give `--version`.

For each bot method except `bot-only`, the script installs `docker-proxy/haproxy.cfg` into the install directory. Without the docker-proxy, the Docker section and the `/docker` commands do not work.

The table covers these items:

- The tools: `root`, Unraid (bot node), `python3` 3.11 or later, `flock`, Docker, `docker compose` v2, `git`, `curl`, and `tar`.
- Access to `github.com` and `ghcr.io`.
- Free space for Docker, 1024 MiB or more.
- A trusted, writable install directory.
- The Docker socket, for the docker-proxy.
- Port `8443` free, for a relay.
- The Discord values or relay names, with `--unattended`.

For the helper, the table also covers `/usr/bin/python3` 3.11 or later, the User Scripts plugin, and a writable flash drive. If only the helper prerequisites fail, type `s` to continue without the helper.

### Paths

| Path | Content |
|---|---|
| `/mnt/user/appdata/shazzzbot` | The bot install: `.env`, `config.toml`, `data/`, and the Compose files. The script uses the real pool path of this share. Change it with `--dir`. |
| `/mnt/user/appdata/shazzzbot/backups` | The backups. Change it with `SHAZZZBOT_BACKUP_DIR`. |
| `/var/lib/shazzzbot-relay` | The relay install. |
| `/mnt/user/appdata/shazzzbot-helper` | The [Host helper](Host-helper) files. |
| `/boot/config/plugins/user.scripts/scripts/shazzzbot-helper` | The User Scripts hook that starts the helper. |
| `/tmp/shazzzbot-helper` | Temporary build files and the helper socket. |

### Discord setup in the script

For a bot node, the script asks these questions and prints direct links:

1. Open <https://discord.com/developers/applications> and click **New Application**.
2. Enter the Application ID. This is optional. With it, the script prints the links to `https://discord.com/developers/applications/<APP_ID>/information` and `https://discord.com/developers/applications/<APP_ID>/bot`.
3. On the bot page, click **Reset Token** and paste the token. The input is hidden. The bot needs no privileged intents.
4. Open the invite link that the script prints: `https://discord.com/oauth2/authorize?client_id=<APP_ID>&scope=bot+applications.commands&permissions=117760`.
5. Choose the server, then the status channels, the commands channel, and the audit channel from numbered menus. The script reads the lists from Discord with the bot token. If the bot is in no server yet, the script shows the invite link again.

After the choice, the script prints a link to each channel, `https://discord.com/channels/<GUILD_ID>/<CHANNEL_ID>`, so you can check it. Each status channel and the audit channel must be different. The commands channel and the audit channel are optional. To type an id by hand, type `m` in a menu. To copy an id, turn on User Settings > Advanced > Developer Mode in Discord. Then right-click the server or channel and click Copy ID.

The script also offers to set the Shazzzbot icon on the application and on the bot user. If Discord refuses, download <https://raw.githubusercontent.com/mrchrisneal/shazzzbot/main/assets/icon.png> and upload it on the General Information page.

The script writes `.env` and `config.toml` only if they do not exist. When it creates `.env`, it also asks for an optional relay: the `RELAY_URL`, `RELAY_KEY`, and `RELAY_FINGERPRINT` values.

### Server questions

When the script creates `config.toml`, it first looks at the server and changes nothing. It finds these items:

- The IP address and the time zone of the server.
- The containers that run, and the web page address from the Unraid **WebUI** setting of each container.
- Netdata on port `19999` of the server.
- A Jellyfin container that answers.
- The UPS names that a NUT server on port `3493` of the server lists.

After the channels, the script asks these questions in this order. For a yes or no question, an empty answer means yes. For a menu, an empty answer means none:

1. The time zone. The default is the time zone that it found, or `UTC`.
2. The UPS. It offers the UPS that it found. If it found none, it asks for `name@host:port`.
3. Netdata. It offers the URL that it found. If it found none, it prints a link to [Netdata](#optional-netdata) and asks for a URL.
4. Jellyfin, only when it also creates `.env`. It offers the URL that it found. If it found none, it asks for a URL. Then it asks for the API key.
5. The containers that `/docker` can restart, from a menu.
6. The Discord roles for each permission tier: admin, operate, and view. Then it asks to give the server owner the admin tier, and if `/blowup` pings the owner.
7. Service checks. It offers the containers that have a web page, then asks for more checks by hand.
8. Up to 3 Forgejo or GitHub forges, only when it also creates `.env`.

The role menus and the owner questions need an answer from Discord. Without one, the script prints a link to [Permissions](Configuration#permissions) and skips them. It checks each answer with the same rules as the bot.

> [!IMPORTANT]
> The script finds each address from the server, but the bot opens it from its container. If the bot container cannot reach an address, answer no and set a different address in `config.toml` later.

### Relay node

Run `bash setup.sh --role relay` on the relay machine. The relay needs Docker, port `8443`, and the names that it may check (`--relay-allow`). The script also asks for optional extra bot keys (`RELAY_KEYS`). The relay runs the same image with `SHAZZZBOT_ROLE=relay`.

After the first start, the script prints the `RELAY_URL`, `RELAY_KEY`, and `RELAY_FINGERPRINT` lines:

1. Put the lines in the `.env` file of the bot.
2. Put the public address of the relay machine in `RELAY_URL`.
3. Open TCP port `8443` to the relay machine.
4. Recreate the bot.

If the relay kept its key from an earlier start, the script does not print the lines. The fingerprint is then in the relay log.

### Actions on an install

When the script finds an install, it offers these actions. `--action NAME` selects one with no menu.

| Action | What it does |
|---|---|
| `keep` | Changes nothing. The default in the menu. |
| `upgrade` | The same as `--upgrade`. |
| `migrate` | Bot node only. Adds the available defaults to `config.toml` as comments, and leaves the containers unchanged. |
| `repair` | An upgrade that also creates a missing `.env` or `config.toml`. |
| `reinstall` | An upgrade that also recreates the containers. |

Before `migrate` changes `config.toml`, it saves the old file as `config.toml.bak-<version>` beside it.

With `--unattended` or `--dry-run` and no `--action`, the script selects `repair` for a partial install. It selects `keep` for a current install, and `upgrade` for all other installs.

To change the method or the role of an install, stop it first. Then remove `.setup-state` from the install directory and run the script again.

### Upgrades and unattended runs

To upgrade, run the install line again and choose `Upgrade`. To skip that question, add `--upgrade` at the end of the line. The upgrade uses the role and the method that the last successful setup recorded. If `--role` names a different role, the script stops: a change of role needs a fresh install. An upgrade never creates `.env` or `config.toml`.

An image method pulls the new release and recreates the containers. `compose-build` clones the branch again and builds a new image. If the new version does not report healthy within 180 seconds, the script restores the backup. It then starts the previous version again.

An upgrade also updates an installed helper.

For cron, add `--unattended` and `--method`. The script then asks no questions. For a new bot install, it takes the token from `SHAZZZBOT_DISCORD_TOKEN`, and the ids from `--guild-id` and `--status-channel`. For a new relay install, it needs `--relay-allow`. `--set-icon` sets the icon with no question.

`--dry-run` shows each action and changes nothing. `--help` shows all options and the environment variables that change the paths.

| Option | Use |
|---|---|
| `--role bot\|relay` | The node type. |
| `--method NAME` | The install method. |
| `--version vX.Y.Z` | The release for the image methods. |
| `--upgrade` | Upgrade the install. |
| `--action NAME` | `keep`, `upgrade`, `migrate`, `repair`, or `reinstall`. |
| `--helper`, `--no-helper` | Install or update the helper, or leave it alone. |
| `--helper-only` | Install only the helper, with no bot deployment. |
| `--helper-bundle DIR` | Use a verified local helper bundle. |
| `--accept-flash-share` | Permit a writable SMB export of the flash drive for the helper. |
| `--unattended`, `-y`, `--yes` | Ask no questions. |
| `--dry-run`, `-n` | Show each action and change nothing. |
| `--dir DIR` | The install directory. |
| `--branch NAME` | The git branch for `compose-build`. The default is `main`. |
| `--keep N` | The number of backups to keep, 1 to 100. The default is 5. |
| `--app-id`, `--guild-id`, `--status-channel`, `--audit-channel`, `--commands-channel` | The Discord ids. |
| `--timezone NAME` | The time zone, for example `America/Los_Angeles`. |
| `--relay-allow NAMES` | The names that a relay may check, separated by spaces. |
| `--set-icon` | Set the icon with no question. |

These environment variables answer the setup questions. When one is set, the script uses it and does not ask that question. With `--unattended`, the script uses no value that it found on the server, except the time zone.

| Variable | Option | Value |
|---|---|---|
| `SHAZZZBOT_DISCORD_TOKEN` | none | The bot token. |
| `SHAZZZBOT_APP_ID` | `--app-id` | The Application ID. |
| `SHAZZZBOT_GUILD_ID` | `--guild-id` | The server id. |
| `SHAZZZBOT_STATUS_CHANNEL_ID` | `--status-channel` | The status channel ids, separated by commas. |
| `SHAZZZBOT_COMMANDS_CHANNEL_ID` | `--commands-channel` | The commands channel id. |
| `SHAZZZBOT_AUDIT_CHANNEL_ID` | `--audit-channel` | The audit channel id. |
| `SHAZZZBOT_TIMEZONE` | `--timezone` | The time zone. Without it, the script uses the time zone that it found, or `UTC`. |
| `SHAZZZBOT_UPS` | none | The NUT UPS, as `name@host:port`. |
| `SHAZZZBOT_NETDATA_URL` | none | The Netdata URL. |
| `SHAZZZBOT_JELLYFIN_URL` and `SHAZZZBOT_JELLYFIN_KEY` | none | The Jellyfin URL and API key. The script uses them only when it creates `.env`, and skips Jellyfin when the key is missing. |
| `SHAZZZBOT_RESTART_ALLOW` | none | The container names for `[restarts]` `allow`, separated by spaces or commas. |
| `SHAZZZBOT_PERMS_ADMIN_ROLES`, `SHAZZZBOT_PERMS_OPERATE_ROLES`, and `SHAZZZBOT_PERMS_VIEW_ROLES` | none | The role ids for each permission tier, separated by spaces or commas. |
| `SHAZZZBOT_RELAY_URL`, `SHAZZZBOT_RELAY_KEY`, and `SHAZZZBOT_RELAY_FINGERPRINT` | none | The relay values for the `.env` file of the bot. |
| `SHAZZZBOT_RELAY_ALLOW` | `--relay-allow` | The names that a relay may check, separated by spaces. |
| `SHAZZZBOT_RELAY_KEYS` | none | The extra bot keys of a relay, separated by spaces. |
| `SHAZZZBOT_SET_ICON` | `--set-icon` | `1` sets the icon with no question. |

The exit codes are:

- `0`: success.
- `1`: a failure, a missing value or prerequisite, or a cancel.
- `2`: an incorrect option.
- `130` or `143`: the script got an interrupt or a stop signal.

> [!WARNING]
> `--accept-flash-share` lets each person who can write to the flash share run code as `root`.

> [!NOTE]
> Before a change, the script backs up `.env`, `config.toml`, the Compose files, `haproxy.cfg`, and the helper files to `backups/`. It keeps the last 5 backups. It never removes Docker images or volumes.

The script keeps the `.env`, `config.toml`, helper `config.json`, and `api.key` files that exist. In `.env`, it changes only the two helper lines: `SHAZZZBOT_HELPER_KEY` and `HELPER_SOCKET_DIR`.

### Unraid template

`unraid/shazzzbot.xml` adds the bot in the Unraid Docker page with the published image. The template runs the bot container only. The Docker section and the `/docker` commands need the docker-proxy, and the Tasks section needs the host helper. `setup.sh` sets up both. Without them, the bot runs in bot-only mode: leave `docker_proxy` out of the `[host]` table in `config.toml`.

Before the first start, do these steps:

1. Create `config.toml` with mode `600` and owner `10001`.
2. Create a data directory with owner `10001`.
3. Create the `shazzzbot` Docker network: `docker network create shazzzbot`.

For a relay, set **Node role** to `relay` and fill in **Relay names** and **Relay port**.

## 1. Create the Discord application and bot

1. Open the Discord Developer Portal at <https://discord.com/developers/applications>.
2. Click **New Application**, type a name, and accept the terms.
3. On the **Bot** page, click **Reset Token** and copy the token. You need it in step 4.
4. On the same page, set **Public Bot** to off, so that only you can add the bot to a server.

> [!WARNING]
> The bot token gives full control of the bot. Do not share it, paste it in a chat, or commit it. If it leaks, click **Reset Token** again.

The bot asks Discord only for the `Guilds` gateway intent (an intent is a category of events the bot receives). `Guilds` is not a privileged intent, so leave all three privileged intent switches on the **Bot** page off.

## Optional: Netdata

[Netdata](https://github.com/netdata/netdata) watches the server and raises alarms, for example for a full disk. The bot adds those alarms to the alerts on the panel. The bot reads only the alarm list, `/api/v1/alarms`. Without Netdata, the alerts come only from the checks of the bot itself.

The bot was tested with the `netdata/netdata:stable` image, version 2.12.3, with its default configuration. To install it on Unraid:

1. In the Unraid web UI, go to **Apps** and search for `netdata`.
2. Select the Netdata template by Data-Monkey. Its repository is `netdata/netdata:stable`.
3. Keep the default values and click **Apply**. The template uses host networking and port `19999`.
4. Make sure that Netdata answers: `curl -s http://<server-ip>:19999/api/v1/alarms`. The output is JSON.
5. In `config.toml`, add the URL, then restart the bot:

   ```toml
   [netdata]
   url = "http://<server-ip>:19999"
   ```

To leave out an alarm, see [Netdata](Configuration#netdata).

## Advanced: manual install

These steps install the bot without `setup.sh`. Do [1. Create the Discord application and bot](#1-create-the-discord-application-and-bot) first.

### 2. Invite the bot to the server

> [!TIP]
> `setup.sh` prints an invite link with these permissions after it asks for the Application ID. Open that link and add the bot to your server. Do the steps below only for a manual install.

1. On the **OAuth2** page, open the **URL Generator**.
2. Under **Scopes**, select `bot` and `applications.commands`.
3. Under **Bot Permissions**, select these permissions:
   - View Channels
   - Send Messages
   - Embed Links
   - Attach Files
   - Read Message History
4. Open the generated URL in a browser and select your server.

The permission integer for that set is `117760`. The bot needs the same five permissions in each status channel. In the audit channel and the commands channel, it needs View Channels and Send Messages. `/blowup` also needs Send Messages in the channel where you use it.

> [!NOTE]
> The bot works in one Discord server only. When it finds itself in a different server, it leaves that server.

### 3. Get the Discord ids

> [!TIP]
> `setup.sh` lists the servers and text channels that the bot can see, so you pick them from a menu. Do this step by hand only for a manual install.

1. In Discord, open **User Settings > Advanced** and set **Developer Mode** to on.
2. Right-click the server icon and click **Copy Server ID**. This is `guild_id`.
3. Right-click the status channel and click **Copy Channel ID**. This is the `channel` of the first `[[outputs]]` block.
4. Right-click the audit channel and click **Copy Channel ID**. This is `audit_channel_id`.
5. For each role that gets a permission tier, open **Server Settings > Roles**, right-click the role, and click **Copy Role ID**.
6. For each person that gets a permission tier, right-click the name and click **Copy User ID**.
7. Optional: copy the channel id of a commands channel, for `commands_channel_id`, and the user id that `/blowup` pings, for `blowup_user_id`.

Use a separate, private channel for the audit channel. The bot posts there each time a person makes a change.

### 4. Create the configuration files

> [!TIP]
> `setup.sh` creates `.env` and `config.toml` for you, sets their owner and mode, and creates the data directory. Do this step by hand only for a manual install.

On the Unraid server, download the repository and create the two files:

```bash
cd /mnt/user/appdata
git clone https://github.com/mrchrisneal/shazzzbot.git shazzzbot
cd shazzzbot
cp .env.example .env
cp config.example.toml config.toml
```

1. Open `.env` and put the bot token after `DISCORD_TOKEN=`.
2. Add an install id to `.env`. Compose and `deploy.sh` stop without it:

   ```bash
   echo "SHAZZZBOT_INSTALL_ID=$(openssl rand -hex 16)" >> .env
   ```

3. Keep `HELPER_SOCKET_DIR=/tmp/shazzzbot-helper/socket` from `.env.example`. Docker creates the directory if it does not exist.
4. Open `config.toml`. Keep `config_format = 1`, and set `guild_id`, `audit_channel_id`, and the `channel` of the first `[[outputs]]` block. Add one more `[[outputs]]` block for each more status channel (see [Outputs](Configuration#outputs)).
5. Each tier table has a `roles` list and a `users` list: `[perms.view]`, `[perms.operate]`, and `[perms.admin]`. Add the ids that get that tier (see [Permissions](Configuration#permissions)).
6. Set `allow` in the `[restarts]` table if people must restart containers from Discord (see [Restarts](Configuration#restarts)).
7. Protect the files and create the data directory. The bot runs as user id `10001` inside its container:

```bash
chmod 600 .env config.toml
chown 10001 config.toml
mkdir -p data
chown 10001 data
```

> [!IMPORTANT]
> Create `config.toml` before the first start. If the file does not exist, Docker creates an empty directory with that name, and the bot cannot start.

The bot reads tokens and keys only from the environment, that is from `.env`. A setting that `config.toml` does not know stops the bot with an `unknown setting` error. For the full list of variables, see [Environment variables](Configuration#environment-variables).

For every setting, see [Configuration](Configuration).

### 5. Start the bot

> [!TIP]
> `setup.sh` starts the bot and checks that it can reach the configured channels. Do this step by hand only for a manual install.

On the Unraid server, in the repository directory:

```bash
docker compose up -d --build
```

Compose builds one image from `Dockerfile`, pulls the `haproxy` image, and starts two services:

- `shazzzbot`: the bot.
- `docker-proxy`: a filter in front of the Docker socket (see [Security model](Security-model)).

For the Tasks section and the UPS shutdown setting, install the [Host helper](Host-helper) on the server.

The status message appears in the status channel after the first poll. The slash commands appear in your server when the bot connects.

## Deployment from another machine

`deploy.sh` copies the project to the server over SSH and `rsync`, and starts it there:

```bash
./deploy.sh tower
./deploy.sh tower /mnt/user/appdata/shazzzbot
```

The first argument is an SSH host name. The second argument is the directory on the server, and its default is `/mnt/user/appdata/shazzzbot`.

For each server, the script can use its own files. If `config.<host>.toml` or `.env.<host>` exists on the local machine, the script uses it in place of `config.toml` or `.env`. For example, `./deploy.sh tower` uses `config.tower.toml` when that file exists. On the server, the files always get the names `config.toml` and `.env`.

The script does these steps in this order:

1. It stops with an error if the selected `.env` file or config file is missing on the local machine.
2. It stops with an error if the selected `.env` file has no `SHAZZZBOT_INSTALL_ID` value.
3. It runs `./test.sh`, and stops if a test fails.
4. It copies `VERSION`, `compose.yaml`, `Dockerfile`, `.dockerignore`, `requirements.txt`, `shazzzbot/`, `docker-proxy/`, `docs/demo/`, and `tools/preview_assets.py` to the server. It deletes files on the server that are not in the local copy.
5. It copies the two files to `.env` and `config.toml` with mode `600`.
6. On the server, it creates `data/` and gives `data/` and `config.toml` to user id `10001`. It stops if `data` is a symbolic link.
7. It runs `docker compose up -d --build --remove-orphans`, then recreates `docker-proxy` so that it loads the new proxy configuration. Then it runs `docker compose ps`.

The SSH user must be able to run `docker` and `chown` on the server. On Unraid, that is `root`.
