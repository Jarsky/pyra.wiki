# Web UI Guide

The Web UI is the easiest way to manage Pyra day to day.

## Login

URL:

- http://host:8080/login

Owner bootstrap credentials:

- Username: core.owner
- Password: partyline.password

Additional admins:

- Use !adduser to create and auto-deliver credentials
- Use !setpass to manually set/override credentials

## Dashboard

Use Dashboard to quickly check:

- Uptime
- Server connectivity
- Channel presence
- Recent actions

[Screenshot placeholder: dashboard cards and recent activity]

## Channels

Use Channels page to:

- Join and part channels
- Update channel settings
- Apply moderation controls

## Users

Use Users page to:

- Add users and adjust flags
- Review access roles
- Remove stale accounts

## Plugins

Use Plugins page to:

- Load or unload plugin modules
- Reload changed plugins
- Upload plugin files
- Create skeleton plugin files

Plugin detail page supports:

- Config vars editing
- Script editing for extra plugins

[Screenshot placeholder: plugin detail with vars editor and script editor]

## Settings and Logs

- Settings page controls runtime config values
- Logs page helps diagnose behavior quickly

## Safe Operations Tips

- Avoid changing many settings at once
- Save and test in small steps
- Keep a backup of config before major changes
