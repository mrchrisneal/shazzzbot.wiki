# Service checks

A service check tells you which level of a service is down. Add one `[[services.checks]]` block to `config.toml` for each service:

```toml
[[services.checks]]
name = "Jellyfin"
container = "jellyfin"
url = "http://192.0.2.10:8096/health"
expect = "Healthy"
vpn_url = "http://server.tailnet.example:8096/health"
public_url = "https://jellyfin.example.com"

[[services.checks]]
name = "SSH"
tcp = "192.0.2.10:22"
public_tcp = "home.example.com:22"
every = 300
```

| Field | Description |
|---|---|
| `name` | Required. The name in the Services table. |
| `container` | The Docker container name. The check needs `[host] docker_proxy`. |
| `url` or `tcp` | The Local stage: a local `http://` or `https://` URL, or a TCP target. |
| `vpn_url` or `vpn_tcp` | The VPN stage, for an address on your VPN, for example Tailscale or WireGuard. |
| `public_url` or `public_tcp` | The Public stage: the public URL through your reverse proxy, or a public TCP target. |
| `expect` | The reply of the first HTTP stage that runs must contain this text. |
| `every` | Seconds between checks of this service. Without it, the service uses the 60-second cycle. The minimum is 1 for a service with a container, and 60 for a service without one. |

Each block needs a `name` and at least one container, URL, or TCP target. Each stage takes either a URL or a TCP target. A TCP target is `host:port`, or `[address]:port` for an IPv6 address.

By default, Local and VPN HTTPS use normal certificate verification. Set `tls_name` to check a different certificate name, or `tls_sha256` to pin the leaf certificate. To send a key, set `token_env` to a `CHECK_*` variable. The bot sends the key only to a Local or VPN URL with a private, loopback, or Tailscale IP address. Over HTTP, a key also needs `allow_http = true`. See [Configuration](Configuration#services).

Because Local and VPN checks run from the bot container, `localhost` is the bot container itself. Use the IP address of the server, or a host name that resolves inside the container. The configured relays run Public checks. Without a configured relay, the bot runs Public checks from its container.

To skip a service and keep its block, add its name to `[services] ignore` (see [Configuration](Configuration#services)).

## Stages

Each service cycle starts no sooner than 60 seconds after the previous cycle started, and not before that cycle finishes. A cycle runs the checks that are due. It does the stages of a service in this order:

1. **Container**: the container must exist, run, and not report `unhealthy`.
2. **Local**: the bot sends a GET request to `url`, or opens a connection to `tcp`.
3. **VPN**: the same, for `vpn_url` or `vpn_tcp`.
4. **Public**: the same, for `public_url` or `public_tcp`.

The bot skips a stage that has no target. After a failed stage, the bot runs no later stages. So the first failure names the level that is down. `expect` applies to the first HTTP stage that runs.

A URL stage without a key can pass on a `1xx`, `2xx`, `3xx`, `401`, or `403` status, because any of these replies shows that an HTTP server answered. The bot does not follow redirects. If `expect` applies, the bot also checks the reply body, except when Cloudflare returns a bot challenge. A check with a key needs a `2xx` reply, and a Cloudflare challenge makes it fail. The timeout is 8 seconds, and the connection timeout is 4 seconds. A TCP stage passes when the connection opens, and it times out after 4 seconds.

## The table

The table has these columns: **Service**, **Status**, then one column for each stage. `[services] columns` sets the labels of the stage columns. The default labels are **Local**, **VPN**, and **Public**.

Services with a container appear in the Services table. Services with no container appear in a second table, under the heading External Checks. The text mode leaves out a stage column when no service uses that stage. It also leaves out columns that do not fit a phone screen.

The **Status** column shows the container stage:

| Value | Meaning |
|---|---|
| `ok` | The container runs. For a service with no container, all stages passed or only had warnings. |
| `starting` | The container health check did not finish yet. Warning. |
| `unhealthy` | The container health check failed. Critical. |
| `missing` | No container has that name. Critical. |
| a state, for example `exited (1)` | The container does not run. The number is the exit code. Critical. |
| `error` | A service with no container failed a critical stage. |

The stage columns show these values:

| Value | Meaning |
|---|---|
| a time, for example `42ms` | The stage passed in that time. |
| `CF wall` | Cloudflare answered with a bot challenge. A stage with no key passes, but the bot cannot see your server behind Cloudflare. |
| `-` | An earlier stage failed, so this stage did not run. |
| `N/A` | No target is set for this stage. |
| `no relay` | Public column only. The bot could not do the check, because no relay gave a usable result. Warning. |
| `no key` | The `token_env` variable of the check has no value. |
| `timeout` | No reply in time. |
| `DNS` | The host name did not resolve. |
| `TLS` | The HTTPS connection failed, for example because of a bad certificate. |
| `refused` | The server refused the connection. The result does not say why. |
| `no route` | The bot could not connect to the host. |
| `bad reply` | The reply was not valid HTTP. |
| `HTTP 502` | The server answered with that error status. |
| `down` | The reply did not contain the `expect` text, so the service reports that it is down. The bot reads the first 64 KiB of the reply only. A 1.0 relay shows `bad body` for the same result. |
| `not allowed` | Relay only. The host is not on `RELAY_ALLOW`. |
| `not public` | Relay only. The host resolves to an address that is not a public internet address. |
| `closed` | Relay only. The TCP connection failed. |

A failed container stage is critical. A failed URL or TCP stage is a warning if an earlier URL or TCP stage passed, and critical if none did. A healthy container lets the check continue, but only a passed URL or TCP stage can turn a later URL or TCP failure into a warning. `no relay` is a warning when no relay gives a usable result. If the check completes and a passed stage took more than 1500 ms, the bot reports `slow`. If a stage fails, the alert names that failure. Each problem also shows in the alert list, for example `Jellyfin local refused`.

## Relay

A relay runs Public service checks from another machine. Put it outside the network of the
Unraid server, so that the checks use an external route. If there is no relay, the bot runs Public
checks itself. [Installation](Installation#relay-node) tells how to deploy a relay on a Linux machine with Docker.

### Direct access

The bot container must have a direct HTTPS route to the relay. The relay listens on TCP port `8443`,
and by default setup publishes that port on all IPv4 interfaces. Set `RELAY_BIND` in the `.env` of the
relay to publish it on one IPv4 address of the relay machine.

1. Let the firewall of the relay machine accept connections from the bot to TCP port `8443`.
2. If a router must forward connections from the bot, set it to forward TCP port `8443` to the relay.
3. For the `RELAY` URL in the `.env` of the bot, use the HTTPS host and the explicit port that the
   bot can reach. Write an IPv6 address in brackets. Leave out credentials, the path, the query, and the
   fragment.

If a reverse proxy ends the TLS connection, it presents its own certificate. The bot expects
the certificate of the relay.

### Relay over Tailscale

Use Tailscale for a private connection. With it, the relay needs no public port forward.

1. Join the Unraid server and the relay machine to the same tailnet. Allow the bot container to
   reach the Tailscale IPv4 address of the relay on TCP port `8443`.
2. Set `RELAY_BIND=<relay-tailscale-ip>` in the `.env` of the relay. Replace the placeholder with
   the Tailscale IPv4 address of the relay machine.
3. On the relay machine, as root, run `bash shazzzbot.sh install --role relay --action reinstall` to
   recreate the relay. If you used a custom install directory, pass the same `--dir`.
4. In the `RELAY` line in the `.env` of the bot, set the URL to `https://<relay-tailscale-ip>:8443`.
   Do not change the key and fingerprint that setup printed. Then recreate the bot container.

Setup can detect the Tailscale IPv4 address of the relay machine for the `RELAY` URL. Set
`RELAY_BIND` yourself to limit where Docker publishes the port. If a Compose reinstall fails and
setup rolls back, the rollback uses the previous recorded port bindings. Your edited `.env` can
still contain the new `RELAY_BIND`.

> [!WARNING]
> Keep the route from the relay to public targets outside the network of the Unraid server.
> If the relay uses a Tailscale exit node in that network, a Public check can pass even when
> visitors from the internet cannot connect.

> [!NOTE]
> Until the Tailscale address exists, Docker cannot start a container that is bound to it.
> If the relay fails to start, start it after Tailscale assigns the address.

### Pairing and authentication

After a successful deployment, setup prints a line in this format:

```text
RELAY=https://relay.example.com:8443,<key>,<fingerprint>
```

Copy the full line into the `.env` of the bot. When setup prints an address placeholder, replace it
with the host name or IP address that the bot can reach. Keep the key and the fingerprint as they are.
Recreate the bot container after you save the file.

> [!NOTE]
> A complete, valid set of the three older variables, `RELAY_URL`, `RELAY_KEY`, and
> `RELAY_FINGERPRINT`, still works. Each relay must use only one pairing format. If you change to the
> single `RELAY` line, remove the three old variables of that relay.

The relay requires TLS 1.3 or later. The bot pins the relay certificate. Before the bot sends the API
key, it checks that the SHA-256 fingerprint of the certificate matches the 64 hex digits in the pairing
line. A mismatch stops the connection. The relay gets the key from the HTTPS
`Authorization: Bearer` header. Ping and probe requests use protocol `1` and carry the software
version. The bot rejects redirects, protocol mismatches, and invalid replies.

The relay makes its key and a self-signed certificate the first time it starts. It keeps them in its
selected data store as `api.key`, `cert.pem`, and `key.pem`. When setup replaces the relay, it copies
these files and checks them before the trial starts. A run that keeps the current deployment
can skip the copy. Keep the data directory when you recreate the container. If the certificate or API key changes, use the pairing line from the
new deployment.

> [!IMPORTANT]
> The pairing line contains an API key, so keep it out of logs, screenshots, and shared files. After
> each successful deployment, setup prints the line, even when it reuses the key. A run that changes
> nothing can leave the line out. The fingerprint and data directory are in the relay log.

To add relays, put `RELAY_2`, `RELAY_3`, and so on in the `.env` of the bot. Do not use leading
zeros. A Public stage passes if one or more relays complete the check successfully.

### Relay settings

Put these variables in the `.env` of the relay. Recreate the relay container after each change to the file.

| Variable | Use |
|---|---|
| `RELAY_ALLOW` | Required. A list of the host names or IP addresses that the relay can check. Use spaces or commas between entries. |
| `RELAY_BIND` | Host IPv4 address for TCP `8443`. Default `0.0.0.0` publishes on all IPv4 interfaces. |
| `RELAY_KEYS` | Additional API keys for the relay to accept, separated by spaces. A key must have at least 32 letters, digits, `_`, or `-`. Run `openssl rand -hex 16` to make one. |
| `LOG_LEVEL` | `debug`, `info`, `warning`, or `error`. Default `info`. The relay has no time limit for `debug`. |

The relay accepts each target on `RELAY_ALLOW`, and each subdomain of a name on that list. Each
address that a target resolves to must pass the Python global-address check. That check does not
exclude all multicast addresses.

If one source address sends three wrong keys within five minutes, the relay blocks that address for 24 hours.
A source address that already used a valid key has a limit of 20 wrong keys in five minutes.
When there are 30 wrong keys within five minutes, the relay starts a one-hour lockdown. In the
lockdown, only source addresses that authenticated before can try to authenticate, and blocked
addresses stay blocked. These blocks end when the relay restarts.

The relay status is in the System section. If you set a relay and `[services] public_host`, the bot
can also show which published ports at `public_host` a relay can open. The public host must
match `RELAY_ALLOW`.
See [Configuration](Configuration#services).
