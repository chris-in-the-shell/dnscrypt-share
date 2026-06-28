# Security Notes

This repository is designed to be safe to publish because it contains only a
sanitized example config and documentation.

## Safe To Share

- Public resolver names
- Public relay names
- General resolver policy
- Example cache settings
- Example source URLs for public resolver lists
- OS install notes

## Keep Private

Do not commit:

- Query logs
- NX logs
- Runtime logs
- Cache files downloaded at runtime
- Monitoring credentials
- Private forwarding rules
- Private cloaking rules
- Internal hostnames
- Internal IP ranges
- Router client assignment screenshots or exports
- VPN private keys or WireGuard configs

## Review Before Publishing Changes

Before committing changes, check for private local data:

```sh
git status --short
git diff --staged
```

If a file contains private domains, internal hostnames, local IP ranges, tokens,
credentials, or private keys, do not publish it.
