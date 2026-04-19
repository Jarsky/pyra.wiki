# Quick Start for Non-Technical Users

This guide helps you get Pyra running with minimal technical setup.

## What You Need

- A machine where Docker is installed
- Access to your IRC server details
- 10 to 15 minutes

## Step 1: Download and Start

```bash
git clone https://github.com/Jarsky/pyra.git
cd pyra/docker
docker compose up -d
```

Pyra will generate a runtime config in data/config.yaml on first run.

## Step 2: Set Your Basic Settings

Edit data/config.yaml and set:

- core.nick
- core.owner
- servers host and port
- channels.autojoin
- partyline.password

Then restart:

```bash
docker compose restart pyra
```

## Step 3: Open Web UI

Go to:

- http://your-server-ip:8080/login

Default owner login:

- Username: value from core.owner
- Password: value from partyline.password

## Step 4: Confirm It Joined Channels

In Web UI:

- Open Dashboard
- Confirm connected server and joined channels

![Connected dashboard](https://raw.githubusercontent.com/Jarsky/pyra/main/assets/screenshots/WebUI.png)

## Step 5: Add Another Admin

From IRC, as owner:

```text
!adduser SomeNick someNick!ident@host a
```

Pyra will generate a password and private-message this user with:

- Login URL
- Username
- Password

Owner can still set a manual password:

```text
!setpass SomeNick NewStrongPasswordHere
```

## If Something Does Not Work

See [Common Problems and Fixes](Common-Problems-and-Fixes).
