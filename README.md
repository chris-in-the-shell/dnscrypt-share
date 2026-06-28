# dnscrypt-proxy shareable setup

This repository contains a public-safe `dnscrypt-proxy` example configuration.
It is intended as a starting point for a desktop or router-adjacent DNS setup,
not as a drop-in copy of a private machine's full `/etc/dnscrypt-proxy`
directory.

## What This Setup Does

- Uses DNSCrypt resolvers only.
- Disables DoH and ODoH.
- Requires DNSSEC.
- Requires no-log resolvers.
- Requires no-filter resolvers.
- Uses IPv4 resolvers only.
- Listens locally on `127.0.0.1:53`.
- Uses local DNS caching.
- Sends DNS queries through Anonymized DNS relays.

Current list size:

- Resolvers: 10
- Relays: 5

## Files

- `dnscrypt-proxy-example.toml`: shareable example config.
- `INSTALL.md`: install and verification notes for other machines.
- `SECURITY.md`: what is safe to publish and what should stay private.

## Resolver List

```toml
server_names = [
  'dnscry.pt-seoul-ipv4',
  'dnscry.pt-tokyo-ipv4',
  'dnscry.pt-singapore-ipv4',
  'saldns01-conoha-ipv4',
  'saldns02-conoha-ipv4',
  'saldns03-conoha-ipv4',
  'scaleway-fr',
  'scaleway-ams',
  'plan9dns-nj',
  'nwps.fi',
]
```

## Relay List

All selected resolvers use the same relay pool:

```toml
[anonymized_dns]
skip_incompatible = true
routes = [
  { server_name='*', via=['anon-cs-tokyo', 'anon-cs-singapore', 'anon-tiarap', 'anon-cs-sydney', 'anon-dnswarden-swiss'] },
]
```

## Quick Start

1. Install `dnscrypt-proxy` on the target machine.
2. Copy `dnscrypt-proxy-example.toml` to that machine's config path.
3. Adjust OS-specific cache paths if needed.
4. Run the config check.
5. Start or restart `dnscrypt-proxy`.
6. Set the system DNS server to `127.0.0.1`.
7. Verify that DNS queries resolve and do not leak to the ISP.

See `INSTALL.md` for macOS and Linux notes.

## Policy

This config intentionally prefers a conservative DNS privacy profile:

| Area | Setting |
| --- | --- |
| Protocol | DNSCrypt only |
| DoH | Disabled |
| ODoH | Disabled |
| IP version | IPv4 only |
| DNSSEC | Required |
| Resolver logging policy | No-log required |
| Resolver filtering policy | No-filter required |
| Anonymized DNS | Enabled |
| Local cache | Enabled |

## Do Not Publish

Do not publish private runtime data with this example, including:

- Query logs
- NX logs
- Full `/var/log/dnscrypt-proxy` contents
- Monitoring UI credentials
- Local forwarding or cloaking rules with private domains
- Internal hostnames
- Private IP ranges
- Per-device router assignments

Do not publish local rule files such as `blocked-*.txt`, `allowed-*.txt`,
`forwarding-rules.txt`, or `cloaking-rules.txt` unless they have been reviewed
for private domains, internal hostnames, and private IP ranges.
