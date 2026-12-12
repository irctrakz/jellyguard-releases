# JellyGuard for Jellyfin

Public plugin catalog and release assets for **JellyGuard**. This repository
contains release metadata, binaries and versioned source archives.

## Linux installation

Supports Linux x64 and ARM64 with Jellyfin 12.4.0 (plugin ABI 12.4.0.0).
Add this custom repository in Jellyfin Dashboard > Plugins > Repositories:

```
https://github.com/irctrakz/jellyguard-releases/releases/latest/download/manifest.json
```

Refresh the catalog, install JellyGuard, and restart Jellyfin. Configure JellyGuard
and publish/forward its UDP port (normally 51820; Docker needs an explicit UDP mapping).
Plugin storage must allow helper execution. All managed dependencies and the pinned
Go helper are bundled; no separate Go installation is needed.

Jellyfin treats helper connections as local. Remote-only user restrictions and
bitrate limits do not apply; Jellyfin user authentication still applies.

For prior manual installations of the same version, stop Jellyfin and move the old
plugin version directory outside the plugins tree before installing through the
catalog. Preserve current DataPath/wgslirp state, including revoked peers.

Use SHA-256 and provenance sidecars to verify the ZIP. The manifest's MD5 field is
required by Jellyfin's catalog protocol. Windows/macOS releases are not included.

## Verified release

[JellyGuard 1.0.0.3](https://github.com/irctrakz/jellyguard-releases/releases/tag/v1.0.0.3)
is published for Linux x64/ARM64. All public assets and the catalog download were
verified against the tested package. See [publication.json](publication.json)
for hashes and download URLs. `release-plan.json` is the frozen preparation lock;
the publication receipt records the completed publication. Cross-platform work
(J8) remains incomplete.

Update through Jellyfin's catalog and restart. Version 1.0.0.1 migrates saved state
to DataPath/JellyGuard and preserves identity and peers. Use **Clean uninstall**
in JellyGuard when you want to delete that state. A regular uninstall preserves it.

The catalog offers **1.0.0.3** and **1.0.0.2** for rollback. Version 1.0.0.3 adds automatic first-run server key generation, server-side public IPv4 lookup and port tooltips. Corresponding GPL-3.0-only source is available with the release.

[Download the 1.0.0.3 source ZIP and build instructions](https://github.com/irctrakz/jellyguard-releases/releases/download/v1.0.0.3/jellyguard-1.0.0.3-source.zip).
