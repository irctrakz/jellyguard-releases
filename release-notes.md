# JellyGuard 1.0.0.0 - Linux release

Linux x64/ARM64 only. Requires Jellyfin 12.4.0 (plugin ABI 12.4.0.0).
Windows/macOS distribution is not included; J8 remains incomplete.

JellyGuard provides managed WireGuard access to a fixed Jellyfin TCP destination
through the bundled, pinned Go wgslirp helper. It includes durable client address
reservations, live revocation, saved/applied status, administrator-only management,
client templates and one-time client QR configurations.

The helper and managed dependencies are included. No separate Go installation or
runtime binary download is required. Publish/forward the configured UDP port
(default 51820); Docker deployments must explicitly expose that UDP port. Plugin
storage must permit executing the helper. Restart Jellyfin after installation.

Jellyfin sees loopback/helper-originated connections as local access. Remote-only
user permissions and bitrate limits do not protect these connections; Jellyfin
user authentication still applies. Use the virtual service URL from JellyGuard;
advertised-address rewriting/discovery is not provided. QR configurations contain
a client private key and are discarded when their window closes.

Validated scope: Linux x64/ARM64, native/container deployment, H.264/AAC direct play,
software transcodes, seeks, concurrent peers, WebSockets/base URLs, UDP recovery,
live revocation and helper recovery. Hardware transcoding, other codecs,
high-concurrency loads and extended soaks are outside this baseline. The earlier
ARM64 shutdown timeout/retry qualification remains in the acceptance records;
the later fixture drains host sockets before closing encrypted clients.

Upgrades preserve DataPath/wgslirp. Keep durable state intact during rollback so
revoked clients do not reappear. For a prior manual installation of this same
version, stop Jellyfin and move its old version directory outside plugins before
catalog installation; keep the data directory, then restart, install and restart.

See the Linux catalog release guide for installation, upgrade and rollback instructions.
