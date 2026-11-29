# Manual install

This page tells you how to check each download by hand and how to install the bot without setup. It also lists the setup files. For the normal install, see [Installation](Installation).

## Verify by hand

Use these steps to check `shazzzbot.sh` before you run it. Do all of them as `root` in one Bash shell. If a command fails, stop.

1. Make a private directory, and set `tag` to the installer version. Use `v1.1.0` or a later tag.

   ```bash
   umask 077
   work=$(mktemp -d /tmp/shazzzbot-manual.XXXXXXXX) && cd "$work"
   tag=v1.1.0
   base="https://github.com/mrchrisneal/shazzzbot/releases/download/$tag"
   ```

2. From that tag, download the script, the checksum list, and the signature of the list.

   ```bash
   curl -q -fsSL --proto '=https' --proto-redir '=https' --max-redirs 3 --max-time 120 \
     --fail-early --remote-name-all "$base/shazzzbot.sh" "$base/SHA256SUMS" "$base/SHA256SUMS.sig"
   ```

3. Write the public key from [release-signers](https://github.com/mrchrisneal/shazzzbot/blob/main/release-signers), and then read its fingerprint.

   ```bash
   printf '%s\n' 'shazzzbot-release namespaces="shazzzbot-release" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINtnJBEK2NXn3aYsCjRCx0k9/srt1hru+v3hbQKLJUE8' > signers
   cut -d ' ' -f 3,4 signers > release.pub
   ssh-keygen -lf release.pub
   ```

   The expected fingerprint is `SHA256:J3QiREDolckWadYUOdNolc2h5m0m6nL4cYLoTR8E8hs`. Compare the printed fingerprint with one from an independent source.

4. Verify the signature. The output must begin with `Good "shazzzbot-release" signature`.

   ```bash
   ssh-keygen -Y verify -f signers -I shazzzbot-release -n shazzzbot-release -s SHA256SUMS.sig < SHA256SUMS
   ```

5. Copy the checksum row of the bootstrap script. Check that there is exactly one row, and then verify the file. The output must be `shazzzbot.sh: OK`.

   ```bash
   grep -E '^[0-9a-f]{64}  shazzzbot[.]sh$' SHA256SUMS > shazzzbot.sum &&
     test "$(wc -l < shazzzbot.sum)" -eq 1 &&
     sha256sum -c shazzzbot.sum
   ```

6. Use the same tag to run the verified script.

   ```bash
   bash shazzzbot.sh install --version "$tag"
   ```

## File verification

`bash shazzzbot.sh verify` compares the installed files with the signed file manifest. It does not change the installation, but the wrapper still downloads the installer and extracts it. Run the command as `root`.

The check needs the file manifest `files.json` and its signature `files.json.sig`. It cannot run when the installed release does not supply both files.

In the manifest, each fixed file of the release has its SHA-256 digest and size. Setup writes a separate hook for each server, so the manifest lists the helper hook with no digest. The check downloads both files for each version that it finds on the server. The bot, the helper program, and the helper bundle can each have a different version. Then `ssh-keygen` uses the public key in `release-signers` to verify the signature.

These are the items that the check compares with the manifest:

- The image digest of the Shazzzbot container (the unique id of the image).
- Each file in `/app` in the container.
- `docker-proxy/haproxy.cfg` in the install directory.
- `helper.pyz`, `helper-unraid.json`, and `shazzzbot-helper-unraid.py` in the helper directory.
- The User Scripts hook of the helper, `hook/script`. The check makes the hook that setup would write, and compares it with the installed hook.

The check cannot compare an image that `compose-build` built, because that image is not a published release.

`gh` (the GitHub command-line tool) is optional. When it is installed and signed in, the check also runs `gh release verify` on the release and `gh attestation verify` on the image. The image check needs the release workflow of the project. The check reports each failure.

When one Shazzzbot container with a published image runs, the first line shows its name and version, for example `Checking shazzzbot v1.1.0 against its signed manifest`. On a helper-only server, this line is not there. Then the check prints a line for each item, followed by `PASS`, `FAIL`, or `INCOMPLETE`. When the signature does not verify, the check prints the error and `FAIL`, and no item lines. When the check cannot run, for example after a failed manifest download, it prints `cannot check:` and no result word. Each item line starts with one of these words:

| Word | Meaning |
|---|---|
| `ok` | The item matches the manifest. |
| `CHANGED` | The content, size, or file type of the item does not match the manifest. For `image digest`, it means that the container runs a different image. |
| `MISSING` | The file is in the manifest, but not on the server. |
| `EXTRA` | The file is in `/app` or in the helper directory, but not in the manifest. |
| `SKIPPED` | The check did not compare the item. The reason follows in parentheses, for example `(not installed)`. |
| `UNAVAILABLE` | The `gh` checks did not run: `gh` is not installed or not signed in. |
| `FAILED` | A `gh` check ran, but GitHub did not confirm the release or the image. |

The result is `FAIL` if an item result is not `ok`, `SKIPPED`, or `UNAVAILABLE`. Without such an item, a `SKIPPED hook/script` item makes the result `INCOMPLETE`, because the check did not include the startup hook. Otherwise, the result is `PASS`.

> [!NOTE]
> The hook is on `/boot`. If the check has no permission to read it, the line is `SKIPPED hook/script (needs root)`. If the hook does not exist, the line is `MISSING hook/script`. If the helper bundle and this copy of `setup.sh` came from different releases, the line is `SKIPPED hook/script (installed by vX.Y.Z)`. If `helper-unraid.json` is missing, the line is `SKIPPED hook/script (helper bundle unavailable)`. If `shazzzbot-helper-unraid.py` is missing or changed, the line is `SKIPPED hook/script (helper source unavailable)`.

`verify` has these exit codes:

- `0`: `PASS`.
- `1`: `FAIL`. A signature that does not verify also gives `FAIL`, after the line `signature does not verify against the pinned release key`. The same is true for a manifest that names a different version, after the line `manifest for vX.Y.Z names vA.B.C`.
- `2`: incomplete or cannot check. The output gives the reason. If the check skipped the hook because a different release installed the helper, run `bash shazzzbot.sh verify --version vX.Y.Z` as `root` with that installer release. The wrapper does not accept versions below `v1.1.0`. It also exits with code 2 if an option is not valid or if it cannot verify the download.
- `124`: the check was stopped after it ran for more than 15 minutes.

## The setup files

From the release, `shazzzbot.sh` downloads `source.tar.gz`, `SHA256SUMS`, and `SHA256SUMS.sig`. After it verifies the archive, the wrapper gives `--source-sha256` to setup for `install` and `upgrade`. It leaves the option out for `verify`, `uninstall`, and `recover`, and when you supply a local helper bundle. With an image method, setup stops if that value does not match the source of the signed release that it installs. `compose-build` builds from git, so setup does not check the value, and it tells you this. `source.tar.gz` contains the source that setup needs, but not the prebuilt demo frames (`docs/demo/frames/`, `frames.json`, and `snapshots.json`).

> [!NOTE]
> `setup.sh` must have the full source tree next to it: `tools/`, `shazzzbot/`, and `shazzzbot-helper-unraid.py`. If you copy only `setup.sh`, it stops with an error.

The table below shows the installer files and the related tools. Select a file to read it on GitHub.

| File | What it does |
|---|---|
| [`setup.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/setup.sh) | Reads the options and checks the owner and permissions of each installer file. Then it loads the files below and asks before the first change (`-y` skips the question). |
| [`tools/setup_prereqs.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_prereqs.sh) | Checks the prerequisites and shows the method menu. It checks the config in a temporary container. After a failure, it restores the previous files and containers. |
| [`tools/setup_runtime.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_runtime.sh) | Sets a time limit for each docker, git, and curl command, and resets the Docker, Compose, and Git environment variables. It also shows the keep, upgrade, migrate, repair, or reinstall menu. |
| [`tools/setup_install_helper.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_install_helper.sh) | Downloads the helper, verifies it, and installs it in the helper folder. It creates an API key if there is none, and writes the User Scripts hook of the helper on `/boot`. Before it schedules or starts the helper, it asks. |
| [`tools/setup_layout.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_layout.sh) | Makes the bot folder, its backups folder, and the helper folder (for a helper install). It also makes a private work folder in `/tmp/shazzzbot-helper`. |
| [`tools/setup_source.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_source.sh) | Downloads the release source archive and verifies it. For `compose-build`, it clones the Git repository instead. The source goes into the work folder. |
| [`tools/setup_helper_only.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_only.sh) | Runs setup with `--helper-only`. When you select a bot directory that setup manages, it can update the helper key and socket settings in the `.env` of that bot. |
| [`tools/setup_session.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_session.sh) | Holds the installer lock file. When setup ends, it deletes the temporary files. When setup fails, it starts the restore from backup. |
| [`tools/setup_detect.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_detect.sh) | Changes nothing. It finds an existing install, sets the default folders, and asks whether this machine is a bot node or a relay node. |
| [`tools/setup_configure.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_configure.sh) | Runs the setup questions in a container, and writes .env, config.toml, and the data folder. It saves a copy of the answers, with the token, in the backups folder. |
| [`tools/setup_api.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_api.sh) | Holds the probe for the reserved Unraid API mode. In files mode, which is the only mode in 1.1.0, setup does not run this probe. |
| [`tools/setup_data.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_data.sh) | For an upgrade, copies the app data to a new generation. For the copy, it stops the previous containers. It also starts the trial and writes the selected generation to `.setup-data`. It finishes the commit, or cleans up after a rollback. |
| [`tools/setup_journal.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_journal.sh) | Saves the recovery, launch, and commit records. At the next run, it checks them and finishes the commit or the rollback. When recovery is complete, it removes them. |
| [`tools/setup_helper_recovery.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_recovery.sh) | Checks the helper recovery plan and records it, and restores the helper files. It starts the helper only if recovery allows it. |
| [`tools/setup_legacy_app.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_legacy_app.sh) | After an interrupted 1.0.x setup run, checks the previous containers. If a previous container is stopped or missing, it checks the recovery plan and asks for your approval. After you approve, it saves the plan, restores the files, and does the approved step for each container. It does not change a stopped or missing Compose container when the backup has no image for it. |
| [`tools/setup_compose_recovery.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_compose_recovery.sh) | Before setup replaces the previous Compose services, checks that setup can restore them. It stages the launch and rollback files. After a failure, it reuses the checked previous containers, or recreates them from the recorded local images. It starts only the services that were running before. |
| [`tools/setup_deploy.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_deploy.sh) | Writes compose.yaml and `docker-proxy/haproxy.cfg`, and pulls or builds the image. It uses docker compose or docker run to replace the containers of this install, and then waits for a healthy report. |
| [`shazzzbot/__init__.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/shazzzbot/__init__.py) | Sets the version number and the source URL. Python runs it each time that setup imports Shazzzbot code. |
| [`shazzzbot/helper/`](https://github.com/mrchrisneal/shazzzbot/tree/main/shazzzbot/helper) | Helper code that setup imports. Setup uses it to find the real pool path of appdata, to create the helper and `/tmp/shazzzbot-helper` folders, and to run testparm for the flash share check. |
| [`shazzzbot/schema.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/shazzzbot/schema.py) | Changes nothing. For the config check, it lists each config.toml setting with its type and default value. |
| [`shazzzbot/migrate.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/shazzzbot/migrate.py) | Changes nothing on disk. Before the config check, it upgrades an older config.toml to the current format in memory. |
| [`VERSION`](https://github.com/mrchrisneal/shazzzbot/blob/main/VERSION) | Changes nothing. It holds the release number of this source. Unless you give `--version`, the image methods install that release. Unless you give `--version`, a helper that `compose-build` downloads gets its version from the `VERSION` file of the checkout. |
| [`tools/__init__.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/__init__.py) | An empty file. With it, Python can load the `tools/setup_*.py` files as one package. |
| [`tools/setup_answers.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_answers.py) | Saves the full text of .env and config.toml, with the token, to `wizard-answers.json` in the backups folder. When either file is missing, it uses the saved text again. |
| [`tools/setup_artifacts.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_artifacts.py) | Checks the release manifest and the SHA-256 digest of each download. It unpacks the source archive into the work folder, with limits on paths, file count, and size. |
| [`tools/setup_bundle.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_bundle.py) | For `--helper-bundle`, reads a local helper bundle and compares each file with its manifest digest. Then it copies the files into the work folder. |
| [`tools/setup_compose_recovery.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_compose_recovery.py) | Compares a Compose rollback with the mounts and ports of the previous containers. On request from setup, it writes a temporary launch file or a checked rollback file. |
| [`tools/setup_config.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_config.py) | Asks the setup questions in a container and checks .env and config.toml. With the bot token, it lists Discord servers and channels, or sets the bot icon after a yes. |
| [`tools/setup_data.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_data.py) | Checks the data path and the free space. It records the copy plan and its progress, and copies the app data to a new generation. During a rollback, it removes a checked trial copy. |
| [`tools/setup_data_consumer.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_data_consumer.py) | Changes nothing. It reads the selected and kept data, checks the Docker mounts and relay files, and lists the known data generations. |
| [`tools/setup_data_launch.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_data_launch.py) | Records the exact IDs of the trial containers, and checks their images and mounts. For a committed generation, it writes the `committed` marker and tries to write the `admitted` marker. In a rollback, it finds the trial containers that setup can remove. |
| [`tools/setup_data_retention.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_data_retention.py) | Before a copy, checks data retention. After commit, it removes a recorded older data directory only if it can prove two things: this install owns it, and no container uses it. The active and the previous generations stay. |
| [`tools/setup_detect.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_detect.py) | Changes nothing. To report what is installed, it reads Docker container labels, install files, and the User Scripts schedule. It compares the result with the release that setup installs. |
| [`tools/setup_docker_guard.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_docker_guard.py) | Holds the installer lock open while a Docker command and its child processes run. When they go past the time limit, it stops them. It does not write files. |
| [`tools/setup_exports.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_exports.py) | Only the tests use it. It lists the SMB and NFS export paths, and fails when a private folder is inside one. |
| [`tools/setup_files.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_files.py) | Reads and writes files with safety checks. It refuses symbolic links, and files that have the wrong owner or give write access to the group or others. It replaces a file only when the new copy is complete. |
| [`tools/setup_helper.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper.py) | Uses the pid file and command line to find the running helper. It stops the helper with SIGTERM, and starts it with the User Scripts hook script. |
| [`tools/setup_helper_env.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_env.py) | Makes a backup of the .env file of the bot. Then it adds or updates `SHAZZZBOT_HELPER_KEY` and `HELPER_SOCKET_DIR` in that file. |
| [`tools/setup_helper_generation.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_generation.py) | Stages a checked helper generation and tests it. It writes the switch record and the startup hook, and then finishes the switch. After commit, it removes the older generations that it can prove belong to this install. The active generation stays, and the previous one too, if it exists. |
| [`tools/setup_helper_legacy.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_legacy.py) | Changes nothing. It reads and checks the files of a released 1.0.x helper. It also checks if the original startup entry of that helper lets it run. |
| [`tools/setup_helper_only.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_only.py) | Checks the helper and its bundle, and prepares the helper settings of the bot. It also runs the generation install and finish operations. |
| [`tools/setup_helper_transaction.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_helper_transaction.py) | For `--helper-only`, holds the backups and the recovery marker in the `transactions` folder of the helper. After a failure, it restores the backups. |
| [`tools/setup_journal.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_journal.py) | Changes nothing. It encodes and checks the recovery and launch records, and calculates the digest of the launch record. |
| [`tools/setup_layout.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_layout.py) | Reads and writes `.setup-state`, and names the image tags of this install. It rewrites compose.yaml for the new image, or for the previous image after a failure. |
| [`tools/setup_ledger.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_ledger.py) | Keeps `install-ledger.json`, the record of the directories that setup created or found. With it, `--uninstall` deletes only the directories that setup created. |
| [`tools/setup_legacy_launch.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_legacy_launch.py) | When recovery must recreate a missing 1.0.x container, it checks the previous local image, Docker network, mounts, and settings. It puts private launch files in the temporary work folder. |
| [`tools/setup_manage.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_manage.py) | For each file step, the shell files call it as `fs`. The steps are path and owner checks, safe reads and writes, backups, restores, digest checks, and helper start and stop. |
| [`tools/setup_pack.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_pack.py) | For ship.sh, unpacks the shipped git objects in the source folder under `/tmp`. Then it uses `git reset --hard` to check out the given commit. |
| [`tools/setup_probe.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_probe.py) | Changes nothing. It reads Unraid and Docker information, and looks for local services so that it can suggest setup answers. It prints the results in JSON format. |
| [`tools/setup_schedule.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_schedule.py) | Makes the User Scripts hook script that runs the helper. It adds an At Startup of Array entry for that script to the User Scripts `schedule.json` on `/boot`. |
| [`tools/setup_schema.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_schema.py) | Changes nothing. It compares config.toml with the settings schema and reports errors. It also makes a copy with the missing defaults added as comments. |
| [`tools/setup_steps.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_steps.py) | Asks the setup questions about the time zone, services, restart access, and command roles. It changes the candidate settings in memory. Then the wizard writes them. |
| [`tools/setup_uninstall.sh`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_uninstall.sh) | Runs `--uninstall`. It prints the plan and removes the containers, the setup files, and the helper of this install. It deletes the data only with `--remove-data`. |
| [`tools/setup_verify.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_verify.py) | Changes nothing. For `--verify`, it compares the installed files with the signed file manifest of their release (see [File verification](#file-verification)). |
| [`tools/manifest.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/manifest.py) | Reads a release file manifest and uses `ssh-keygen` to check its signature. It compares each file with its SHA-256 digest and size. |
| [`release-signers`](https://github.com/mrchrisneal/shazzzbot/blob/main/release-signers) | Holds the public key for release signature checks. |
| [`tools/setup_transaction.py`](https://github.com/mrchrisneal/shazzzbot/blob/main/tools/setup_transaction.py) | Makes a backup of each file before setup replaces it, and restores the backups after a failure. It writes the migrated config.toml, and keeps only the newest `--keep` backups (default 5). |

> [!NOTE]
> The table lists `shazzzbot/__init__.py`, `shazzzbot/schema.py`, `shazzzbot/migrate.py`, `shazzzbot/helper/`, and `tools/__init__.py` because setup.sh imports them. setup.sh checks the owner of `shazzzbot-helper-unraid.py`, but does not run it, because the helper comes from the release download or from `--helper-bundle`. It does not run `tools/build_helper.py`, which is only in the `--help` text.

## Installation without setup

Use these steps to install the bot without `setup.sh`. First, create the application and the token (see [Discord application and bot](Installation#discord-application-and-bot)).

### Bot invite

1. On the **OAuth2** page, open the **URL Generator**.
2. Under **Scopes**, select `bot` and `applications.commands`.
3. Under **Bot Permissions**, select these permissions:
   - View Channels
   - Send Messages
   - Embed Links
   - Attach Files
   - Read Message History
   - Manage Messages
4. In a browser, open the generated URL and select your server.

For that set, the permission integer is `125952`. In each status channel, the bot needs the first five permissions, and setup checks them before it reports that the install is ready. [Channel cleanup](Configuration#channel-cleanup) also needs Manage Messages in those channels. In the audit channel, the bot needs View Channels and Send Messages. In the commands channel, it needs View Channels and Send Messages, and also Read Message History and Manage Messages for [Channel cleanup](Configuration#channel-cleanup). `/blowup` also needs Send Messages in the channel where you use it.

After the invite, limit the commands of the bot to its own channels (see [Command channels](Installation#command-channels)).

> [!NOTE]
> The bot works in only one Discord server. If it finds that it is in a different server, it leaves that server.

### Discord ids

1. In Discord, open **User Settings > Advanced** and turn **Developer Mode** on.
2. Right-click the server icon and click **Copy Server ID**. This value is `guild_id`.
3. Right-click the status channel and click **Copy Channel ID**. This value is the `channel` of the first `[[outputs]]` block.
4. Right-click the audit channel and click **Copy Channel ID**. This value is `audit_channel_id`.
5. For each role that gets a permission tier, open **Server Settings > Roles**, right-click the role, and click **Copy Role ID**.
6. For each person that gets a permission tier, right-click the name and click **Copy User ID**.
7. Optional: for `commands_channel_id`, copy the channel id of a commands channel. For `blowup_user_id`, copy the user id that `/blowup` pings.

Make the audit channel a separate, private channel. Each time a person makes a change, the bot posts there.

### Configuration files

Download the repository on the Unraid server, and create the two files:

```bash
cd /mnt/user/appdata
git clone https://github.com/mrchrisneal/shazzzbot.git shazzzbot
cd shazzzbot
cp .env.example .env
cp config.example.toml config.toml
```

1. In `.env`, put the bot token after `DISCORD_TOKEN=`.
2. Add an install id to `.env`. Without it, Compose stops:

   ```bash
   echo "SHAZZZBOT_INSTALL_ID=$(openssl rand -hex 16)" >> .env
   ```

3. In `.env`, set `DOCKER_GID` to the numeric group ID of the Docker socket. To get it for the default socket, run `stat -Lc '%g' /var/run/docker.sock`. That group must be able to read and write the socket.
4. Do not change `HELPER_SOCKET_DIR=/tmp/shazzzbot-helper/socket` from `.env.example`. If the directory does not exist, Docker creates it.
5. Open `config.toml`. Leave `config_format = 2` as it is, and set `guild_id`, `audit_channel_id`, and the `channel` of the first `[[outputs]]` block. For each additional status channel, add another `[[outputs]]` block (see [Outputs](Configuration#outputs)).
6. The tier tables are `[perms.view]`, `[perms.operate]`, and `[perms.admin]`. Each has a `roles` list and a `users` list. Add the ids that get each tier (see [Permissions](Configuration#permissions)).
7. If people must restart containers from Discord, set `allow` in the `[restarts]` table (see [Restarts](Configuration#restarts)).
8. Protect the files, and create the data directory. Inside its container, the bot runs as user id `10001`:

```bash
chmod 600 .env config.toml
chown 10001 config.toml
mkdir -p data
chown 10001 data
```

> [!NOTE]
> Make sure that `config.toml` exists before the first start. Otherwise, Docker creates an empty directory with that name, and the bot cannot start.

The bot gets tokens and keys only from the environment, that is, from `.env`. If `config.toml` has a setting that the bot does not know, the bot stops with an `unknown setting` error. [Environment variables](Configuration#environment-variables) lists all variables, and [Configuration](Configuration) describes every setting.

### First start

Run these commands on the Unraid server, in the repository directory. If you set `NOTIFY_DIR` in `.env`, use that directory in the first command.

```bash
mkdir -p /tmp/notifications
docker compose up -d --build
```

Compose builds an image from `Dockerfile` and pulls the `haproxy` image. Then it starts two services:

- `shazzzbot`: the bot.
- `docker-proxy`: a filter in front of the Docker socket (see [Security model](Security-model)).

Install the [Host helper](Host-helper) on the server for the Tasks section and the UPS shutdown setting.

After the first poll, the status message shows in the status channel. When the bot connects, the slash commands show in your server.
