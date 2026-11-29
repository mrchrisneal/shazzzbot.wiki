# Slash commands

Commands work in the configured Discord server. When `commands_channel_id` is set, use that
channel. If it is not set, use an output channel. In any other channel of the server, the bot sends
a private reply that tells you where to go.

Replies to commands are private. `/blowup` posts its pings in the channel. When it can, `/chartgen`
sends charts by direct message. `/parity start` and `/parity resume` can post a progress log in the
channel. Audit posts go to the audit channel.

## Command reference

Options in angle brackets are required, and options in square brackets are optional. The tier column
shows the tier of the command. A grant in a permission group can also give access to one command.

**Confirm** means that the bot shows a confirm button before the action. **Audit** means that the
command posts to the audit channel. `/chartgen` tries to make an audit post, but it can deliver the
chart without one. `/docker stats` checks that the bot can find the configured audit channel in the
server.

| Command | Tier | Confirm | Audit | Use and defaults |
|---|---|---|---|---|
| `/about` | None | No | No | Show the bot version, the AGPL-3.0-or-later license, and the source link. |
| `/status` | view | No | No | Show the first output in a private reply. |
| `/ping` | view | No | No | Show the Discord gateway latency in milliseconds. If unavailable, the bot replies `Gateway latency: not measured yet.` |
| `/botstats` | view | No | No | Show uptime, the command count since start, the five most used command names, gateway latency, and collector status. |
| `/schedule` | view | No | No | List up to 50 task runs over the next seven days. Needs task data from the host helper that is at most five minutes old. |
| `/services` | view | No | No | Show the latest state of each configured service and its public or VPN links. Reads existing results without a new probe. |
| `/ratelimits` | view | No | No | Show the Discord rate budget and up to 10 recent rate limits. |
| `/chartgen <series1> [series2] [series3] [series4] [span] [mode]` | view | No | Attempt | Send history charts. Extra series default to none, `span` to the current chart window, and `mode` to `image`. Other modes are `rich` and `text`. |
| `/panel refresh` | operate | No | No | Request an update of all outputs. Images still follow the upload budget. |
| `/charts window <span>` | operate | No | Yes | Set the chart window. Give a span from `5m` to `7d`. The bot limits it to retained history. |
| `/blowup [reason]` | operate | No | Yes | Ping `blowup_user_id` up to five times in the current channel. The reason defaults to empty. |
| `/docker restart <container>` | operate | Yes | Yes | Restart one container. |
| `/docker restart-stack <stack>` | operate | Yes | Yes | Restart the containers in a Compose project. |
| `/docker restart-group <group>` | operate | Yes | Yes | Restart the containers that match a group in `[restarts.groups]`. |
| `/docker start <container>` | operate | No | Yes | Start one stopped container by exact name. Needs a Docker proxy, a match in `[restarts] allow`, and a successful audit post. |
| `/docker stop <container>` | operate | Yes | Yes | Stop a container by exact name. Needs a Docker proxy, a match in `[restarts] allow`, and a successful audit post. The container must run outside the bot's Compose project. |
| `/docker stats <container>` | operate | No | No | Show one set of CPU, memory, network, disk I/O, and process stats. Give an exact name that matches `[restarts] allow`. Needs a Docker proxy, a running container, and an audit channel. |
| `/speedtest run` | operate | No | Yes | Ask Speedtest Tracker to queue one test. |
| `/net hosts` | operate | No | No | Show the saved list of up to 25 hosts. |
| `/net ping <host>` | operate | No | No | Send four ICMP echo requests to a host name or IP address. |
| `/net ping-all` | operate | No | No | Ping the saved hosts. Needs at least one host. Runs up to five checks at once, with a 30-second limit. |
| `/net port <host> <port>` | operate | No | No | Try a TCP connection to port 1 to 65535 on a host name or IP address. Allow up to three seconds for the connection. Send no data. |
| `/net dns <name> [type] [server]` | operate | No | No | Look up a host name. Set `type` to `A`, `AAAA`, or `both` (default). Omit `server` to use the system resolver. Give an IP address to select a DNS server. Show up to 20 records. |
| `/net trace <host>` | operate | No | No | Trace the route to a host name or IP address with UDP probes. Stop after at most 20 hops or 25 seconds. |
| `/update` | admin | No | Yes | Check node versions and show update commands. |
| `/doctor` | admin | No | No | Check Discord permissions and show host data source status. |
| `/maintenance on <reason> [hours]` | admin | No | Yes | Limit commands to admins. Give a nonempty reason of up to 100 characters and 0 to 168 hours. Default `0` keeps the mode on until an admin turns it off. |
| `/maintenance off` | admin | No | Yes | Turn maintenance mode off. If the mode is already off, the bot gives a private reply and makes no audit post. |
| `/net add <host>` | admin | No | Yes | Add a host name or IP address. The 25-entry list rejects duplicates. A name that does not resolve can still be saved with a warning. |
| `/net remove <host>` | admin | No | Yes | Remove an entry from the saved list. The host option offers matches from that list. |
| `/parity start [correct]` | admin | Yes | Yes | Start a parity check on an idle array. Set Boolean `correct` to `true` to write corrections. The default is `false`. |
| `/parity pause` | admin | Yes | Yes | Pause an active parity check that is not already paused. |
| `/parity resume` | admin | Yes | Yes | Resume a paused parity check. |
| `/parity cancel` | admin | Yes | Yes | Cancel the current parity check. |
| `/vm start <name>` | admin | Yes | Yes | Start one VM. |
| `/vm shutdown <name>` | admin | Yes | Yes | Request a shutdown inside one VM. |
| `/vm restart <name>` | admin | Yes | Yes | Request a restart of one VM. |
| `/vm pause <name>` | admin | Yes | Yes | Pause one VM. |
| `/vm resume <name>` | admin | Yes | Yes | Resume one paused VM. |
| `/vm force-stop <name>` | admin | Yes | Yes | Cut power to one VM. |
| `/perms group create <name> [tier]` | admin | Yes | Yes | Create a group. `tier` defaults to `none`. Other choices are `view`, `operate`, and `admin`. |
| `/perms group edit <name> <tier>` | admin | Yes | Yes | Set the group tier to `none`, `view`, `operate`, or `admin`. |
| `/perms group delete <name>` | admin | Yes | Yes | Delete a group. |
| `/perms add <group> <member>` | admin | Yes | Yes | Add a user or role to a group. |
| `/perms remove <group> <member>` | admin | Yes | Yes | Remove a user or role from a group. |
| `/perms grant <group> <command> [option] [value]` | admin | Yes | Yes | Grant a command to a group. Omit both optional fields to grant all values, or give both for one exact value. |
| `/perms revoke <group> <command> [option] [value]` | admin | Yes | Yes | Remove a grant. Omit both optional fields to remove the command-wide grant, or give both for one exact value. |
| `/perms show [group]` | admin | No | No | Show one group. Omit `group` to list all groups. |
| `/config show [key]` | admin | No | No | Show the value and source of a display setting. Omit `key` to show all editable settings. |
| `/config set <key> <value>` | admin | Yes | Yes | Set one display override. Enter the value in TOML format. |
| `/config reset <key>` | admin | Yes | Yes | Remove one display override and use the file value. |

When an account reaches `burst_commands` within `burst_seconds`, the bot can flag it in the audit
channel. The defaults are 10 commands and 60 seconds. To turn this check off, set `burst_commands`
to `0`. See [Command bursts](Configuration#command-bursts).

## Permission tiers

There are three tiers: `view`, `operate`, and `admin`. Each tier includes the tiers below it, so a
user with `operate` can also use `/status`. `/about` needs no tier during normal operation.

> [!IMPORTANT]
> By default, Shazzzbot denies access to tiered commands. Even a Discord server owner or
> administrator needs a Shazzzbot tier or a command grant. See [Permissions](Configuration#permissions).

## Permission groups

With `/perms`, you can give users or roles a tier, single command grants, or both. A group with tier
`none` gives access only through its grants. The bot stores groups in `perms.json` next to `state_file`.

Type the command name without the slash, for example `docker restart`. To limit a grant, give the
option name and its exact value, for example `container` and `plex`. Grants work with text,
integer, and Boolean options. An exact grant value can be up to 128 characters long. You cannot
grant `/about` or any `/perms` command.

You can make up to 20 groups, each with up to 25 users, 25 roles, and 50 grants. A group name has
1 to 32 characters. It starts with a lowercase letter or digit, and it can also contain `-` or `_`.

Only a root admin can create, change, or delete a group with tier `admin` or a grant for an admin
command. That includes adding members to an admin group or removing them. A root admin
is a user or role in `[perms.admin]` in `config.toml`. `@everyone` cannot be in a permission group.
Before the bot saves a change, the change needs confirmation and a successful audit post.

When the bot cannot read `perms.json`, only the permissions from `config.toml` apply. To use the
permission groups again, fix or delete the file in the data folder, and then restart the bot.

## Display settings

`/config` changes the display settings that the preview editor can change. To find them, use key
autocomplete or `/config show`. [Configuration](Configuration) explains what each one does.

The value is TOML. Put text in quotes and lists in square brackets. For example:

```text
/config set system.title "Tower"
/config set thresholds.temp [70, 90]
/config set tasks.ignore ["backup", "mover"]
```

The confirm prompt shows the old value and the new value. Before it saves the override, the bot
checks the value and posts the requested change to the audit channel. The change applies to the
next output updates. Overrides are kept in `config-overrides.json` next to `state_file`.

> [!NOTE]
> The preview editor shows the values in `config.toml`. To see the values that the bot uses, run
> `/config show`. To remove an override, run `/config reset`.

If the bot cannot read the override file at startup, it uses `config.toml`. Until you fix or delete
the override file and restart the bot, it refuses changes from `/config`. `/config show` reports
load errors, and gives the number of stored settings that you can no longer edit.

## Doctor

`/doctor` compares the Discord permissions with the bot settings, and does not change any setting.
It checks these items:

- Bot permissions in the output, commands, and audit channels.
- App and command rules in **Server Settings > Integrations > Shazzzbot**.
- Roles in tiers and groups that Discord can block.
- Configured role and user IDs that possibly no longer exist. Each run checks no more than 25 user IDs.

The report also shows the host data source.

When the bot cannot finish a check, the check is listed under **Unchecked**. The automatic check at
startup skips user IDs, and posts the report to the audit channel when it finds a problem or a
warning.

## Maintenance mode

In maintenance mode, only admins can use commands, `/about` included. The bot posts the change to
the audit channel before it saves it. If the post fails, the mode does not change.

The mode is saved in `state_file`. If the saved record is invalid, the bot keeps maintenance mode on.

To clear it, use `/maintenance off`. Neither maintenance command needs the host helper.
Before an action that can change the host, the bot checks access again. During a restart batch,
maintenance mode can stop the restarts that have not started yet. When a timed mode ends, the bot
queues an audit notice.

## /status

`/status` uses the first `[[outputs]]` block. If the upload budget does not allow an image upload,
it uses embeds. When some sections are over the reply limits, the reply names the sections that it
leaves out.

## /blowup

The bot tries to send five pings, two seconds apart. Each message mentions only the configured
`blowup_user_id`, and shows who sent it and why. The bot limits the reason to 200 characters.

First, the bot audits the request. The first successful ping starts a 10-minute wait for all users.
Only one request can run at a time. If the sequence stops early, the reply gives the number of pings sent.
When `blowup_user_id` is `0`, the bot replies `Blowup is not configured.`

## /chartgen

Pick up to four series. To see the series that have data, enter `list`. Common series are `cpu`,
`ram`, `disk-read`, `disk-write`, `net-down`, and `net-up`. A host with more than one core also has
`core-1`, `core-2`, and other core series.

Give a span such as `45m` or `6h`. The range is `5m` to `7d`, and it cannot go past the retained
history. When Discord blocks direct messages, the bot tries a private reply. After a successful
delivery, that user waits 60 seconds. The bot renders one chart at a time, with no more than four
charts on their way. The bot refuses another request from you while it is still sending your last chart.

## /schedule

The reply lists the runs of the next seven days in time order. It shows up to 50 runs, or fewer when
the reply reaches the Discord length limit, and then the number of runs it left out. The list has cron
jobs, User Scripts schedules, and Watchtower schedules. It leaves out a job when its next two runs
are less than an hour apart.
The `ignore` and `rename` settings under [Tasks](Configuration#tasks) apply.

Set up the host helper and enable its `tasks` action. When the bot has no task data, or the data is
more than five minutes old, it replies `Scheduled tasks need the Shazzzbot helper.`

## /services

Add checks in `[[services.checks]]`. With an empty list, the bot replies `No services are configured.`
A check that has not run yet shows as `not checked yet`. Public and VPN links have the scheme, the
host, and the optional port. The reply leaves out the path, the query, and the fragment.
See [Service checks](Service-checks).

## /update

After a successful audit post, `/update` sends one private summary that covers all nodes. For each
node, it shows the current version, the latest public release when that is known, and the result of
the version check. It also shows the update command and the place to run it. For the helper, there is
a default verified installer command. A bot or relay without a configured command shows
`Update command not configured (node_updates).` The bot never runs these commands.

A long summary comes as an attachment. When the summary reaches its size limit, it gives the number of
node reports that it left out. The refresh can take at most 30 seconds, and the full command at most
60 seconds.

See [Node update commands](Configuration#node-update-commands).

## Restart flow

The Docker commands need `[host] docker_proxy`, containers that match `[restarts] allow`, and an
audit channel. See [Restarts](Configuration#restarts).

1. For `/docker restart`, the bot checks the settings and the container name.
2. Within 30 seconds, select **Confirm** or **Cancel**. Only the person who ran the command can do this.
3. After you confirm, the bot checks the current container list and posts the request to the audit
   channel. If either step fails, it stops.
4. After the audit post, the bot checks the container identity, your permissions, and the allowlist
   one more time. It then restarts the container and posts the result to the audit channel. Docker
   gives the container 20 seconds to stop, and then forces it to stop.

## Stack and group restarts

A stack picks containers by Compose project, and a group picks them by the patterns in
`[restarts.groups]`. When any selected container fails the allowlist check, the bot refuses the batch.

After the confirmation and the first audit post, the bot checks the current container list. It
restarts the eligible containers one at a time, and audits each result. If access changes or a
result audit fails, it stops the batch. The reply lists what restarted, what failed, and what the bot
did not try. The restart loop can take at most 12 minutes. A reply over 1900 characters comes with a
`restart-details.txt` file.

## Container start, stop, and stats

Before it acts, the bot checks the current container list. `/docker start` needs a stopped container.
`/docker stop` and `/docker stats` need a container that is up. Only `/docker stop` asks you to confirm.
Before it acts, the bot must post the start or stop request to the audit channel.

Autocomplete shows up to 25 eligible names of 100 characters or less. To select a longer name, type it in full.

`/docker stop` refuses the containers of the Compose project that the bot itself is in. If the bot
cannot identify its container and project, it refuses every stop request.

## Speedtest Tracker

To configure Speedtest Tracker, set `[speedtest] url` and `SPEEDTEST_KEY`. `/speedtest run` uses
`SPEEDTEST_RUN_KEY` when it is set, and `SPEEDTEST_KEY` when it is not. That token needs the
`speedtests:run` ability. Before the bot queues a test, it must post to the audit channel. See [Speedtest](Configuration#speedtest).

While the bot processes a request, or while its latest result shows a test in progress, it refuses
another request. After a successful queue request, a 10-minute wait starts.

## Network checks

Probes run from the bot container. A probe target is a host name or an IP address. `/net dns` needs
a host name, and it accepts an optional DNS server IP address. A host name can have up to 253
characters, plus an optional final dot. Probe targets and DNS servers cannot be link-local,
multicast, unspecified, or all-hosts broadcast addresses.

The ping, port, DNS, and trace commands share one probe slot, with a five-second wait between
probes. The saved list in `state_file` holds up to 25 hosts. Add and remove need a successful audit
post.

Ping needs ICMP socket access in the container. With a specific DNS server, `CNAME` records can also come back.

## Parity and VM actions

Configure `[helper]`, and enable `parity` for parity checks or `vm` for VM actions. See the
[host helper](Host-helper). The bot asks you to confirm, and it must post to the audit channel before
it acts.

Parity actions read Unraid host files. In 1.1.0, `[host] source` supports only `files`. The bot needs
an array state of `STARTED` that it can read. During a disk rebuild or another array operation, it
refuses to act. A start needs both Unraid resync counters at zero. Pause, resume, and cancel need an
active parity check.

After a successful start or resume, the bot can post a progress log. Each time progress reaches a new
five-percentage-point band, it adds a line. This goes on until the run ends or 48 hours pass.

Each VM action needs the exact name, from 1 to 128 characters. The name cannot start with a hyphen,
and it cannot contain a slash or a control character. `.` and `..` are not valid names. For each VM,
the bot runs one action at a time. The `[vms] allow` list filters the name suggestions.

> [!WARNING]
> `/vm force-stop` cuts the virtual power, and the VM can lose unsaved data. To ask the guest to shut
> down on its own, use `/vm shutdown`.
