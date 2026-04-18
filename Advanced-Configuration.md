# Advanced Configuration

This guide is for operators who need tighter control over behavior.

## Multi-Server Strategy

Configure multiple servers with priority values:

```yaml
servers:
  - host: "irc1.example.net"
    port: 6697
    ssl: true
    priority: 1
  - host: "irc2.example.net"
    port: 6697
    ssl: true
    priority: 2
```

## Plugin Runtime Variables

Use plugins.vars to hold plugin-specific values and secrets.

```yaml
plugins:
  vars:
    ctcp:
      enabled: true
      version_reply: "Pyra IRC Bot"
      allow_dcc: false
```

## Disable Selected Plugins

```yaml
plugins:
  disabled:
    - search
```

## Channel Overrides

```yaml
channels:
  channel_config:
    "#ops":
      antispam: true
      greet: false
```

## Logging and Diagnostics

- Set core.log_level to DEBUG during investigations
- Revert to INFO after diagnosis
- Track logs for recurring command or permission failures

## Change Management Tips

- Back up config before major edits
- Change one section at a time
- Validate by reloading bot and running smoke checks
