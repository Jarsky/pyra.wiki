# Security Hardening Guide

Use this checklist to reduce operational risk.

## Authentication

- Use strong owner and admin passwords
- Rotate passwords after team changes
- Prefer least privilege for all non-owner users

## Network Exposure

- Keep partyline host as 127.0.0.1
- Expose Web UI only behind TLS proxy
- Avoid public direct access to admin ports

## Secrets and Config

- Keep secrets in runtime config, not repository files
- Restrict file permissions on config and logs
- Backup config securely

## Plugin Security

- Treat uploaded plugin code as trusted code execution
- Review plugin source before loading
- Keep external API keys scoped and revocable

## Audit

- Review admin users monthly
- Remove stale users and flags
- Check logs for repeated failed login attempts

## Incident Response

If compromise is suspected:

1. Rotate owner and admin passwords
2. Disable non-essential plugins
3. Inspect recent config and plugin changes
4. Restore from known-good backup if required
