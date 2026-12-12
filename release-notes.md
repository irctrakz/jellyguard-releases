# JellyGuard 1.0.0.1 for Linux

For Jellyfin 12.4 on Linux x64 and ARM64. The pinned Go helper is bundled.

- Endpoint settings now use four cards with aligned desktop input rows. Cards
  stack on narrow screens, and field hints have consistent spacing and typography.
- **Clean uninstall** stops the helper, deletes JellyGuard server settings, private
  keys and peer history, then uses Jellyfin's uninstall action. Type **JellyGuard**
  to confirm and restart Jellyfin to finish. Normal uninstall preserves the data.
- The first start migrates the old DataPath/wgslirp directory to DataPath/JellyGuard.
  The upgrade preserves server identity, active peers, revoked peers and address
  reservations. If both directories already exist, JellyGuard reports a conflict
  and preserves both.

Update through Jellyfin's plugin catalog and restart. Jellyfin manages the versioned
plugin directory. Separately saved client configurations remain on their devices.

For a rollback to 1.0.0.0, stop Jellyfin and move the current DataPath/JellyGuard
directory back to DataPath/wgslirp before starting the older plugin. Preserve the
current state, including revocations.

Jellyfin treats forwarded connections as local access. Its remote-only user
restrictions and bitrate limits do not apply. Jellyfin user authentication still
applies. Linux release scope and platform requirements are unchanged.
