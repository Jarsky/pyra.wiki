# Common Problems and Fixes

## Bot does not connect to IRC

Check:

- server host and port
- SSL settings
- network/firewall rules

Try:

- verify DNS resolution from host
- test outbound connection to server port
- check bot logs for auth or TLS errors

## Web UI login fails for owner

Owner credentials are:

- username: core.owner
- password: partyline.password

If still failing:

- confirm values in active runtime config
- ensure secret key exists and service restarted

## Admin cannot log in to Web UI

Checklist:

- user has admin-capable flags
- user has password hash set

Fix:

```text
!setpass SomeNick NewStrongPassword123
```

or have user rotate with:

```text
!passwd MyNewStrongPassword123
```

## adduser worked but user did not receive DM credentials

Possible causes:

- user was offline
- IRC network blocks or delays private messages
- mismatched hostmask/nick record prevented automatic password setup

Fix:

- run !setpass manually as owner
- ask user to confirm exact nick and hostmask

## Plugin does not load

Check:

- file name and syntax
- decorator names
- missing third-party dependencies

Use:

```text
!reload pluginname
```

and inspect logs for traceback.

## CTCP behavior confusion

Pyra core includes ctcp plugin behavior for common CTCP replies and DCC policy messages.

Check vars:

```yaml
plugins:
  vars:
    ctcp:
      enabled: true
      allow_dcc: false
```

## Docker restart loop

Check:

- environment values in compose env file
- database availability and credentials
- config parsing errors in data/config.yaml

## Quick Diagnostic Bundle

Collect:

- docker compose logs for pyra and database
- current runtime config without secrets
- commands attempted and exact error output
