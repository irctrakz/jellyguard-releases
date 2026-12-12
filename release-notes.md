# JellyGuard 1.0.0.3 for Linux

For Jellyfin 12.4 on Linux x64 and ARM64.

- Leave the server private key blank on first apply to generate a WireGuard
  identity. Later blank applies keep the saved key. Import is still available.
- Click **IPv4** under **Public host** to look up the Jellyfin server's public
  IPv4 through ipify. The result fills the form for you to review and apply.
- **Helper UDP Port** and **Host destination port** have shorter labels and
  inline port details that open from the information buttons.

Upgrade through Jellyfin's catalog and restart. The catalog also offers
1.0.0.2 for rollback. Saved JellyGuard endpoint settings, server identity and
peer state carry forward.

## License and source

The project-owned JellyGuard plugin code is GPL-3.0-only. The ZIP includes
the full license, third-party notices and json-everything binary terms. The
bundled Go helper retains its Apache-2.0 license.

[Download the corresponding source and build instructions](https://github.com/irctrakz/jellyguard-releases/releases/download/v1.0.0.3/jellyguard-1.0.0.3-source.zip).

Jellyfin treats connections forwarded by the helper as local. Its remote-only
restrictions and bitrate limits do not apply. Jellyfin user authentication
still applies.
