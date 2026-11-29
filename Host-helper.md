# Host helper

On Unraid, the scheduled-task files and some plugin settings are readable by `root` only. The bot runs as a normal user in its container, so it cannot read them. The host helper is a small Python program that runs as `root` on the server and reads these files for the bot. The bot asks for the data over a Unix socket, which is a file that two programs on one machine use to talk.

The helper is optional. Without it, the Tasks section shows `needs the shazzzbot helper`, and the UPS row shows no shutdown setting.

## Actions

The bot asks the helper for these actions only:

| Action | Data |
|---|---|
| `hello` | The helper version, the SHA-256 of the running helper file, the protocol number, the bundle version, and the SHA-256 of the startup entry file. It is always on. The System section uses it for the node status. |
| `tasks` | The name and schedule of each cron job and User Scripts schedule, the tasks that run now, the finish times and run times of finished tasks, the SMART warnings from Unraid's monitor file with the disks you acknowledged, and the new Unraid version when the OS update check found one. |
| `ups_shutdown` | The shutdown setting of the Unraid NUT plugin, from `/boot/config/plugins/nut-dw/nut-dw.cfg`. The bot asks for it only when `[ups] target` is set. |

The `tasks` data never contains the command lines of the jobs, because a command line can contain a password.

## Requirements

- Unraid. The helper stops if `/etc/unraid-version` does not exist.
- Python 3.11 or later at `/usr/bin/python3`. Unraid does not include Python. In **Apps**, search for **Python 3 for UNRAID** and install it.
- The User Scripts plugin. The directory `/boot/config/plugins/user.scripts/scripts` must exist.
- An `appdata` share on a pool (for example `cache`) with the `xfs`, `btrfs`, `zfs`, or `ext4` file system. The helper directory cannot be on an array disk.
- The flash drive must have no writable SMB share and no writable NFS export (see [Security model](#security-model)).
- All commands on this page run as `root`.

## Files

The helper keeps everything that it owns in three places:

| Place | Path | Content |
|---|---|---|
| Helper directory | `/mnt/<pool>/appdata/shazzzbot-helper` | `config.json` (the configuration for the next install), `api.key`, `.identity.json`, `install-ledger.json`, `helper.log`, and `helper.log.1`. The `generations` directory holds one directory for each helper install (a generation): `helper.pyz`, `config.json`, `shazzzbot-helper-unraid.py`, and `helper-unraid.json`. A generation kept from a 1.0.x install has only `helper.pyz` and `config.json`. After each install, `setup.sh` removes all generations except the active one and the one before it. If it cannot remove one, it logs a warning. The `transactions` and `backups` directories hold the recovery records and saved files of `setup.sh`. An install upgraded from 1.0.x can also keep its old `helper.pyz`, `helper.pyz.prev`, `policy.json`, `config.pinned.json`, `shazzzbot-helper-unraid.py`, and `helper-unraid.json`. A development build of the startup hook can save a `config.json` that is not approved as `config.draft.<first 16 digits of its SHA-256>.json`. |
| Startup hook | `/boot/config/plugins/user.scripts/scripts/shazzzbot-helper/` | The `script`, `name`, and `description` files of one User Script, and its entry in `/boot/config/plugins/user.scripts/schedule.json`. The `script` file selects the active generation and pins the SHA-256 of its `helper.pyz`, `config.json`, and `shazzzbot-helper-unraid.py`. `--uninstall` saves `schedule.json.bak-<date and time in UTC>` beside that file before it removes the entry. |
| Work directory | `/tmp/shazzzbot-helper` | `runtime/helper.pyz`, a copy of the selected helper in memory, `socket/`, which holds `helper.sock`, `helper.pid`, `trial.sock` (while `setup.sh` tests a new generation; a stopped test can leave it behind), and lock files, `installer.lock`, and the temporary download files of `setup.sh`. |

> [!NOTE]
> A full install also keeps recovery records in its backup directory. They are the snapshot `$BACKUP_ROOT/<transaction>` and, next to it, `journal.<transaction>` and `pending`. When setup connects the helper to a bot that it manages, setup puts the helper key and socket settings in the `.env` file of that bot.

The helper directory must have the owner `root` and the mode `700`. The owner of every file in it must be `root`, and the file must give the group and other users no permission. `setup.sh` gets the pool from `/mnt/user/appdata/shazzzbot-helper`. To use another directory, set `SHAZZZBOT_HELPER_DIR` before you run `setup.sh`. That directory must be `/mnt/<pool>/appdata/<name>` on a mounted pool.

Unraid keeps `/tmp` in memory and clears it at each reboot. The startup hook makes the work directory again.

You can disable the helper in two ways: turn off its User Scripts schedule, or delete the helper directory. About once a second, the running helper checks for these changes. If it finds one, it prints `helper disabled; installation or startup hook is unavailable` and stops. If you only turn off the schedule, the helper files stay in place. To uninstall the helper and its hook, use `setup.sh --uninstall --helper-only` (see [Uninstall](Installation#uninstall)).

## Installation

The only supported way to install the helper is `setup.sh`. `shazzzbot.sh` downloads a release, checks it, and then starts `setup.sh`. See [Installation](Installation).

1. On the server, run one of these commands as `root`:

   ```bash
   d=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh install --helper        # install or update the bot and the helper
   d=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh install --helper-only   # install or update only the helper
   ```

2. Answer the questions. `setup.sh` asks before it schedules the helper and before it starts the helper.
3. Connect the bot to the helper (see [Bot settings](#bot-settings)).

`setup.sh` does these steps:

1. It checks the requirements and the flash drive shares.
2. It downloads the helper files of the release. Then it compares the platform manifest with the signed release record, and each file with the platform manifest.
3. It creates the helper directory, `config.json`, and `api.key`, but keeps an existing `api.key`. After commit, it can refresh `config.json`, but only if you did not edit it.
4. It installs the helper files in a new generation directory, `generations/<id>/` in the helper directory. Then it tests them on a private trial socket.
5. After the private trial verifies the archive and the config, it writes the startup hook. The hook records the archive and config SHA-256 for the active generation and, if it exists, for the previous one.
6. For a new install, it asks whether to add the hook to the User Scripts schedule, with the frequency `boot`. Without this entry, the helper does not start.
7. For a new install where you enable the startup entry, it asks whether to start the helper now. For an upgrade, it starts the new helper if the old one was running and its startup entry is on.
8. For a bot that `setup.sh` installed, it writes `SHAZZZBOT_HELPER_KEY` and `HELPER_SOCKET_DIR` into the `.env` file of the bot.

> [!NOTE]
> For an install from a local bundle, first build the bundle with `python3 tools/build_helper.py --bundle-dir DIR --version vX.Y.Z --revision FULL_SHA`. Then add `--helper-bundle DIR` to the `setup.sh` command, and `setup.sh` downloads no helper files. A bundle with the old flat layout cannot update a 1.0.0 helper, and setup stops with `This helper bundle uses the old flat layout, which cannot update a v1.0.0 helper.` If this occurs, run the published installer without `--helper-bundle`, or build a new bundle from the current source.

A writable flash share stops the installation, unless you add `--accept-flash-share`. When `setup.sh` makes `config.json`, this option also sets `accept_flash_share` to `true`.

> [!WARNING]
> With `--accept-flash-share`, any person who can write to the flash share can run code as `root`.

## config.json

`setup.sh` writes `config.json` from `helper.example.json`. The helper refuses an unknown key and a value of the wrong type.

| Key | Default | Description |
|---|---|---|
| `format` | none, required | The format of the file. It must be `1`. |
| `enabled` | `[]` | The actions that the helper serves, in addition to `hello`. `setup.sh` writes `["tasks", "ups_shutdown", "vms"]`. |
| `peer_uids` | `[]` | The user ids that can connect. The bot runs as user id `10001`, and `helper.example.json` has `[10001]`. |
| `socket_uid` | `0` | The owner of the socket file. 0 or more. |
| `socket_gid` | `10001` | The group of the socket and of its directory. It must agree with `HELPER_GID` in the `.env` file of the bot. For a bot that `setup.sh` installed, `setup.sh` copies `HELPER_GID` from that file. |
| `read_timeout` | `5` | Seconds that the helper waits for a request, and for each write of an answer. 1 or more. |
| `action_timeout` | `300` | Seconds that one action can run, from 1 to 86400. A read action has a limit of 5 seconds. When the helper stops, it waits this long for running actions. |
| `output_bytes` | `65536` | The maximum size of one answer, from 1 to 1048576 bytes. |
| `log_bytes` | `1048576` | The maximum size of the log in memory and of `helper.log`, from 4096 to 16777216 bytes. |
| `flush_minutes` | `60` | Minutes between writes of the log to `helper.log`. 1 or more. |
| `release_url` | The GitHub latest-release API URL of the project | Where the helper looks for a newer version. It must start with `https://`. |
| `update_url` | `""` | For `--update` of an older flat install only (see [Updates](#updates)). The HTTPS URL of the new archive. |
| `update_sha256` | `""` | For `--update` of an older flat install only. The SHA-256 of the same archive, 64 hexadecimal digits. |
| `update_version` | `""` | For `--update` of an older flat install only. The version of the same archive, as `MAJOR.MINOR.PATCH`. |
| `accept_flash_share` | `false` | `true` lets the helper run while the flash drive has a writable share. |
| `key_file`, `log_file`, `installation_policy`, and `socket` | Fixed paths | These must be `api.key`, `helper.log`, and `policy.json` in the helper directory, and `/tmp/shazzzbot-helper/socket/helper.sock`. The startup hook also needs `key_file`, `installation_policy`, and `socket` written in the file. `setup.sh` writes them. |
| `scripts`, `script_binaries`, and `userscript_allow` | Empty | Settings for action families that the bot does not use. Leave them empty. |
| `_comment` | `""` | Free text. The helper ignores it. |

`api.key` holds the shared key. Its content must be 32 or more letters, digits, `_`, or `-`. `setup.sh` writes 64 hexadecimal digits.

The helper starts with the configuration that `setup.sh` approved. If you edit `config.json`, the change has no effect until you approve it. To approve it, run `./setup.sh --helper-only` in a terminal. `setup.sh` shows the SHA-256 of the changed file and asks for your confirmation. `--yes` and `--unattended` cannot approve a changed configuration.

Other action families of the helper make changes on the server: `vm`, `parity`, `stack`, `container`, `smart`, `script`, and `userscript`.

- To use `/parity start`, `pause`, `resume`, and `cancel`, add `parity`. Before each parity action, the helper reads the array state from `/var/local/emhttp/var.ini`. It refuses the action if the array is not started, or if a rebuild or another operation that is not a parity check runs. It also refuses an action that does not fit the check state. For example, it refuses `start` while a check runs, and `resume` if no check is paused. It also refuses when it cannot read the state.
- Add `vm` to use `/vm start`, `shutdown`, `restart`, `pause`, `resume`, and `force-stop`.
- The bot never sends `stack`, `container`, `smart`, `script`, or `userscript`. Do not add them.

> [!WARNING]
> A family in `enabled` is open to each program that has the key and an allowed user id. Add only the families that you use.
>
> Each program in `script_binaries` runs as `root`. Shells, script interpreters, and tools such as `docker`, `curl`, `ssh`, `dd`, and `mount` give full `root` access, so the helper refuses them. A program that the helper does not refuse still runs as `root`, with the arguments in `scripts`.

## Bot settings

For a bot that `setup.sh` installed, `setup.sh` writes the `.env` values. It adds the `[helper]` table only when it makes a new `config.toml` and the helper key already exists. In other cases, do these steps:

1. Put these lines in the `.env` file of the bot:

   ```bash
   SHAZZZBOT_HELPER_KEY=<the content of api.key>
   HELPER_SOCKET_DIR=/tmp/shazzzbot-helper/socket
   ```

2. Make sure that `HELPER_GID` in `.env` is the same as `socket_gid`. Both defaults are `10001`.
3. Add this table to `config.toml`:

   ```toml
   [helper]
   socket = "/run/shazzzbot-helper/helper.sock"
   key_env = "SHAZZZBOT_HELPER_KEY"
   ```

4. Recreate the bot container:

   ```bash
   docker compose up -d --force-recreate shazzzbot
   ```

The `[helper]` table needs both keys and no others (see [Helper](Configuration#helper)). `socket` is the path inside the bot container, where Compose mounts `HELPER_SOCKET_DIR` at `/run/shazzzbot-helper`. It must be an absolute path of at most 107 bytes. `key_env` holds the name of the environment variable that holds the key. If that variable is not set or the key is not valid, the bot does not start.

To show the UPS shutdown setting, also set `[ups] target` in `config.toml` (see [UPS](Configuration#ups)).

## Startup hook options

The startup hook starts the helper. It accepts no option or one of these options:

| Option | Effect |
|---|---|
| none | Starts the helper. |
| `--check` | Does the [Configuration check](#configuration-check), then stops. |
| `--update <sha256>` | For an older flat install only. The hook of a helper generation refuses it (see [Updates](#updates)). |

The hook waits up to 30 seconds for the pool of the helper directory. If the pool is not mounted, it prints `helper storage is not mounted; nothing started`. If a check of the hook fails, it prints `helper hook refused` and stops with exit code `1`.

If you start the helper from `helper.pyz` in the helper directory, it refuses and prints `helper failed: phase=artifact ValueError`. Always use the hook to start it.

## Configuration check

Run the startup hook with `--check`:

```bash
bash /boot/config/plugins/user.scripts/scripts/shazzzbot-helper/script --check
```

The hook checks the helper files, their SHA-256, and the hook schedule. Then the helper checks `config.json`, the key, the work directory, and the flash drive shares, and stops. When all is correct, it prints the actions that it serves and stops with exit code `0`:

```text
enabled: hello tasks ups_shutdown vms (profile: full)
```

When a check fails, the command prints `helper hook refused`, or `helper failed:` followed by the failed step and the error name, for example `helper failed: phase=config ValueError`. For a file error, the output also has the error code, for example `helper failed: phase=config FileNotFoundError errno=ENOENT`. For a format error, it has the message: `helper failed: phase=config FormatError <message>`. Then the command exits with code `1`. The usual causes are:

- The command does not run as `root`.
- A file in the helper directory has the wrong owner or permissions.
- `config.json` has an unknown key, a wrong value, or a path outside the helper directory.
- The archive or the config of the selected generation does not pass its SHA-256 check. For an older flat install: no archive has a SHA-256 that the hook records.
- The hook is not in the User Scripts schedule.
- The flash drive has a writable share, and `accept_flash_share` is `false`.

## Stop and start

To stop the helper, send it the stop signal. Its process id is in `helper.pid`:

```bash
kill -TERM "$(python3 -c 'import json; print(json.load(open("/tmp/shazzzbot-helper/socket/helper.pid"))["pid"])')"
```

The helper waits up to `action_timeout` seconds for running actions, writes its log, and removes the socket.

To start the helper, open **Settings > User Scripts** and click **Run in Background** on the `shazzzbot-helper` script.

## Logs

The helper keeps its log in memory and writes it to `helper.log` every `flush_minutes` minutes and when it stops. Each line starts with a UTC time stamp, and the helper also prints each line to its standard output. The helper replaces the key with `[redacted]` in each line.

When the file would become larger than `log_bytes`, the helper renames it to `helper.log.1` and starts a new file. Typical lines are these:

```text
2026-01-01T00:00:00Z startup version=0.1.0 sha256=<sha256>
2026-01-01T00:00:10Z action tasks target=host
2026-01-01T00:00:10Z done tasks target=host rc=0
2026-01-01T00:00:20Z request refused
```

| Line | Meaning |
|---|---|
| `request refused` | A request had a wrong user id, a wrong signature, a time stamp more than 30 seconds from the clock of the helper, a used one-time value, or an action that is not in `enabled`. A writable flash share also causes it. |
| `protocol mismatch expected=<n> received=<n>` | The bot and the helper use different protocol versions. Update the helper. |
| `tasks collection failed (<error>)` | The helper could not read the task data. |
| `startup update check unavailable` | The helper could not read `release_url`. |
| `update available ...` | A newer release exists. The line tells what to do. |
| `helper disabled; installation or startup hook is unavailable` | A file of the helper or the hook schedule is missing or changed, so the helper stopped. |
| `log flush failed; retaining RAM log` | The helper could not write `helper.log`. It keeps the log in memory. |

## Updates

When it starts, the helper reads the latest release at `release_url`. When that release is newer than the helper or its bundle, the log shows `update available` and the next step. The helper repeats this line every `flush_minutes` minutes. The `/update` command of the bot also shows the helper version.

If you installed the bot with setup, run this command to upgrade the bot and its helper:

```bash
d=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh upgrade --helper
```

On a server with only the helper, run this command:

```bash
d=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh install --helper-only
```

`setup.sh` installs the new files in a new generation, and tests them on a private trial socket. After the trial passes, setup stops the old helper if it is running, and switches the startup hook to the new generation. If the old helper was running and its startup entry is on, setup starts the new helper. After commit, the active generation stays, and the previous one too, if it exists. When setup cannot remove an older generation, it logs a warning. When the installed helper is already current, setup prints `helper is current; nothing to install`.

`bash shazzzbot.sh install --helper-only` does not change the bot containers. If you select a bot directory that setup manages, setup can update the helper settings in the `.env` file of that bot.

If a helper upgrade stops part way, run the same command again. Setup checks its saved state. Then it finishes the upgrade, or it restores the previous helper. When setup prints a `--recover` command, see [Recovery after an interrupted 1.0.x run](Upgrade-and-recovery#recovery-after-an-interrupted-10x-run).

> [!NOTE]
> A helper generation has a startup hook that refuses `--update`. It prints `helper hook refused` and exits with status 1. To update a generation, run `bash shazzzbot.sh install --helper-only`. The hook of an older flat install accepts `--update` with a pinned digest for a compatible bundle. Use the verified installer to upgrade to 1.1.0.

## The bot without the helper

Compose mounts `HELPER_SOCKET_DIR` into the bot container, read-only. Compose does not start the bot when `HELPER_SOCKET_DIR` is not set. `setup.sh` always sets it to `/tmp/shazzzbot-helper/socket`. When the directory does not exist, Docker makes it, so the bot starts with or without the helper.

Without the helper, do not add a `[helper]` table to `config.toml`. Then the Tasks section shows `needs the shazzzbot helper` as a normal row. With a `[helper]` table and no running helper, that row and the helper node show a warning.

## Security model

The helper runs as `root`, so it limits who can talk to it and what it does:

- **Private storage.** The helper directory is on a pool, with owner `root` and mode `700`. The helper refuses a file in it that the group or other users can access. It never makes its directory on a pool that is not mounted.
- **Verified start.** The startup hook checks the SHA-256 of the hook, of its entry file, and of `helper.pyz` against the recorded values. It runs a copy of `helper.pyz` from the work directory in memory.
- **Supervision.** Every second, the helper checks its files, the hook, and the hook schedule. When a check fails, it stops and cancels the running actions.
- **Socket access.** The socket directory has mode `750`, with owner `root` and group `socket_gid`. The socket has mode `660`. The helper also checks the user id of each connection against `peer_uids`, and it accepts at most 64 connections at a time.
- **Signed requests.** Each request carries an HMAC-SHA256 signature made with the shared key, a time stamp, a one-time value, and a protocol number. The helper refuses a request with a wrong signature or a time stamp more than 30 seconds from its clock. It also refuses a one-time value that it saw in the last 61 seconds. A request can be at most 4096 bytes.
- **Root check by the bot.** The bot does not connect unless the other end of the socket runs as `root`. The bot can send only these requests: `hello`, `tasks`, `ups_shutdown`, `vms` (the VM list), and the `parity.*` actions with no arguments, and the `vm.*` actions with one argument, the VM name. The client code accepts `telemetry` too, but this version never sends it. For the answer to a query, the bot waits at most 15 seconds. For an action, it waits at most 330 seconds.
- **Fixed reads.** The read actions take no arguments and read fixed paths only. They skip files and directories that `root` does not own, or that the group or other users can write. Each file can be at most 1 MiB, and one `tasks` read at most 8 MiB.
- **Flash share check.** The startup hook is on the flash drive. A writable flash share or NFS export would let a person on the network change a file that `root` runs. Thus the helper does not start, and refuses each action, while the flash drive is writable over the network.
- **Pinned updates.** For a release download, `setup.sh` compares the platform manifest with the signed release record, and each file with the platform manifest. For a local bundle, it compares the files with the bundle manifest. The startup hook compares the archive and the config of the selected generation with their recorded SHA-256.

The helper never reboots or shuts down the server, and it never starts or stops the array.
