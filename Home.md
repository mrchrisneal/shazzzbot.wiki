# Shazzzbot

**Shazzzbot: because all the good names are taken.**

Shazzzbot is a Discord bot that runs in Docker on an Unraid server. It keeps a status message in one or more Discord channels, and it edits that message on a schedule. It has slash commands too. Each command other than `/about` needs a permission tier or a command grant.

## Pages

- [Installation](Installation): the quick start, the Discord bot, the setup questions, the relay node, and the uninstall.
- [Upgrade and recovery](Upgrade-and-recovery): upgrades, the actions on an install, unattended runs, and the recovery of an interrupted setup.
- [Manual install](Manual-install): a check of each download by hand, the file verification, the setup files, and an install without setup.
- [Configuration](Configuration): every setting in `config.toml`, the outputs, the thresholds, the permission tiers, and the environment variables.
- [Integrations](Integrations): the supported services, their settings, and the credentials that they use.
- [Slash commands](Slash-commands): each command, its permission tier, and the restart flow.
- [Service checks](Service-checks): the `[[services.checks]]` blocks, the check stages, the table values, and the relay.
- [Host helper](Host-helper): the optional root program that reads the scheduled tasks and the UPS shutdown setting and runs the `/parity` and `/vm` actions.
- [Security model](Security-model): what the bot can read, what it can change, and how it fails.
- [Troubleshooting](Troubleshooting): configuration errors, logs, and common symptoms.
