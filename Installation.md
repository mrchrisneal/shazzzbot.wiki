# Installation

## Quick start

The Unraid server must have these items:

- Bash and access to the `root` account. Open **Terminal** in the Unraid web interface and use the `root` account.
- `python3` 3.11 or later. If **Apps** is missing, install the Community Applications plugin first. In **Apps**, search for "Python 3 for UNRAID" and install it.
- `flock`, `curl`, `tar`, `gzip`, `ssh-keygen`, and `sha256sum`.

Setup checks the remaining prerequisites. For each one that is missing, it tells you how to fix it.

1. Make the Discord application and the bot (see [Discord application and bot](#discord-application-and-bot)).
2. Run this command as `root` on the Unraid server:

   ```bash
   d=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh install
   ```

3. Choose `bot`. If the method menu offers `compose-image`, choose it to use the published image.
4. Choose a Discord text channel for the status panel. The commands and audit channels are optional.
5. When setup finishes, look for the panel in your status channel.

`shazzzbot.sh` is a small file that comes with the release. It downloads the release and uses its built-in key to check the release signature. Next, it checks the archive hash, extracts the source, and runs `setup.sh`. It stops before setup runs if a download fails or if it cannot create a temporary directory. It keeps the extracted folder, so that the recovery commands from setup can use it.

The fingerprint of the release signing key is `SHA256:J3QiREDolckWadYUOdNolc2h5m0m6nL4cYLoTR8E8hs`. Compare it with a fingerprint that you get from another source. Before you run `shazzzbot.sh`, you can check the file itself. See [Verify by hand](Manual-install#verify-by-hand).

Commands have this form: `bash shazzzbot.sh COMMAND [--version vX.Y.Z] [setup options]`.

| Command | What it does |
|---|---|
| `install` | Installs a relay node or a bot node, and accepts the setup options. To install or update only the [Host helper](Host-helper), use `install --helper-only`. |
| `upgrade` | Upgrades the role and method on record. To upgrade only the helper, use `install --helper-only`. See [Upgrade and recovery](Upgrade-and-recovery). |
| `verify` | Compares the installed files with the signed manifest, and does not change the installation. Exit code `0` means pass, `1` means fail, and `2` means incomplete or cannot check. See [File verification](Manual-install#file-verification). |
| `uninstall` | Removes the install. Unless you add `--remove-data`, the data stays. See [Uninstall](#uninstall). |
| `recover` | Completes an interrupted setup from its verified backup. See [Upgrade and recovery](Upgrade-and-recovery#recovery-after-an-interrupted-10x-run). |
| `help` | Prints the help text. |

These are the main options:

| Option | Use |
|---|---|
| `--role bot\|relay` | The node type. For a new install, setup asks in a terminal. With `--unattended`, the default is `bot`. |
| `--method NAME` | The install method (see below). A new unattended install needs it. |
| `--dir DIR` | The absolute install directory of the bot or relay. Setup resolves an Unraid appdata share to its pool path. |
| `--helper` | Install or update the optional host helper (bot node). |
| `--no-helper` | Do not install or update the host helper. |
| `--helper-only` | Install or update the helper. Setup does not inspect or deploy Docker. With `--dir`, setup can update the helper settings of that bot. |
| `-n`, `--dry-run` | Show the setup plan, but do not apply it. The wrapper still downloads the installer and extracts it. |
| `-y`, `--unattended` | Do not ask questions. If a value or a prerequisite is missing, setup stops. |
| `--version vX.Y.Z` | The installer release. Leave out the option to use the latest release. A version that you give must be `v1.1.0` or later. An empty value is an error. |

These are the install methods:

- `compose-image`: Docker Compose with the published image `ghcr.io/mrchrisneal/shazzzbot`.
- `compose-build`: Docker Compose, with an image that is built from a git clone of the `--branch` (default `main`).
- `docker-run`: plain `docker run` commands, without Compose.
- `bot-only`: only the bot container, without the docker-proxy (bot node only).

To see all setup options, run `bash shazzzbot.sh install --help`. [Unattended runs](Upgrade-and-recovery#unattended-runs) describes unattended runs and the environment variables.

## Discord application and bot

1. Go to the Discord Developer Portal at <https://discord.com/developers/applications>.
2. Click **New Application**, type a name, and accept the terms. Use a separate application for each Discord server.
3. Open **General Information** and copy the **Application ID**. Enter it when setup asks.
4. Go to the **Bot** page, click **Reset Token**, and copy the token. Setup asks you for it.
5. On that page, also turn **Public Bot** off. Then only you can add the bot to a server.
6. During setup, open the invite link that setup prints and add the bot to your server.

> [!NOTE]
> Anyone with the bot token has full control of the bot. Do not share the token, paste it in a chat, or commit it. If it leaks, click **Reset Token** again.

The only gateway intent that the bot asks Discord for is `Guilds` (an intent is a category of events that the bot receives). Because `Guilds` is not a privileged intent, keep all three privileged intent switches on the **Bot** page off.

## Setup script

`setup.sh` installs either a bot node or a relay node. The bot node is the Unraid server that the bot reports on, and it must be an Unraid server. A relay node is a machine outside that network, and it runs the public service checks. On a system that is not Unraid, use `--role relay`. Setup stops if it runs from `/boot`, or if other users can write to a source file or to its directory. To install without setup, see [Manual install](Manual-install).

### The setup files

From the release, `shazzzbot.sh` downloads `source.tar.gz`, and `SHA256SUMS` and `SHA256SUMS.sig` to check it. To read the scripts before you run them, open [`setup.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/setup.sh) on GitHub. [The setup files](Manual-install#the-setup-files) gives a link to each file that setup runs.

### Methods

The script checks all prerequisites and puts the result in one table. Each line shows `ok`, or `MISSING` and the command or Unraid step that fixes the problem. Then the menu offers only the methods whose prerequisites are all present. After a fix, type `r` to check again. Type `c` to stop.

The table includes these items:

- The tools: `root`, Unraid (bot node), `python3` 3.11 or later, `flock`, Docker, `docker compose` v2, `git`, `curl`, and `tar`.
- Access to `github.com` and `ghcr.io`.
- At least 1024 MiB of free space for Docker.
- A trusted, writable install directory.
- The Docker socket, for the docker-proxy.
- Port `8443` free, for a relay.
- The Discord values or relay names, with `--unattended`.

For the helper, the table also includes `/usr/bin/python3` 3.11 or later, the User Scripts plugin, and a flash drive that is writable. When only the helper prerequisites fail, you can type `s` to continue without the helper.

`compose-image`, `docker-run`, and `bot-only` are the image methods. Each of them downloads the source archive of one release, checks its SHA-256, and pins the image to the digest of that release. The helper also comes from that release. If the `setup.sh` release is older than the installed release, setup stops, unless you give `--version vX.Y.Z`. For every bot method other than `bot-only`, the script puts `docker-proxy/haproxy.cfg` in the install directory. The Docker section and the `/docker` commands need the docker-proxy.

### Paths

| Path | Content |
|---|---|
| `/mnt/user/appdata/shazzzbot` | The bot install: `.env`, `config.toml`, `data/`, and the Compose files. To change it, use `--dir`. |
| `/mnt/user/appdata/shazzzbot/backups` | The backups, the recovery records of each run, and `install-ledger.json`, the list of directories that setup created. To change it, use `SHAZZZBOT_BACKUP_DIR`. |
| `/var/lib/shazzzbot-relay` | The relay install. |
| `/mnt/user/appdata/shazzzbot-helper` | The [Host helper](Host-helper) files. |
| `/boot/config/plugins/user.scripts/scripts/shazzzbot-helper` | The User Scripts hook that starts the helper. |
| `/boot/config/plugins/user.scripts/schedule.json` | The User Scripts schedule. The only entry that setup adds is `shazzzbot-helper`. |
| `/tmp/shazzzbot-helper` | Temporary build files and the helper socket. |

### Discord setup in the script

For a bot node, the script prints direct links and asks for these values:

1. The Application ID, which is optional. If you give it, the script prints links to the **General Information** and **Bot** pages of the application.
2. The bot token. The script hides what you type.
3. The invite. Open the printed link: `https://discord.com/oauth2/authorize?client_id=<APP_ID>&scope=bot+applications.commands&permissions=125952`.
4. The server, then the status channels, the commands channel, and the audit channel. You select each from a numbered menu. The script uses the bot token to read the lists from Discord. If the bot is not in a server yet, the script shows the invite link again.

After you choose, the script prints a link to each channel, `https://discord.com/channels/<GUILD_ID>/<CHANNEL_ID>`, for you to check. The audit channel and each status channel must all be different. The commands channel and the audit channel are optional. In a menu, type `m` to enter an id by hand. To copy an id in Discord, turn on **User Settings > Advanced > Developer Mode**. Then right-click the server or channel and click **Copy ID**.

The script also offers to put the Shazzzbot icon on the application and the bot user. If Discord refuses, download <https://raw.githubusercontent.com/mrchrisneal/shazzzbot/main/assets/icon.png> and upload it on the **General Information** page. If `.env` or `config.toml` is missing, the setup wizard creates it. In an existing `.env`, setup can also update the helper settings. When setup creates `.env`, it also asks for a secret relay pairing line from relay setup. This line is optional.

### Command channels

Discord shows the slash commands of each bot in every channel of the server. When `commands_channel_id` is set, the bot answers commands in that channel only. Otherwise, it answers only in its status channels. In other channels, the bot sends a private reply that names its command channels.

If one Discord server has two Shazzzbot instances (one for each Unraid server), the two register the same commands, for example `/docker restart`. In the wrong channel, a member can then select the command of the other bot. Do these steps for each instance to show the commands of a bot only in its own channels:

1. In Discord, open **Server Settings > Integrations**.
2. Under **Bots and Apps**, find the bot application and click **Manage**.
3. Under **Channels**, click **Add Channels** and add the commands channel of the bot. For a bot without a commands channel, add its status channels.
4. Set **All Channels** to deny (the X).
5. Click **Save Changes**.

When the bot starts, it checks the Discord channel rules. If one of these conditions is true, it logs a warning and tries to send a report to the audit channel:

- **All Channels** is not set to deny.
- A channel where the bot answers commands is denied.
- A channel is allowed, but the bot does not answer commands in it.

> [!NOTE]
> Discord administrators still see the commands. A Discord channel override for a single command can change where that command shows. Shazzzbot continues to enforce its configured channels and command permissions.

### Server questions

When the script creates `config.toml`, it first examines the server without changing anything. It detects these items:

- The IP address and the time zone of the server.
- The containers that run, and the web page address of each from its Unraid **WebUI** setting.
- Netdata on port `19999` of the server.
- A Jellyfin container that answers.
- The UPS names that a NUT server lists on port `3493` of the server.

After the channels, the script asks the questions below, in this order. To use the default that it shows, press Enter. To select nothing in an optional menu, press Enter.

1. The time zone. It defaults to the time zone that it found, or to `UTC`.
2. The UPS. It offers the UPS that it found, or asks for `name@host:port` if it found none.
3. Netdata. It offers the URL that it found. If there is none, it prints the install steps and asks for a URL. When Community Applications is present, it links to the Netdata search on the **Apps** page. Otherwise, it links to [Netdata](#optional-netdata). It can also print a `docker run` line to install Netdata. Paste the line on the server, then run setup again.
4. Jellyfin, only if it also creates `.env`. It offers the URL that it found, or asks for a URL. Next, it asks for the API key.
5. From a menu, the containers that `/docker` can restart.
6. The Discord roles for each permission tier: admin, operate, and view. After that, it asks whether to give the admin tier to the server owner, and whether `/blowup` pings the owner.
7. Service checks. It offers each container that has a web page, and then asks for more checks by hand.
8. Up to 3 Forgejo or GitHub forges, only if it also creates `.env`.

The role menus and the owner questions need an answer from Discord. If Discord does not answer, the script skips them and prints a link to [Permissions](Configuration#permissions). The script checks each of your answers with the same rules that the bot uses.

> [!NOTE]
> The script detects each address from the server, but the bot opens the address from its container. When the bot container cannot reach an address, answer no. Later, set a different address in `config.toml`.

### Relay node

The relay needs a Linux machine with a running Docker engine, and an internet route outside the network of the Unraid server. On it, install Bash, Python 3.11 or later, `flock` from util-linux, and the tools from the [Quick start](#quick-start) list. For a Compose method, Docker Compose v2 is also necessary. Setup shows the other checks for the method that you select.

1. On the relay machine, run this command as `root`.

   ```bash
   d=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh install --role relay
   ```
2. Type the public host names or IP addresses that the relay can check. `--relay-allow` can also supply them. You can skip the prompt for more bot keys.
3. Make sure that the relay is directly reachable from the bot container on TCP `8443`. See [Direct access](Service-checks#direct-access) or [Relay over Tailscale](Service-checks#relay-over-tailscale).
4. Copy the secret `RELAY=` line that setup prints into the `.env` of the bot. The address in it must be one that the bot container can reach. Keep the key and fingerprint from setup unchanged.
5. Recreate the bot container to apply the new environment.

The relay runs the same Shazzzbot image with `SHAZZZBOT_ROLE=relay`. By default, it installs in `/var/lib/shazzzbot-relay`. Use `--dir` to choose a different directory.

### Uninstall

To remove an install that setup made, run `bash shazzzbot.sh uninstall` as `root`. Look at the plan first:

```bash
bash shazzzbot.sh uninstall --dry-run
bash shazzzbot.sh uninstall
```

`--dry-run` prints the plan and does not change the installation. The wrapper still downloads the installer and extracts it.

Without `--dry-run`, the script shows the same plan and asks for your confirmation. With `--yes`, it does not ask. On a server with more than one install, add `--dir` or `--role`. `uninstall --helper-only` removes only the helper. Use it when the helper belongs to a different install, or when the server has the helper and no bot.

These are the items that the script removes:

- The containers and networks with the label `org.shazzzbot.install` set to the id of this install.
- The `:dev` and `:prev` tags of the images that `compose-build` built for this install. An image that another tag still names stays.
- The files that setup wrote: `compose.yaml` or `compose.relay.yaml`, and `docker-proxy/haproxy.cfg`. If a file changed after setup wrote it, the file stays and the script lists it.
- The [Host helper](Host-helper), if it belongs to this install. The script stops the helper and removes its hook and code. It saves a copy of `schedule.json` as `schedule.json.bak-<date and time in UTC>`, and then removes the `shazzzbot-helper` entry from it.

The script keeps the data: `.env`, `config.toml`, `config.toml.bak-*`, `data/`, the backups directory, and the helper settings and key (`config.json`, `api.key`, `.identity.json`). `.setup-state` and `.setup-identity` also stay, so that you can run `uninstall --remove-data` later. Every path is in the plan.

If one of these conditions is true, the script stops before it changes anything:

- Another container mounts the install directory, the backups directory, the helper directory, or a directory in one of them. A container of a different Shazzzbot install mounts a directory that holds one of them. `--helper-only` does not do these two checks.
- An earlier bot or helper install did not finish, and it needs recovery.
- With `--remove-data`, a file system is mounted inside the `data` directory, the backups directory, or the helper directory.
- The helper hook is different from the hook that setup wrote.

The script stops if User Scripts changes `schedule.json` during the edit. Then run the uninstall again.

Add `--remove-data` to delete the data too. Then the script asks you to type the install directory, or for `--helper-only`, the helper directory. Because `--yes` cannot answer this question, it is an error to use `--remove-data` with `--yes` or `--unattended`.

> [!NOTE]
> `--remove-data` deletes the bot token in `.env`, the configuration, the history in `data/`, and the backups. You cannot undo this.

Setup keeps a record of its main directories in `install-ledger.json`. The file is in the backups directory, or in the helper directory for a helper-only install. For each directory, the record shows if setup created it. The script uses these rules:

- It deletes `.env` and `config.toml` only if the install directory matches its record.
- With `--remove-data`, it deletes `data/` and the backups directory only if the record shows that setup created that same directory.
- With `--remove-data`, if the helper directory matches its record, it deletes the `backups/` and `transactions/` directories of the helper.
- It removes an empty `docker-proxy/` directory. It deletes the install directory and the helper directory only if they are empty.

The script prints a removal command for each item that it keeps. A directory with content counts as one item. Because other containers can use Docker images, the script never removes them. It also keeps the anonymous Docker volumes from earlier setup runs, and `/tmp/shazzzbot-helper`, which is in RAM and is gone after a reboot. At the end, it lists these items.

> [!NOTE]
> If there is no install ledger, setup keeps the files and directories that it cannot prove it owns. Run setup one time with version 1.1.0 or later to create the ledger.

The exit code is `0` if the uninstall finished or you cancelled it, `1` if it failed, and `2` for a usage error. When a check fails before the first change, nothing changes. When a deletion fails, the script stops. Data that it already deleted stays deleted.

### Unraid template

With `unraid/shazzzbot.xml`, you add the bot on the Unraid Docker page from the published image. The template runs only the bot container. The docker-proxy is necessary for the Docker section and the `/docker` commands, and the host helper is necessary for the Tasks section. For bot methods other than `bot-only`, setup installs the bundled proxy. The host helper is optional. If you run the template without the proxy, leave `docker_proxy` out of the `[host]` table in `config.toml`.

Do these steps before the first start:

1. Create `config.toml` with mode `600` and owner `10001`.
2. Create a data directory with owner `10001`.
3. Create the `shazzzbot` Docker network: `docker network create shazzzbot`.

For a relay, set **Node role** to `relay`. Then fill in **Relay names** and **Relay port**.

## Optional: Netdata

[Netdata](https://github.com/netdata/netdata) monitors the server and raises alarms, for example when a disk is full. The bot puts those alarms in the alerts on the panel. The only thing that the bot reads is the alarm list, `/api/v1/alarms`. If you do not use Netdata, all alerts come from the checks of the bot itself.

Tests of the bot used the `netdata/netdata:stable` image, version 2.12.3, in its default configuration. To install it on Unraid:

1. In the Unraid web UI, open **Apps** and search for `netdata`.
2. Select the Data-Monkey Netdata template. The repository of the template is `netdata/netdata:stable`.
3. Do not change the default values, and click **Apply**. The template uses port `19999` and host networking.
4. Check that Netdata answers: `curl -s http://<server-ip>:19999/api/v1/alarms`. It returns JSON.
5. Add the URL to `config.toml`, and then restart the bot:

   ```toml
   [netdata]
   url = "http://<server-ip>:19999"
   ```

To exclude an alarm, see [Netdata](Configuration#netdata).
