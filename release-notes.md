# JellyGuard 1.0.0.2 for Linux

Corrective update for Jellyfin 12.4 on Linux x64 and ARM64.

- Jellyfin's native input labels now leave help text below the Public host,
  Keepalive seconds and imported server private key fields. Desktop fields
  align across cards, and the cards stack on narrow screens.
- The ZIP includes complete third-party notices for the bundled .NET libraries,
  browser QR libraries, Go toolchain and linked Go helper modules.

## Terms for the bundled json-everything binaries

JsonSchema.Net 9.7.0, JsonPointer.Net 7.1.0 and Json.More.Net 3.1.0 are upstream
NuGet binaries under the Open Source Maintenance Fee Agreement. It describes
a fee for revenue-generating use when annual gross revenue is at least
US$10,000, subject to its exemptions. It permits redistribution under the
MIT license terms and permits independent builds from the MIT-licensed
source. The full agreement and MIT notices are in THIRD_PARTY_NOTICES.md
inside the ZIP. See the [upstream package agreement](https://www.nuget.org/packages/JsonPointer.Net/7.1.0/License).

Upgrade through Jellyfin's catalog and restart. The update uses the same
saved settings, server identity and peer state as 1.0.0.1. Clean uninstall
retains its existing behavior. The pinned Go helper is included.

Jellyfin treats forwarded connections as local. Its remote-only restrictions
and bitrate limits do not apply. Jellyfin user authentication still applies.
