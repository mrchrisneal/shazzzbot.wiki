# Integrations

[Configuration](Configuration) has the full settings. [Slash commands](Slash-commands) has the
command options, permissions, confirmation, and audit rules. The command tiers on this page are
the default tiers. A command grant can also give access.

## Discord

The bot posts panels in the output channels and keeps them updated. When the System node summary
also shows a relay or host helper, the bot is in it too.

Set `guild_id` and at least one `[[outputs]]` block with a `channel`. These keys have no defaults.
`commands_channel_id` and `audit_channel_id` are unset by default. Without a commands channel,
commands use the output channels. The permission lists are empty by default.
See [Outputs](Configuration#outputs) and [Permissions](Configuration#permissions).

Set `DISCORD_TOKEN` in the `.env` of the bot. Use `/ping` and `/botstats` (`view`) or `/doctor`
(`admin`). The [collector settings](Configuration#collectors) apply to optional collectors, and the
disabled list is empty by default. `/botstats` shows the state of each collector.

## Unraid host

Linux and Unraid data come from read-only mounts. System has host usage and alerts. The History
charts plot CPU, RAM, disk I/O, and network I/O. Disks has array and pool capacity, disk
activity, and disk health. Top Apps lists the workloads that use the most CPU and RAM. Tasks
includes native parity and mover activity.

The `[host]` defaults are `source = "files"`, `root = "/host"`, and `emhttp = "/host/emhttp"`.
The sample interval defaults to 10 seconds and `[history] days` defaults to 7.
The System title defaults to `"Unraid System Info"`. Its subtitle defaults to `""`.
See [Host](Configuration#host) and [Thresholds](Configuration#thresholds).

The optional Events section can read the Unraid notification history and show task and UPS notices.
Under `[events]`, `enabled = false`, `shown = 10`, and `notifications = "/host/notifications"`
are the defaults. Set `notifications` to `""` to skip Unraid notification history.
For the host folder, setup uses `NOTIFY_DIR`, or `/tmp/notifications` if that is not set. If
setup cannot use the folder, it leaves out the mount. Make the host folder available, and then
choose reinstall to recreate the bot with the mount.

Access to host files needs no secret. The related commands are `/status` and `/chartgen`
(`view`), and `/panel refresh` and `/charts window` (`operate`).

## Unraid API

> [!NOTE]
> This release supports only `[host] source = "files"`. The config refuses `source = "api"`.

The reserved `[unraid_api]` keys `url`, `tls_name`, and `tls_sha256` each default to `""`.
`UNRAID_API_KEY` is reserved, so leave it unset. In this release, this integration adds no panel
rows or commands.

## Docker proxy

Docker Containers shows the engine, the image and container counts, stacks, and networks. The
bot can use the container state in Services and the Docker inventory in Top Apps. If the proxy
fails after a successful read, the bot marks the inventory as stale.

`[host] docker_proxy` is unset by default. The example config uses `http://docker-proxy:2375`.
`[restarts] allow` defaults to `[]`, which blocks all targets.
`[restarts.groups]` defaults to `{}`. See [Restarts](Configuration#restarts).

The bundled proxy needs no secret. `/docker start`, `/docker stop`, `/docker stats`,
`/docker restart`, `/docker restart-stack`, and `/docker restart-group` use the `operate` tier.
Each needs a proxy, an allowlist match, and an audit channel. A command that changes a container
must post to the audit channel before it acts.

### Watchtower

The bot reads `--schedule` from the commands of Watchtower containers in the Docker inventory, and
adds those schedules to Tasks. The [task display settings](#task-display) apply. Watchtower has no
key or secret of its own. When the host helper gives fresh task data, `/schedule` (`view`) includes
these schedules.

## Host helper

The [host helper](Host-helper) reads Unraid data and accepts a fixed set of actions. It checks the
peer user ID, and it authenticates every request with a shared key.

- The `tasks` read adds cron schedules, User Scripts schedules, and task activity to Tasks.
- The Tasks reply can give Unraid update information to System, and SMART flags to Disks. With
  monitor flags, the bot shows the SMART warnings from those flags that are not acknowledged. If
  the bot has access, it can read the monitor file itself. Without flags, it uses the SMART cache
  and can include legacy warning information from the helper.
- The `ups_shutdown` read can add the Unraid shutdown rule to the UPS row.
- The `vms` read adds VM names and states to VMs. When the bot can match a VM to host
  measurements, it adds CPU and RAM values.
- The helper gives its response time to the System node summary, and its version information
  to `/update`.

By default, the config has no helper connection. If you set `[helper]`, its `socket` and
`key_env` fields are required. Setup uses `/run/shazzzbot-helper/helper.sock` and
`SHAZZZBOT_HELPER_KEY`. Put the key in the `.env` variable that `key_env` names.

`[vms] allow` defaults to `[]`, which shows all names. `[vms] states` defaults to
`["running", "paused", "stopped"]`. See [Helper](Configuration#helper).

The `enabled` list in the helper's `config.json` defaults to `[]`. A new full-profile install
enables `tasks`, `ups_shutdown`, and `vms`. An upgrade can keep the list that exists. The
authenticated `hello` read does not need an entry in `enabled`.
`/schedule` (`view`) needs the `tasks` read. The `/parity` and `/vm` actions (`admin`)
need `parity` and `vm`, respectively, in the helper's `enabled` list.
`/update` uses the `admin` tier.

### File Integrity

The helper reads the progress of the Dynamix File Integrity plugin, so Tasks can show disk
progress and an ETA. Use the [task display settings](#task-display). This plugin has no secret
or slash command of its own.

### Appdata Backup

The helper reads the activity and the completed run times of the Appdata Backup plugin. Tasks can
show this activity and calculate its ETA from the last run time. Use the
[task display settings](#task-display). This plugin has no secret or slash command of its own.

### Task display

The `[tasks]` defaults are `shown = 20`, `ignore = []`, and `long_running_minutes = 60`.
`[tasks.rename]` defaults to `{}`. The `heavy_kinds` default includes `parity`, `file_integrity`,
`appdata_backup_plugin`, and `appdata_backup_script`. These settings apply to helper data
and to the tasks that the bot detects itself. See [Tasks](Configuration#tasks).

## Service checks and relays

Services shows the container state and the Local, VPN, and Public results. A check without a
container is listed under **External Checks**. Warnings and failures can add entries to System
Alerts.

Under `[services]`, `columns` defaults to `["Local", "VPN", "Public"]`, `ignore` and
`checks` to `[]`, and `public_host` to `""`. A check block needs a `name` and at least
one container, URL, or TCP target. The `container`, `url`, `tcp`, `vpn_url`, `vpn_tcp`,
`public_url`, `public_tcp`, and `expect` keys each default to `""`.
See [Services](Configuration#services) for the full list and [stage rules](Service-checks#stages).

`every` is unset by default, so the 60-second cycle applies. The minimum is 1 second for a check
that names a container, and 60 seconds for a check without one. Panel collection can start a new
cycle once the previous cycle finishes and at least 60 seconds have passed since it started.
Each cycle runs the checks that are due.

`tls_name`, `tls_sha256`, and `token_env` default to `""`. `allow_http` defaults to `false`.
The TLS options apply to Local and VPN HTTPS. Use only one of them: `tls_name` keeps CA
verification, and `tls_sha256` pins the leaf certificate instead of CA verification. For a
Bearer key, set `token_env` to the name of a `CHECK_...` variable, and put its value in `.env`.

A URL with a key needs a private, loopback, or Tailscale IP address and a 2xx reply. If the
variable has no value, the first keyed stage that the check reaches fails with `no key`. The key
is used only in Local and VPN URL probes. A keyed URL over HTTP needs `allow_http = true`.

`/services` (`view`) shows the latest results and the link origins that are available.

## Relay

A relay runs Public checks from a different machine and adds a node to System. To check
published ports, configure the Docker proxy, a relay, and `[services] public_host`. The result is
in Services, under **Open to the internet**. With the default `public_host = ""`, port probes are
off.

By default, the bot has no relay. Put the secret pairing value in `RELAY` in the `.env` of the
bot. For more relays, use `RELAY_2`, `RELAY_3`, and so on.

On the relay, `RELAY_ALLOW` needs at least one host name or IP address. `RELAY_KEYS` is empty by
default and can hold more keys for the relay to accept. The relay makes its first key in
`api.key`. Its defaults are `RELAY_DIR=/data` and `LOG_LEVEL=info`. By default, the Compose
listener uses TCP port 8443 and `RELAY_BIND=0.0.0.0`.

The relay needs TLS 1.3 or later. The bot verifies the certificate fingerprint of the relay, and
authenticates with the pairing key.
See [Relay setup and authentication](Service-checks#relay).

For service results, use `/services` (`view`). For relay versions, use `/update` (`admin`).

## Forgejo and GitHub

You can add up to three `[[forges]]` blocks, and the list is empty by default. Each block gets its
own section. No more than one forge can add a System summary with `system_row = true`.

Each block needs `type`, `token_env`, and `repos` (1 to 10 repositories). Put the token in
the `.env` variable that `token_env` names. The defaults are `allow_http = false`,
`system_row = false`, `latest = 5`, `pinned = []`, and `pushes = "per_repo"`.
`[forges.filter]` defaults to `{}`. The defaults for `url`, `name`, and `show` come
from the provider. See [Forges](Configuration#forges).

`/botstats` (`view`) shows the collector state.

### Forgejo

Use `type = "forgejo"`. Forgejo has no default URL. Enter the server URL without `/api/v1`.
The default name is `"Forgejo"`.

By default, the tables show CI, recent runs, jobs, server vitals, pushes, and the counts of open
issues and pull requests. Jobs has no more than three rows, and warns when work runs for more
than two hours or waits for more than 30 minutes.

### GitHub

Use `type = "github"`. The default URL is `"https://api.github.com"` and the default name is
`"GitHub"`. By default, the tables show CI, recent runs, pushes, and the counts of open issues and pull requests.

## Jellyfin

The Jellyfin row in System counts the direct play, direct stream, and transcode sessions from
`/Sessions`. With no active sessions, the row shows `0 streams`. If the bot cannot read the
sessions, it shows `unreachable`.

The `[jellyfin]` defaults are `url = ""` and `allow_http = false`. An empty URL turns the
integration off. If you set a URL, also set `JELLYFIN_KEY` in `.env`.
See [Jellyfin settings](Configuration#jellyfin). There is no Jellyfin command.

## Speedtest Tracker

For a completed test, the Speedtest row in System shows the download and upload speed, the ping,
and the age of the result. Usually, the bot polls for new results no more than once every five
minutes. A failed poll, a failed or skipped test, or an old completed result can add a System
alert.

The `[speedtest]` defaults are `url = ""`, `allow_http = false`, and `stale_hours = 12`.
An empty URL turns the integration off. `stale_hours` accepts 1 to 168. Make it longer than the
time between tests. See [Speedtest settings](Configuration#speedtest).

Set `SPEEDTEST_KEY` with `results:read`. `/speedtest run` (`operate`) also needs
`speedtests:run`. The command uses `SPEEDTEST_RUN_KEY` when it is set, and `SPEEDTEST_KEY` when it is not. After a
successful queue request, the next collection checks the result without the usual poll wait, and
a 10-minute command cooldown starts.

## UPS (NUT)

The UPS row in System reads its values from Network UPS Tools (NUT). It shows the charge, the time
left, the status, the load, and the watts when they are available. A tilde before the watts
means an estimate. The optional helper can add the shutdown rule of the Unraid NUT plugin. With
Events enabled, the bot can show confirmed power changes.

`[ups] target` defaults to `""`. Set it to `name@host` or `name@host:port` to read a UPS.
The default port is 3493. Put an IPv6 address in brackets.

See [UPS settings](Configuration#ups). The bot reads NUT values with no login.
NUT has no command.

## Netdata

The bot reads the active warning and critical alarms from `/api/v1/alarms`, and adds them to
System Alerts. If the request fails, it adds `Netdata unreachable`.

The `[netdata]` defaults are `url = ""` and `ignore = []`. An empty URL turns the
integration off. To hide alarms that match a chart and alarm pattern, use `ignore`.
See [Netdata settings](Configuration#netdata). There is no Netdata secret or command.

## GitHub releases

The bot checks for the latest public Shazzzbot release, and waits six hours after each successful
check. When there is a newer bot release, the panel footer gets an update notice. This check
needs no secret, and its URL cannot be changed.

`[node_updates]` defaults to `{}`. Each entry needs `hostname` and `command`.
When the bot shows the command, the optional `run_on` defaults to the host name of the entry.
`/update` (`admin`) shows the node versions and prints the configured update commands. If you
leave out the helper command, it shows the verified release installer command for the helper.
See [Node update commands](Configuration#node-update-commands).

## Preview editor

The optional browser editor uses the data of the bot. It has no Discord panel row or command.
Under `[preview]`, `enabled` defaults to `false`, `bind` to `"0.0.0.0"`, and `port` to
`8780`. `user` and `password_hash` default to `""`. For a custom login, set both. To get a
generated login, leave both empty. Preview uses no `.env` secret.
See [Preview](Configuration#preview).
