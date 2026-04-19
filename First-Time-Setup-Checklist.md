# First-Time Setup Checklist

Use this checklist when bringing up a new bot instance.

## Required

- [ ] Set owner nick in core.owner
- [ ] Set strong partyline.password
- [ ] Configure at least one IRC server
- [ ] Configure channels.autojoin
- [ ] Set command prefix if you do not want !

## Recommended

- [ ] Keep partyline host on 127.0.0.1
- [ ] Reverse proxy Web UI with TLS
- [ ] Use PostgreSQL for multi-user/long-running deployments
- [ ] Set backup strategy for data directory
- [ ] Set log rotation and retention policy

## Plugin and Permissions

- [ ] Confirm core plugins are loaded
- [ ] Add admins with scoped flags
- [ ] Test owner-only command access
- [ ] Test admin self password rotation with !passwd

## Validation Commands

```bash
python -m ruff check pybot/
python -m mypy pybot/ --ignore-missing-imports
python -m pytest tests/ -q
```

## Smoke Test Commands

Run these in IRC:

```text
!help
!plugins
!reload help
```

![Plugins list with core and extra labels](https://raw.githubusercontent.com/Jarsky/pyra/main/assets/screenshots/PluginsPage.png)
