# Install Notes

These notes are for applying `dnscrypt-proxy-example.toml` on another machine.
Paths and service names can vary by OS and package manager, so verify the local
package layout before replacing an existing config.

## Before You Start

Back up the existing config first:

```sh
cp /path/to/dnscrypt-proxy.toml /path/to/dnscrypt-proxy.toml.bak
```

Then copy `dnscrypt-proxy-example.toml` into place and adjust paths.

## macOS With Homebrew

Install:

```sh
brew install dnscrypt-proxy
```

Common config paths:

```text
Apple Silicon: /opt/homebrew/etc/dnscrypt-proxy.toml
Intel:         /usr/local/etc/dnscrypt-proxy.toml
```

Common cache paths:

```text
Apple Silicon: /opt/homebrew/var/cache/dnscrypt-proxy/
Intel:         /usr/local/var/cache/dnscrypt-proxy/
```

In `dnscrypt-proxy-example.toml`, update these values if needed:

```toml
cache_file = '/opt/homebrew/var/cache/dnscrypt-proxy/public-resolvers.md'
cache_file = '/opt/homebrew/var/cache/dnscrypt-proxy/relays.md'
```

Check the config:

```sh
dnscrypt-proxy -config /opt/homebrew/etc/dnscrypt-proxy.toml -check
```

Start or restart the service. Binding to `127.0.0.1:53` requires privileged
service execution on macOS:

```sh
sudo brew services restart dnscrypt-proxy
```

Set the macOS DNS server for the active network service to:

```text
127.0.0.1
```

## Linux

Install with the distro package manager, then copy the example config to the
system config path, commonly:

```text
/etc/dnscrypt-proxy/dnscrypt-proxy.toml
```

The example uses Linux-style cache paths:

```text
/var/cache/dnscrypt-proxy/public-resolvers.md
/var/cache/dnscrypt-proxy/relays.md
```

Check the config:

```sh
dnscrypt-proxy -config /etc/dnscrypt-proxy/dnscrypt-proxy.toml -check
```

Restart the service:

```sh
sudo systemctl restart dnscrypt-proxy
```

Set the local machine, router, or DHCP server to use:

```text
127.0.0.1
```

For a router or LAN DNS server, use that machine's LAN IP instead of
`127.0.0.1` for other clients.

## Verify

Resolve through the local listener:

```sh
dig @127.0.0.1 example.com
```

Check a resolver through `dnscrypt-proxy`:

```sh
dnscrypt-proxy -config /path/to/dnscrypt-proxy.toml -resolve example.com
```

Then run a DNS leak test in a browser. The result should not show the local ISP
as the DNS resolver.

## Troubleshooting

- If port 53 is already in use, stop the competing local DNS service or change
  the local DNS design.
- If the service cannot bind to port 53, run it as a privileged service or use
  the package's recommended system service.
- If macOS still uses another DNS server, remove old DNS servers from the active
  network service and reconnect Wi-Fi.
- If no resolvers work, run the config check and confirm the selected resolver
  and relay names still exist in the upstream dnscrypt resolver lists.
