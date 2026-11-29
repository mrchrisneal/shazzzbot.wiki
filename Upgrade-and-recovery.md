# Upgrade and recovery

## Upgrades

### Before you upgrade

If you use 1.0.x, read [Upgrading from 1.0.x](https://github.com/mrchrisneal/shazzzbot/blob/main/CHANGELOG.md#upgrading-from-10x). Some HTTPS and relay settings can need a change.

Before it replaces a bot or relay, setup copies the app data to a new directory. The pool that holds the app data needs free space for the copy, plus 64 MiB or 10% of the copy size, whichever is larger. If the filesystem reports too few free inodes, a check can also fail.

### Run the upgrade

Run this command as `root` on the machine where Shazzzbot is installed.

```bash
d=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh upgrade
```

On a node that already has an install, `bash shazzzbot.sh install` shows a menu of [actions](#actions-on-an-install). The `Upgrade` item in that menu does the same as the `upgrade` command.

The upgrade takes the role and the method from the record of the last successful setup. A change of role needs a fresh install, so the script stops if `--role` names a different role. If setup finds a bot install and a relay install, use `--role` or `--dir` to select one. An upgrade never creates `.env` or `config.toml`.

By default, setup also updates an installed helper. Add `--no-helper` to skip it. Use `bash shazzzbot.sh install --helper-only` to update only the helper.

An image method pulls the new release, and then recreates the containers. `compose-build` makes a new clone of the branch and builds a new image. By default, setup waits no more than 180 seconds for the trial to report healthy. When the trial fails before commit, setup tries to restore the previous deployment. When activation is still pending after commit, run setup again to retry it.

If the first space check fails, setup does not change the previous containers. Setup checks the space again after it stops the previous containers. If this second check fails, setup starts its recovery.

### Compose rollback

> [!NOTE]
> Sometimes a recorded Compose container slot is occupied and setup cannot prove that it can roll back. Then a Compose upgrade stops before it changes a container. This is the case when the Compose file is missing, or the backup of the setup run has no verified copy of it. It is also the case when the previous Compose file, its settings, or its local images do not match the containers that it started.

For a relay with `compose-build`, the Compose file is `compose.relay.yaml`. Otherwise it is `compose.yaml`. A rollback of a recorded Compose deployment uses the previous port bindings. Each previous binding that setup records for rollback must have a fixed host port. To change `RELAY_BIND`, edit it in the `.env` of the relay, and then reinstall.

If an upgrade stops for this reason, do these steps:

1. Finish any pending recovery. If recovery reports that it cannot verify the backup of the run, keep the backup and its pending marker. Use copies that match their recorded digests to restore the files under `<backup directory>/<snapshot>/app/`. Then run setup again to finish recovery.
2. Use a verified copy under `<backup directory>/<snapshot>/app/` to restore the Compose file in the install directory. Then run setup again.
3. If setup names a missing local image, restore the image from a trusted local backup.
4. If no matching copy exists, run the two commands in the error message. The first uninstalls the deployment but keeps its data. The second reinstalls it.

### docker-run upgrades

With `docker-run`, the script does not delete the old containers first. It renames them, for example to `shazzzbot-prev-20260101-000000.0123456789ab`, and then stops them. The script deletes the old ones after commit, when the new containers report normal health. If the upgrade fails before commit, the script deletes the new containers and gives the old ones their names back. Then it starts only the ones that were running before. If this recovery also fails, setup records the failure, and the next run stops until the recovery is done.

Sometimes an old or new container stays behind, for example if Docker cannot delete it. Its name has the form above, with `-prev-` or `-new-` in it. At the next replacement, a reinstall included, setup removes a stopped `-new-` container that this install owns. To remove a stopped `-prev-` container, setup also needs its exact ID in the commit record. Without that record, setup refuses the replacement and leaves the original in place. Setup also refuses a container that is running, or one that this install does not own.

### Interrupted runs

If setup stops partway through an install or upgrade, the next setup run first checks its recovery record in the backup directory. These are the record files: `pending`, `journal.<run>`, `parked.<run>`, `commit.<run>`, `launch.<run>.json`, `compose-launch.<run>.yaml`, and `rollback-compose.<run>.yaml`. When the run completes or its recovery is done, setup removes them.

When the last run recorded success, setup keeps the new containers and finishes its cleanup. Otherwise, it restores the previous files.

For `docker-run`, it gives the old containers their names back. For Compose, if it must recreate containers, it uses the recorded local images. It starts only the previous services that were running. If there was no previous install, setup removes the containers of the interrupted run. If setup cannot verify the record or finish recovery, it stops before it starts another install or upgrade.

## Actions on an install

If the script finds an install, it offers the actions below. To select an action without the menu, run `bash shazzzbot.sh install --action NAME`.

| Action | What it does |
|---|---|
| `keep` | Changes nothing. This is the menu default. |
| `upgrade` | The same as the `upgrade` command. |
| `migrate` | Bot node only. Adds the available defaults to `config.toml` as comments. The containers do not change. |
| `repair` | An upgrade that also creates a missing `.env` or `config.toml`. |
| `reinstall` | An upgrade that also recreates the containers. |

The only `--action` that the `upgrade` command accepts is `upgrade`. For the other actions, use `install`.

`migrate` saves the old `config.toml` beside it as `config.toml.bak-<version>` before it changes the file.

If you give `--unattended` or `--dry-run` without `--action`, the script normally repairs a partial install, keeps a current healthy install, or upgrades an older one. A current install also gets an upgrade if you ask for the helper or give staged configuration.

Before you change the install method or role, finish any pending recovery and remove the previous deployment. To change roles and keep the data, install the new role in a different directory.

## Unattended runs

A new unattended install needs `--unattended` and `--method`. An unattended upgrade uses the recorded method. A new bot install gets the token from `SHAZZZBOT_DISCORD_TOKEN`, and the ids from `--guild-id` and `--status-channel`. For a new relay install, give the names with `--relay-allow` or `SHAZZZBOT_RELAY_ALLOW`.

The main list on [Installation](Installation#quick-start) does not include these options:

| Option | Use |
|---|---|
| `--action NAME` | `keep`, `upgrade`, `migrate`, `repair`, or `reinstall`. |
| `--branch NAME` | The git branch for `compose-build`, by default `main`. |
| `--keep N` | How many backups to keep, from 1 to 100. The default is 5. |
| `--helper-bundle DIR` | Use a verified local helper bundle in an absolute directory. The wrapper does not accept an empty path. Setup accepts the option only together with `--helper-only` or `--method compose-build`. |
| `--accept-flash-share` | Allow writable SMB or NFS exports of the flash drive for the helper. |
| `--app-id`, `--guild-id`, `--status-channel`, `--audit-channel`, `--commands-channel` | The Discord ids. |
| `--timezone NAME` | The time zone, for example `America/Los_Angeles`. |
| `--relay-allow NAMES` | The names that a relay may check, separated by spaces. |
| `--set-icon` | Set the icon without a question. |

For a downloaded helper with `compose-build`, the default `--version` comes from the `VERSION` file of the checkout.

> [!NOTE]
> With `--accept-flash-share`, any person with write access to the flash share can run code as `root`.

For questions that recognize these variables, setup uses the answers that you supply. With `--unattended`, setup does not offer the values that it discovers. It can still make the detected time zone the default.

| Variable | Option | Value |
|---|---|---|
| `SHAZZZBOT_DISCORD_TOKEN` | none | The bot token. |
| `SHAZZZBOT_APP_ID` | `--app-id` | The Application ID. |
| `SHAZZZBOT_GUILD_ID` | `--guild-id` | The server id. |
| `SHAZZZBOT_STATUS_CHANNEL_ID` | `--status-channel` | The status channel ids, separated by commas. |
| `SHAZZZBOT_COMMANDS_CHANNEL_ID` | `--commands-channel` | The commands channel id. |
| `SHAZZZBOT_AUDIT_CHANNEL_ID` | `--audit-channel` | The audit channel id. |
| `SHAZZZBOT_TIMEZONE` | `--timezone` | The time zone. If it is not set, the script uses the time zone that it found, or `UTC`. |
| `SHAZZZBOT_UPS` | none | The NUT UPS, as `name@host:port`. |
| `SHAZZZBOT_NETDATA_URL` | none | The Netdata URL. |
| `SHAZZZBOT_JELLYFIN_URL` and `SHAZZZBOT_JELLYFIN_KEY` | none | The Jellyfin URL and API key. The script uses them only if it creates `.env`. If the key is missing, it skips Jellyfin. |
| `SHAZZZBOT_RESTART_ALLOW` | none | The container names for `[restarts]` `allow`, separated by spaces or commas. |
| `SHAZZZBOT_PERMS_ADMIN_ROLES`, `SHAZZZBOT_PERMS_OPERATE_ROLES`, and `SHAZZZBOT_PERMS_VIEW_ROLES` | none | The role ids for each permission tier, separated by spaces or commas. |
| `SHAZZZBOT_RELAY` | none | The secret pairing line for the bot, as `RELAY=https://address:8443,key,fingerprint` or as the value without `RELAY=`. |
| `SHAZZZBOT_RELAY_ALLOW` | `--relay-allow` | The names that a relay may check, separated by spaces. |
| `SHAZZZBOT_RELAY_KEYS` | none | The extra bot keys of a relay, separated by spaces. |
| `SHAZZZBOT_SET_ICON` | `--set-icon` | `1` sets the icon without a question. |

The environment variables that change the paths are also in the output of `bash shazzzbot.sh install --help`.

Setup has these exit codes:

- `0`: success or cancellation at the final confirmation.
- `1`: a failure, a missing value or prerequisite, or cancellation at the method menu.
- `2`: an incorrect option.
- `130` or `143`: the script received an interrupt or a stop signal.

> [!NOTE]
> Before it changes anything, the script makes a backup of `.env`, `config.toml`, the Compose files, `haproxy.cfg`, and the helper files in `backups/`. The last 5 backups stay. The script never removes Docker images or volumes.

The script uses the existing settings and the helper key again. Setup can update `DOCKER_GID`, `SHAZZZBOT_HELPER_KEY`, and `HELPER_SOCKET_DIR` in an existing `.env`.

## Recovery after an interrupted 1.0.x run

A recovery record from 1.0.x holds less information. When a recovery step of a 1.0.x setup run needs your approval, setup keeps the backup and its pending marker. Then it prints a command that contains `--recover`. Because the command asks questions, run it in a terminal.

Setup compares the backup with this install. Then it tells you what it is about to restore, for example `Restore the previous files and start shazzzbot? [y/N]`. If the interrupted run changed the host helper, setup asks `Start the host helper after it is restored? [y/N]`. Setup asks this only if it can verify that the restored startup entry lets the helper start. When you say no, or when that entry is off or changed, setup can restore the verified helper files and leave the helper stopped. Then recovery does the steps that you approved:

- It uses the exact container ID to start a stopped previous container.
- From its exact local image, it recreates a missing previous container on its verified Docker network.
- When the 1.0.x backup has no image for a stopped or missing Compose container, setup must verify the stopped container or prove that its slot is empty. Only then does it restore the files. It does not change that slot.

When you decline app recovery, setup does not change the app, and prints the command again. The command contains any nondefault helper and startup hook directories. For a full recovery, it also contains the custom backup directory, if you set one.

The printed command runs the `setup.sh` from the folder that `shazzzbot.sh` extracted. When a reboot removes that folder from `/tmp`, download `shazzzbot.sh` again. Give `recover --version` the installer release that printed the command. Keep the variables at the start of the printed command, and keep its `--role`, `--dir`, or `--helper-only` options. For example, the printed command `bash /tmp/tmp.abc123/src/setup.sh --recover --role bot --dir /mnt/user/appdata/shazzzbot` changes to:

```bash
bash shazzzbot.sh recover --version v1.1.0 --role bot --dir /mnt/user/appdata/shazzzbot
```
