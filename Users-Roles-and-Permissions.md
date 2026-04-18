# Users, Roles, and Permissions

Pyra uses Eggdrop-style flags.

## Common Flags

- n: owner
- a: admin
- o: operator
- v: voice

## Add a User

Owner command:

```text
!adduser nick!ident@host a
```

What happens:

- User is created with assigned flags
- Pyra generates a random password
- Pyra sends the user a private message with URL, username, and password

## Change Passwords

Owner sets password for any user:

```text
!setpass SomeNick ANewStrongPass123
```

Admin changes own password:

```text
!passwd MyNewStrongPass123
```

## Principle of Least Privilege

- Give admin only when needed
- Prefer narrower flags for routine helpers
- Audit user list monthly

## Common Permission Mistakes

- Adding by nick only instead of full hostmask
- Giving admin to temporary/trial users
- Forgetting to rotate credentials after handoff
