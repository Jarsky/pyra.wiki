# FAQ

## Is Pyra beginner friendly?

Yes. You can run it with Docker and manage most tasks in the Web UI.

## Do I need Python experience to use it?

Not for normal usage. You only need Python knowledge for plugin development.

## What is the difference between Web UI and Partyline?

- Web UI: browser-based admin panels
- Partyline: terminal-style live admin console

## How do I add another admin?

As owner:

```text
!adduser nick!ident@host a
```

Pyra sends credentials by private message.

## Can owners still manually set passwords?

Yes:

```text
!setpass nick NewPassword
```

## How does an admin change their own password?

```text
!passwd MyNewPassword
```

## Does Pyra support CTCP and DCC style responses?

Pyra includes CTCP handling for common requests and a DCC policy response. Direct DCC transport is not implemented.

## Where should custom plugins go?

Put custom plugins in plugins_extra.

## Where do I configure plugin API keys?

In config.yaml under plugins.vars.<plugin_name>.

## What should I do before asking for support?

Share:

- what you expected
- what happened
- logs and error output
- relevant config section with secrets removed
