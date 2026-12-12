# JellyGuard for Jellyfin

Public plugin catalog and release assets for **JellyGuard**. This repository
contains release metadata and binaries; implementation source is maintained separately.

## Linux installation

Supports Linux x64 and ARM64 with Jellyfin 12.4.0 (plugin ABI 12.4.0.0).
The first release is being prepared. Once v1.0.0.0 is published, add this custom
repository in Jellyfin Dashboard > Plugins > Repositories:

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
