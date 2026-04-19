# Partyline Guide

Partyline is the live admin console for advanced bot control.

## Connect

```bash
telnet 127.0.0.1 3333
```

Or:

```bash
pybot-ctl console
```

## Login

- Owner uses core.owner and partyline.password
- Admins use their username and stored user password hash credentials

## Common Actions

- Run admin commands quickly
- Monitor events and bot responses
- Coordinate with other admins in real time

## Useful Commands

```text
!plugins
!reload <plugin>
!join #channel
!part #channel optional reason
!say #channel message text
```

## Security Tips

- Keep partyline bound to 127.0.0.1
- Use SSH tunnel if remote access is needed
- Rotate admin passwords regularly

![Partyline login and command output](https://raw.githubusercontent.com/Jarsky/pyra/main/assets/screenshots/PartyLIne.png)
