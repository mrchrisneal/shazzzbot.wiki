# Configuration

The bot reads `/config/config.toml` inside its container. Compose mounts your `config.toml` at that path, read-only. To read a different path, set the `SHAZZZBOT_CONFIG` environment variable.

The file uses top-level keys and named tables, for example `[history]` and `[[outputs]]`. Put every top-level key above the first `[table]` line. In TOML, a line after a table header belongs to that table. Thus a key under `[tasks.rename]` is a task name. When a `[tasks]` key is there by mistake, the bot stops with `['shown'] sit under [tasks.rename]; move them above it, into [tasks]`.

At start, the bot checks the file. When a setting is unknown, missing, or not valid, the bot stops, and the log names that setting, for example `unknown setting 'intervall'; did you mean 'interval'?`. Service keys and tokens go in `.env` (see [Environment variables](#environment-variables)). The one exception is the preview password hash, which goes in `[preview] password_hash`.

`config.example.toml` lists every key with its default and a one-line comment. The [preview site](https://shazzzbot.neal.media) has a settings editor, which checks the display settings that it can edit against a base configuration. Setup and the bot check the deployment settings and the credentials too.

## Top-level settings

> [!TIP]
> When `setup.sh` creates `config.toml`, it sets `guild_id`, `audit_channel_id`, `commands_channel_id`, and `timezone` from your answers. It sets `blowup_user_id` to the server owner if you answer yes.

| Key | Type | Default | Description |
|---|---|---|---|
| `config_format` | integer | none, required | The format of the file. Use `2` in a new file. The bot reads a 1.0.x format-1 file and converts it in memory. It refuses any other format. |
| `guild_id` | integer | none, required | The id of your Discord server, a positive integer. |
| `audit_channel_id` | integer | none | The id of the audit channel. `0` or no value turns audit posts off, and commands that need an audit channel then refuse to run. |
| `commands_channel_id` | integer | none | The channel where slash commands run. With `0` or no value, commands run in the output channels. In any other channel of the server, the bot sends a private reply that names the allowed channels. |
| `cleanup_hours` | integer | `0` | Hours before the bot deletes other messages in the status channels and the commands channel. `0` turns cleanup off. The maximum is `336`. See [Channel cleanup](#channel-cleanup). |
| `blowup_user_id` | integer | `0` | The user that `/blowup` pings. `0` turns `/blowup` off. |
| `interval` | integer | `10` | Seconds between host readings. The minimum is `5`. |
| `edit_every` | integer | `60` | Seconds between edits of a message without images. The minimum is `5`. An `[[outputs]]` block can set its own value. |
| `image_every` | integer | `60` | Seconds between image uploads of a message with images. The minimum is `60`. An `[[outputs]]` block can set its own value. |
| `state_file` | string | `"/data/state.json"` | The file that keeps these items across restarts: the message ids, the chart time span, the task run times, the learned upload budget, the maintenance mode, the `/net` host list, and the parity check log. |
| `log_level` | string | `"info"` | The log level: `"debug"`, `"info"`, `"warning"`, or `"error"`. `"debug"` adds detail from Shazzzbot only, not from the libraries that it uses. A change needs a restart. |
| `debug_hours` | integer | `24` | Hours that `"debug"` stays on after the bot starts. After that time, the level changes to `"info"`. `0` keeps debug on. The maximum is `168`. |
| `burst_commands` | integer | `10` | The number of slash commands from one account in `burst_seconds` that makes the bot post a flag to the audit channel. The commands still run. `0` turns the check off. The maximum is `100`. A change needs a restart. See [Command bursts](#command-bursts). |
| `burst_seconds` | integer | `60` | The time window for `burst_commands`, from `1` to `3600` seconds. A change needs a restart. |
| `timezone` | string | `"UTC"` | An IANA time zone name, for example `"America/New_York"`. The bot uses it for the time stamps on the images, the next run of each task, and the clock times of edits and uploads. |
| `green_ok` | boolean | `false` | `true` shows a green dot on rows with no problem. `false` shows a dark square. |
| `order` | list of section names | all sections, in the order of [Sections](#sections) | The order of the sections, top to bottom, for example `["system", "services"]`. Each name can appear once. Sections that are not in the list follow in the default order. |
| `[[outputs]]` | array of tables | none, required | One block for each status channel. See [Outputs](#outputs). |

Leave `state_file` at its default. It must be inside the `/data` volume that `compose.yaml` mounts. The chart history (`history.db`), the Top Apps history (`apps.json`), the generated preview login (`preview-login.json`), the permission groups (`perms.json`), and the `/config` changes (`config-overrides.json`) go in the same directory.

The other keys are tables. Each one has its own section on this page:

- [`[render]`](#render-modes), [`[history]`](#history), [`[system]`](#system), and [`[host]`](#host).
- [`[thresholds]`](#thresholds), [`[perms.*]`](#permissions), and [`[restarts]`](#restarts).
- [`[collectors]`](#collectors), [`[vms]`](#vms), and [`[events]`](#events).
- [`[tasks]`](#tasks), [`[services]`](#services), [`[ups]`](#ups), [`[netdata]`](#netdata), [`[jellyfin]`](#jellyfin), and [`[speedtest]`](#speedtest).
- [`[[forges]]`](#forges), [`[helper]`](#helper), [`[node_updates.*]`](#node-update-commands), and [`[preview]`](#preview).

### Channel cleanup

If `cleanup_hours` is more than `0`, the bot deletes old messages in its status channels and its commands channel. It does this at start, and then every hour. It never cleans the audit channel.

The bot keeps these messages:

- Its live status messages.
- Pinned messages.
- Messages newer than `cleanup_hours`.
- Messages from other bots.
- Its own messages in a channel while a status message post there is not yet confirmed.

The bot deletes every other message. In each channel, a pass looks at no more than 500 old messages. If a pass looks at 500 messages in a channel, or times out, the next pass starts after 10 minutes, not after 1 hour.

> [!WARNING]
> Cleanup also deletes messages from members, and Discord cannot undo a delete. To keep a message, pin it, or set `cleanup_hours = 0`.

In each channel, cleanup needs View Channels, Read Message History, and Manage Messages. Older invite links did not request Manage Messages. If Manage Messages is missing, the status messages still work, and the bot skips cleanup in that channel. The status messages themselves also need View Channels and Read Message History in a status channel. After each start, the bot logs one warning for each channel and tries to post that warning to the audit channel: `Channel cleanup is unavailable in <#id>; give Shazzzbot Manage Messages in <#id> to enable cleanup, and allow View Channel and Read Message History.` The log shows the channel ID in `<#id>`. The audit channel shows the channel name.

### Command bursts

If one account uses `burst_commands` slash commands within `burst_seconds`, the bot logs a warning and posts a flag to the audit channel, for example `flag: 10 commands in 60s (latest /status)`. Each burst gets one flag only. The bot posts no more than one flag every 60 seconds, and the next post gives the number of flags that it held back. A flag does not stop any command.

## Outputs

> [!TIP]
> When `setup.sh` creates `config.toml`, it adds one `[[outputs]]` block for each status channel that you pick.

An output is the status panel in one channel. Add one `[[outputs]]` block for each channel. You must have at least one block. The first output is also the one that `/status` shows.

```toml
[[outputs]]
channel = 123456789012345678
[outputs.render]
docker = "text"

[[outputs]]
channel = 234567890123456789
sections = ["system", "history"]
image_every = 1800
edit_every = 120
```

| Key | Type | Default | Description |
|---|---|---|---|
| `channel` | integer | none, required | The channel id, a positive integer. Each output needs a different channel. |
| `sections` | list of section names | all sections | The sections to show, at least one, each name once. They appear in the `order` setting order, not in the order of this list. |
| `image_every` | integer | the top-level `image_every` | Seconds between image uploads in this channel. The minimum is `60`. |
| `edit_every` | integer | the top-level `edit_every` | Seconds between edits in this channel. The minimum is `5`. |
| `[outputs.render]` | table | `{}` | A mode for each section in this channel. It overrides the top-level `[render]` for the sections that it names. |

The panel of one output can use more than one message. A Discord message holds at most 10 embeds and 6000 characters of embed text. The bot puts each section in one embed and packs the sections in order into as few messages as possible. A section that is too long for one message gets cut, and its last row shows `...and N more`. When the panel needs fewer messages, the bot deletes its extra messages.

### Sections

| Name | Title | Contents |
|---|---|---|
| `system` | the `[system]` `title` | Host name, Unraid version, uptime, CPU, RAM, CPU temperature, load, disk I/O, network I/O, array use, the UPS, alerts, tasks, Jellyfin streams, and the node status. In image mode, the disk usage bars follow the System summary in the same image. |
| `history` | History | CPU, RAM, disk I/O, and network I/O charts. In image mode, they are an image of their own. |
| `disks` | Disks | The array state, and the temperature, used and free space, read and write rates, busy percent, and errors of each disk. A storage table shows the size, used, and free space of the array and of each pool. The SMART column shows a warning count, `ok`, or `-` when the state is unknown. The Issues & Alerts row shows the details. The bot uses the Unraid monitor flags when it can read them, and the cached SMART counters otherwise. |
| `services` | Services | The results of the service checks. Checks with no container go under an External Checks heading. |
| `docker` | Docker Containers | The engine version, the number of containers that run, and the state of each Compose stack. |
| `apps` | Top Apps | The ten busiest containers, VMs, and processes by CPU and by RAM, each with a trend line. |
| `vms` | VMs | The VMs from the host helper inventory and their states. See [VMs](#vms). |
| `tasks` | Tasks | The tasks that run now, with the elapsed time, and the tasks that run next. It also shows parity checks and the mover. |
| `forges` | the forge name | One section for each `[[forges]]` block. |
| `events` | Events | Recent Unraid notifications, task starts and finishes, and UPS power changes. See [Events](#events). |

The Disks section needs the Unraid `emhttp` files. The Docker section needs `[host] docker_proxy`. The Services section appears only when there are service checks or a relay.

The Top Apps trend lines cover the chart time span that `/charts window` sets. The bot keeps the history of each app in `apps.json`, so the trend lines survive a restart. A `(+)` after a process name shows that more than one instance of that process ran in the chart time span, and the row adds them up. Containers, VMs, LXC containers, and names that start with `*` never get a `(+)`.

## Render modes

The top-level `[render]` table sets a mode for each section. A section that the table does not name uses `"image"`. `[outputs.render]` changes the mode for one output.

```toml
[render]
tasks = "embed"

[[outputs]]
channel = 123456789012345678
[outputs.render]
system = "text"
```

The keys are the section names: `system`, `history`, `disks`, `services`, `docker`, `apps`, `vms`, `tasks`, `forges`, and `events`. Each value is one of these modes:

- `"image"`: a PNG image. This is the default for every section.
- `"text"`: a monospace table that fits a phone screen.
- `"embed"`: Discord embed fields.

The **Mixed** preset on the preview site sets `tasks = "embed"` and `"image"` for all other sections.

### Edit and image schedule

A message with no image sections changes at each multiple of `edit_every` seconds on the clock. The bot skips the edit when nothing in the message changed.

A message that holds images changes only when its images upload. The bot sends the text and the images of that message in one request, on the `image_every` schedule. Because `"image"` is the default mode, a panel with the default `[render]` changes on the `image_every` schedule. A section in `"text"` or `"embed"` mode changes on the `edit_every` schedule only when its message holds no images.

> [!IMPORTANT]
> Discord limits the image uploads in one server and does not publish the limit. In a test on 2026-11-14, one upload every 75 seconds (48 an hour) held, and refusals began near 65 uploads in an hour, counted across all channels. Uploads by other bots in the server appear to count too. Thus the bot uploads at most one image set every 75 seconds, for all outputs together. The bot learns the limit from the Discord replies, and that budget can delay an upload more. When Discord refuses an upload, the message keeps its old content and the bot tries again later.

`/panel refresh` and a change of `/charts window` ask for new images at once, within the same upload limit.

## Collectors

A collector is the part of the bot that reads one service: `docker`, `ups`, `netdata`, `jellyfin`, `forges`, `services`, `release`, or `speedtest`. With the `[collectors]` table, you can turn a collector off or give one collector its own log level. A change needs a restart.

| Key | Type | Default | Description |
|---|---|---|---|
| `disabled` | list of strings | `[]` | The collectors that never run. A disabled collector makes no requests and adds no rows or alerts. With `docker` disabled, the `/docker` commands answer `Docker is not configured.` |
| `log_levels` | table | `{}` | A log level for each collector: `"debug"`, `"info"`, `"warning"`, or `"error"`. The level applies to that collector only. A `"debug"` level changes to `"info"` after `debug_hours`, the same as `log_level`. |

```toml
[collectors]
disabled = ["jellyfin"]
log_levels = { forges = "debug" }
```

`/botstats` shows every collector as `disabled`, `not configured`, `waiting`, `ok`, or `failed`, with the time of its last run and the duration of that run.

## VMs

The `[vms]` table filters the VMs section. These filters give no permission to control a VM.

| Key | Type | Default | Description |
|---|---|---|---|
| `allow` | list of strings | `[]` | Exact VM names to show and suggest, each up to 128 characters. An empty list shows all names. |
| `states` | list of strings | `["running", "paused", "stopped"]` | The VM states to show. `stopped` includes the other libvirt states. |

## Events

The `[events]` table controls the Events section.

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | Boolean | `false` | Show the Events section. |
| `shown` | integer | `10` | The number of entries that the bot keeps and shows, from 1 to 20. |
| `notifications` | string | `"/host/notifications"` | The read-only Unraid notifications directory. An empty string skips Unraid notifications. |

## History

| Key | Type | Default | Description |
|---|---|---|---|
| `days` | integer | `7` | Days of chart history to keep in the data volume, from `1` to `7`. It is also the longest span that `/charts window` and `/chartgen` accept. |

## System

| Key | Type | Default | Description |
|---|---|---|---|
| `title` | string | `"Unraid System Info"` | The title of the System section. |
| `subtitle` | string | `""` | Text under the title. Empty shows no text. |

## Host

| Key | Type | Default | Description |
|---|---|---|---|
| `source` | string | `"files"` | Where the bot reads host data. In 1.1.0, `files` is the only supported value. |
| `root` | string | `"/host"` | The directory in the container that holds the host `proc` and `sys` mounts. |
| `emhttp` | string | `"/host/emhttp"` | The directory in the container that holds the Unraid `emhttp` state files. |
| `docker_proxy` | string | none | The URL of the Docker proxy. `config.example.toml` sets `"http://docker-proxy:2375"`. With no value, the bot does not read Docker, the Docker section is gone, and the `/docker` commands answer `Docker is not configured.` |

Keep `root` and `emhttp` at their defaults. They must agree with the mounts in `compose.yaml`.

The `[unraid_api]` keys `url`, `tls_name`, and `tls_sha256`, and the `UNRAID_API_KEY` environment variable, are reserved for API mode. API mode is not available in 1.1.0.

## Thresholds

Each threshold in the `[thresholds]` table is a pair of numbers, `[warning, critical]`, and the warning value must not be more than the critical value. A single number sets a warning level with no critical level. A value at or above a limit gets that level. Omit a threshold to keep its default.

| Threshold | Default | Applies to |
|---|---|---|
| `resource` | `[80, 90]` | CPU percent, RAM percent, and network percent of link speed. |
| `load` | `[0.7, 1.0]` | The load average divided by the number of CPU cores. |
| `iowait` | `[13, 24]` | The percent of time that the CPU waits for disk I/O. |
| `temp` | `[80, 95]` | CPU temperature in degrees Celsius. |
| `disk_full` | `[90, 95]` | The used-space percent of each disk and of the whole array. |
| `hdd_temp` | `[45, 55]` | Hard disk temperature in degrees Celsius. |
| `ssd_temp` | `[60, 70]` | SATA SSD temperature in degrees Celsius. |
| `nvme_temp` | `[70, 80]` | NVMe drive temperature in degrees Celsius. |
| `disk_busy` | `95` | The busy percent of each disk and of the busiest disk. It also sets the color of the Disk I/O bar. The default is a warning only. Use `[95, 99]` to add a critical level. |

```toml
[thresholds]
load = [0.7, 1.0]
disk_busy = [95, 99]
```

## Permissions

> [!TIP]
> When `setup.sh` creates `config.toml`, it sets `roles` in each tier from the Discord roles that you pick. It can also add the server owner to `users` in `[perms.admin]`.

The `[perms]` table holds three tier tables: `[perms.view]`, `[perms.operate]`, and `[perms.admin]`. Each tier table accepts these keys:

| Key | Type | Default | Description |
|---|---|---|---|
| `roles` | list of integers | `[]` | Discord role ids that get the tier. |
| `users` | list of integers | `[]` | Discord user ids that get the tier. |

```toml
[perms.operate]
roles = [123456789012345678]
users = []
```

Each tier includes the tiers below it. A tiered command needs its tier or a matching command grant, and a permission group can give either one. `/about` needs no tier during normal operation. Do not put `@everyone` in `[perms.admin]`: the bot refuses it. See [Slash commands](Slash-commands) for what each tier allows. Admins can also grant access through [permission groups](Slash-commands#permission-groups), with no change to this file.

## Restarts

> [!TIP]
> When `setup.sh` creates `config.toml`, it sets `allow` to the containers that you pick from the ones that run.

| Key | Type | Default | Description |
|---|---|---|---|
| `allow` | list of strings | `[]` | Container names that the `/docker` commands can restart, start, stop, or read stats from, as glob patterns, for example `["jellyfin", "immich-*"]`. The match is case-sensitive. An empty list turns the `/docker` commands off. |
| `[restarts.groups]` | table | `{}` | Named groups of container globs for `/docker restart-group`. |

A restart group is a name for a set of containers. `/docker restart-group` restarts all containers in the group.

```toml
[restarts]
allow = ["jellyfin*", "reader"]

[restarts.groups]
media = ["jellyfin*", "reader"]
```

Each group value is a list of one or more container globs. Every container that a group selects must also match `allow`. If any one does not match, the command restarts nothing. During the batch, the bot skips any container that no longer matches the confirmed selection or `allow`. If your access changes or a result audit post fails, it stops the rest of the batch.

## Tasks

The `[tasks]` table controls the Tasks section.

| Key | Type | Default | Description |
|---|---|---|---|
| `shown` | integer | `20` | The maximum number of upcoming tasks in the Tasks section. The minimum is `1`. |
| `ignore` | list of strings | `[]` | Task names to hide, as glob patterns, for example `["boot-fim", "backup-*"]`. A pattern matches the raw name or the display name. |
| `long_running_minutes` | number or `false` | `60` | A running task shows in yellow when it runs longer than this, or when its last run took longer. `0` or `false` turns this check off. |
| `heavy_kinds` | list of kinds | all four kinds | Kinds of task that always show in yellow while they run. Each kind can appear once. An empty list turns this check off. |
| `[tasks.rename]` | table | `{}` | Maps a raw task name to a display name. |

The yellow color does not add an alert. The kinds are these:

- `parity`: a parity check.
- `file_integrity`: the File Integrity plugin.
- `appdata_backup_plugin`: the Appdata Backup plugin.
- `appdata_backup_script`: a User Script that starts an appdata backup.

```toml
[tasks]
shown = 20
long_running_minutes = 60
heavy_kinds = ["parity", "file_integrity"]

[tasks.rename]
"backup-appdata.sh" = "Appdata backup"
```

The Tasks section needs the [Host helper](Host-helper). Without it, the section shows `needs the shazzzbot helper`. Watchtower schedules, read from the container command line, appear in the upcoming list without the helper.

For a running task with a recorded last run, the bot shows the duration of that run under the task. If the elapsed time is known too, the bot adds an ETA that it calculates from the two times. The ETA disappears when less than 1 second of the last run time is left. A paused array operation, or one that shows its own ETA, gets no second ETA. Because the bot times the Mover itself, a Mover ETA needs one complete run that the bot saw start and finish.

If `[events] enabled` is `true` and a task that `ignore` does not hide starts or finishes, the bot adds one line to the Events section, for example `Task started: Parity check` or `Task finished: Mover (ran about 12m)`. The change must appear in two readings that are at least 20 seconds apart. If the bot cannot read a source, it posts nothing for it.

## Services

> [!TIP]
> When `setup.sh` creates `config.toml`, it can add service checks from your answers.

The `[services]` table holds the service checks.

| Key | Type | Default | Description |
|---|---|---|---|
| `columns` | list of 3 strings | `["Local", "VPN", "Public"]` | The labels of the three stage columns in the Services table. No label can be empty. |
| `ignore` | list of strings | `[]` | Check names to skip, as glob patterns. The bot does not check or show a skipped service. |
| `public_host` | string | `""` | The public host name or IP address of the server. With it, the bot lists the published ports that the internet can open. It needs a relay. See [Relay](Service-checks#relay). |
| `[[services.checks]]` | array of tables | none | One block for each service check. |

Each `[[services.checks]]` block accepts these keys:

| Key | Type | Default | Description |
|---|---|---|---|
| `name` | string | none, required | The name in the Services table. |
| `container` | string | `""` | The Docker container name. Omit it for an external check. |
| `url` | string | `""` | The Local stage: an `http://` or `https://` URL. |
| `tcp` | string | `""` | The Local stage: a TCP target, `host:port` or `[IPv6]:port`. |
| `vpn_url` | string | `""` | The VPN stage: an `http://` or `https://` URL. |
| `vpn_tcp` | string | `""` | The VPN stage: a TCP target. |
| `public_url` | string | `""` | The Public stage: an `http://` or `https://` URL. A relay does the check when one is set. |
| `public_tcp` | string | `""` | The Public stage: a TCP target. A relay does the check when one is set. |
| `expect` | string | `""` | Text that the reply of the first HTTP stage that runs must contain. |
| `every` | integer | `60`, the global cycle | Seconds between checks of this service. Omit it to use the 60-second service cycle. The minimum is `1` with a container, and `60` without one. |
| `tls_name` | string | `""` | For local or VPN HTTPS checks: a certificate name to check, with normal CA verification. Set this or `tls_sha256`, not both. |
| `tls_sha256` | string | `""` | For local or VPN HTTPS checks: the 64 hexadecimal characters of the leaf certificate's SHA-256 digest. The pin replaces CA verification. |
| `token_env` | string | `""` | A `CHECK_*` variable that holds a Bearer key. The bot sends it only to local or VPN URLs that use a private, loopback, or Tailscale IP address, and never to the public stage. A keyed probe needs an HTTP 2xx reply to pass. |
| `allow_http` | Boolean | `false` | Lets a keyed check send its key over HTTP. It needs `token_env`. |

Each block needs a container, a URL, or a TCP target. Each stage takes one URL or one TCP target. The [Service checks](Service-checks) page explains the stages and the table values.

## UPS

> [!TIP]
> When `setup.sh` creates `config.toml`, it sets `target` from your answer.

| Key | Type | Default | Description |
|---|---|---|---|
| `target` | string | `""` | A UPS on a NUT server (Network UPS Tools), as `name@host` or `name@host:port`. Empty means no UPS. |

```toml
[ups]
target = "ups@192.0.2.20:3493"
```

The default port is `3493`. Put an IPv6 address in brackets, for example `ups@[2001:db8::1]`. The bot does not log in to NUT and only reads values.

The System section then has a UPS row with the charge, the remaining runtime, and the status. The row also has the load percent and the power in watts. The watts come from the NUT value `ups.realpower`. If that value is missing, the bot calculates the watts from the load and `ups.realpower.nominal`, and puts `~` before the number. The row is critical for `Low battery`, `Replace battery`, `Forced shutdown`, `Off`, and `Overloaded`. It is a warning for `On battery`, `Alarm`, `Bypass`, `Waiting for data`, an unknown status, or no data.

With the [Host helper](Host-helper) and its `ups_shutdown` action, the row also shows the shutdown setting of the Unraid NUT plugin, for example `(off at 20%)`.

The bot logs every change of the power state. If `[events] enabled` is `true`, it also adds one line to the Events section, for example `UPS: on battery -- 98%, 41m left, 23% load (120 W)`. The states are `on battery`, `on battery, low battery`, `forced shutdown started`, and `back on mains power`. A new state must appear in two readings in a row. At start, the bot adds no line for mains power.

## Netdata

> [!TIP]
> When `setup.sh` creates `config.toml`, it sets `url` to a Netdata agent that it finds on port `19999` or that you type.

| Key | Type | Default | Description |
|---|---|---|---|
| `url` | string | `""` | The URL of a Netdata agent, for example `"http://192.0.2.10:19999"`. Empty turns Netdata off. |
| `ignore` | list of strings | `[]` | Netdata alarms to leave out, as `"chart alarm"` glob patterns. The match is case-sensitive. |

Netdata is optional, but the detailed alerts need it. Without it, the alerts come only from the checks of the bot itself. To install it, see [Netdata](Installation#optional-netdata).

When `url` is set, the bot adds the raised Netdata alarms to its own alerts. If Netdata does not answer, the alert list shows `Netdata unreachable`.

To leave out an alarm, add a glob for its chart and alarm name to `ignore`. That is the text before the value in the alert:

```toml
[netdata]
url = "http://192.0.2.10:19999"
ignore = ["/var/lib/netdata disk_space_usage"]
```

## Jellyfin

> [!TIP]
> When `setup.sh` creates `.env` and `config.toml`, it sets `url` to a Jellyfin server that it finds or that you type. It puts the API key in `.env` as `JELLYFIN_KEY`.

| Key | Type | Default | Description |
|---|---|---|---|
| `url` | string | `""` | The URL of a Jellyfin server, `https://`, or `http://` with `allow_http`. Empty turns Jellyfin off. |
| `allow_http` | boolean | `false` | `true` lets the bot send the API key over plain `http://`. |

When `url` is set, the System section shows the number of active streams, by direct play, direct stream, and transcode. It needs `JELLYFIN_KEY` in `.env`, or the bot does not start. Get the key from the Jellyfin dashboard, under **API Keys**.

> [!IMPORTANT]
> A Jellyfin, Speedtest, or forge `url` that starts with `http://` stops the bot, unless its section sets `allow_http = true`. Over plain HTTP, the key travels without encryption. Set `allow_http` only on a private or encrypted network path, for example a Tailscale address.

## Speedtest

| Key | Type | Default | Description |
|---|---|---|---|
| `url` | string | `""` | The URL of a Speedtest Tracker server, `https://`, or `http://` with `allow_http`, without a login. Empty turns the row off. |
| `allow_http` | boolean | `false` | `true` lets the bot send the API token over plain `http://`. |
| `stale_hours` | integer | `12` | Hours with no new result before the row shows a warning, from `1` to `168`. |

With `url` set, the System section has a Speedtest row with the download speed, the upload speed, the ping, and the age of the latest result. The bot reads the result no more often than every 5 minutes. `SPEEDTEST_KEY` must be in `.env`, or the bot does not start. Create the token in Speedtest Tracker, under **API Tokens**, with the **Read Results** ability.

```toml
[speedtest]
url = "http://192.0.2.10:8180"
allow_http = true
stale_hours = 26
```

Make `stale_hours` longer than the time between two scheduled tests. See [Speedtest Tracker](Integrations#speedtest-tracker).

## Forges

> [!TIP]
> When `setup.sh` creates `.env` and `config.toml`, it can add forges from your answers and put their tokens in `.env`.

A forge section shows CI results, recent runs, jobs, server health, pushes, and open issues for repositories on Forgejo or GitHub. You can add at most three `[[forges]]` blocks, with at most ten repositories in each. The bot reads each configured forge at most once every 60 seconds. It never writes to a forge.

```toml
[[forges]]
type = "forgejo"
name = "Home Forge"
url = "https://forge.example.com"
token_env = "FORGEJO_TOKEN"
repos = ["owner/app", "owner/site"]
show = ["ci", "runs", "pushes", "issues"]
system_row = true
pinned = ["owner/site"]

[forges.filter]
ci = ["owner/app"]

[[forges]]
type = "github"
token_env = "GITHUB_TOKEN"
repos = ["owner/repository"]
```

| Key | Type | Default | Description |
|---|---|---|---|
| `type` | string | none, required | `"forgejo"` or `"github"`. |
| `url` | string | GitHub: `"https://api.github.com"` | The server URL, `https://`, or `http://` with `allow_http`, without `/api/v1`, a login, or a query. Forgejo has no default, so a Forgejo block needs it. |
| `allow_http` | boolean | `false` | `true` lets the bot send the token over plain `http://`. |
| `token_env` | string | none, required | The name of the environment variable that holds the API token. Put the token in `.env`. If the variable is not set, the bot does not start. |
| `repos` | list of strings | none, required | One to ten repositories, as `owner/name`, each once. |
| `show` | list of strings | all tables of the type | The tables to show, each once. See the next list. |
| `name` | string | `"Forgejo"` or `"GitHub"` | The section title, 1 to 64 printable characters. Do not put a private host address here. |
| `system_row` | boolean | `false` | `true` adds a short summary row to the System section. Only one forge can set it. |
| `latest` | integer | `5` | The maximum number of runs, jobs, and commits in the `runs`, `jobs`, and combined `pushes` tables, from `1` to `5`. The `jobs` table shows at most 3 jobs, even when `latest` is higher. A table can add a status row or a row that counts the items it left out. |
| `pinned` | list of strings | `[]` | Repositories from `repos` that the `ci`, `issues`, and `pushes` tables show first. The `runs` table ignores it. |
| `pushes` | string | `"per_repo"` | The layout of the `pushes` table. `"per_repo"` shows one table for each repository. `"combined"` shows the newest pushes of all repositories in one table. Text mode always uses `"combined"`. |
| `[forges.filter]` | table | `{}` | Limits a table to some of the repositories. Each key is a table in `show`: `ci`, `runs`, `jobs`, `pushes`, or `issues`. Each value is a list of one or more repositories from `repos`. A table that the filter does not name uses all repositories. |

The `show` tables are these:

- `ci`: the latest CI result of each repository.
- `runs`: the recent CI runs, with the result and the duration.
- `pushes`: the three latest commits of each repository, or with `pushes = "combined"`, the `latest` newest commits of all repositories.
- `issues`: the number of open issues and pull requests.
- `jobs`: Forgejo only. The jobs that run and the runs that wait. A job that runs for more than 2 hours, or a run that waits for more than 30 minutes, is a warning.
- `vitals`: Forgejo only. The health of the server (`up`, `degraded`, or `down`), its version, and its response time. A server that is down or does not answer is critical.

GitHub can give an expiry date for the token. Starting 14 days before that date, the section shows a `Token` row, for example `expires Dec 1, 2026`. After the date, the row says `expired`. The row is a warning and is also in the alert list.

## Helper

> [!TIP]
> When `setup.sh` creates `config.toml` with the host helper, it sets this table. When it installs the helper, it also puts the helper key in `.env`.

The `[helper]` table connects the bot to the [Host helper](Host-helper). Omit the table to run without the helper.

| Key | Type | Default | Description |
|---|---|---|---|
| `socket` | string | none, required | The absolute path of the helper socket inside the bot container, at most 107 bytes. Compose mounts the helper socket directory at `/run/shazzzbot-helper`. |
| `key_env` | string | none, required | The name of the environment variable that holds the helper key. The key must be 32 or more letters, digits, `_`, or `-`. If the variable is not set or the key is not valid, the bot does not start. |

```toml
[helper]
socket = "/run/shazzzbot-helper/helper.sock"
key_env = "SHAZZZBOT_HELPER_KEY"
```

## Node update commands

`/update` shows the version of each node, and the update command that you set here for that node. A node is the bot, a relay, or the host helper. For an unknown version, the reply says `unavailable`. With no helper command set, `/update` prints the verified release installer command. For a bot or relay with no command here, the reply says `Update command not configured (node_updates).` The bot only prints a command and never runs it. Run each command on the node that it updates.

```toml
[node_updates.bot]
hostname = "server.example.com"
command = 'd=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh upgrade'

[node_updates.helper]
hostname = "server.example.com"
command = 'd=$(mktemp -d) && cd "$d" && curl -fsSLO https://github.com/mrchrisneal/shazzzbot/releases/latest/download/shazzzbot.sh && bash shazzzbot.sh upgrade --helper'
```

The name of the table is `bot`, `helper`, or the exact URL from a relay pairing line, in quotes. Use the URL only, with no key or fingerprint. These keys are valid in each table:

| Key | Type | Default | Description |
|---|---|---|---|
| `hostname` | string | none, required | The host name or IP address of the node. Up to 253 characters. It starts with a letter or digit, and can also contain `_`, `.`, `:`, or `-`. |
| `run_on` | string | the `hostname` | The host where you run the command, with the same rules as `hostname`. |
| `command` | string | none, required | One line of ASCII text, 1 to 1000 characters, with no code fences. |

## Preview

The `[preview]` table starts a web page in the bot container. The page shows the panel from the live data of the bot, and has the settings editor of the preview site. It needs a login. Omit the table, or set `enabled = false`, to turn the page off.

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | boolean | `false` | `true` starts the page. |
| `bind` | string | `"0.0.0.0"` | The IP address in the container that the page listens on. |
| `port` | integer | `8780` | The port that the page listens on, from `1024` to `65535`. |
| `user` | string | `""` | The login name: letters, digits, `_`, `.`, or `-`, at most 64 characters. |
| `password_hash` | string | `""` | The hash of the login password. |

Set `user` and `password_hash` together, or neither. To make the hash, run `docker compose exec shazzzbot python -m shazzzbot.preview hash` in the folder that holds `compose.yaml`, then type a password of 12 or more characters. The password does not show as you type. With neither key, the bot makes a login. It then logs the user name and the path of a file in the data volume that holds the password.

`compose.yaml` publishes no port for the page. To reach it, add a `ports` entry to the `shazzzbot` service, on one host address only.

The editor can save the display settings to `config.toml`: `timezone`, `green_ok`, `order`, `[system]`, `[render]`, `[thresholds]`, `[tasks]`, and `[services]` `columns`. Because Compose mounts `config.toml` read-only, a save fails with `config.toml is read-only to the bot`. To change these settings without writing to `config.toml`, use [`/config`](Slash-commands#display-settings).

## Environment variables

The bot reads secrets only from the environment, that is from `.env`. A secret in `config.toml` stops the bot with an `unknown setting` error.

| Variable | Description |
|---|---|
| `DISCORD_TOKEN` | Required. The bot token. |
| `JELLYFIN_KEY` | The Jellyfin API key. Needed when `[jellyfin]` `url` is set. |
| `SPEEDTEST_KEY` | The Speedtest Tracker API token, with the **Read Results** ability. Needed when `[speedtest]` `url` is set. |
| `SPEEDTEST_RUN_KEY` | Optional. A second Speedtest Tracker token with only the `speedtests:run` ability. `/speedtest run` uses it instead of `SPEEDTEST_KEY`. |
| `RELAY` | Secret pairing line: `https://address:8443,key,fingerprint`. The URL must use HTTPS, with a valid host and an explicit port from 1 to 65535. No userinfo, path, query, fragment, or spaces. The key has at least 32 letters, digits, `_`, or `-`; the fingerprint has 64 hex digits. Add `RELAY_2`, `RELAY_3`, and so on for more relays, with no leading zeros. See [Relay](Service-checks#relay). |
| `SHAZZZBOT_HELPER_KEY` | The host helper key. The `[helper]` table names this variable in `key_env`. |
| the `token_env` of each forge | The API token of that forge. |
| `SHAZZZBOT_CONFIG` | The path of `config.toml` in the container. The default is `/config/config.toml`. |
| `SHAZZZBOT_ROLE` | `bot` or `relay`. The default is `bot`. |

`compose.yaml` also reads these variables from `.env` or from the shell:

| Variable | Default | Description |
|---|---|---|
| `SHAZZZBOT_INSTALL_ID` | none, required | The install id that `setup.sh` writes. Compose labels the containers and the network with it. |
| `HELPER_SOCKET_DIR` | none, required | The host directory of the helper socket. The bot mounts it read-only at `/run/shazzzbot-helper`. Docker makes the directory when it does not exist. `.env.example` sets `/tmp/shazzzbot-helper/socket`. |
| `HELPER_GID` | `10001` | A group id that the bot container joins. It must agree with `socket_gid` in the helper configuration. |
| `EMHTTP_DIR` | `/var/local/emhttp` | The Unraid array, disk, and SMART state on the host. |
| `SHAZZZBOT_DOCKER_SOCK` | `/var/run/docker.sock` | The Docker socket that the `docker-proxy` container mounts. |
| `DOCKER_GID` | none | Required when Compose runs the Docker proxy. Setup sets it to the group ID of the Docker socket. |
| `NOTIFY_DIR` | `/tmp/notifications` | The Unraid notifications directory on the host. Setup mounts it read-only if the path passes its checks. |
