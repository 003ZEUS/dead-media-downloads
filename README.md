# Dead Media for Android

[Download Dead Media 1.0.0-rc1 for Android](https://github.com/003ZEUS/dead-media-downloads/releases/download/v1.0.0-rc1/Dead-Media-1.0.0-rc1.apk) · [Release notes and checksum](https://github.com/003ZEUS/dead-media-downloads/releases/tag/v1.0.0-rc1) · [Dead Media website](https://deadmedia.fun/)

This repository distributes the signed Android beta. You can keep using [Dead Media in your browser](https://deadmedia.fun/) on any device, including iPhone.

## Getting started

1. Use Android 8.1 or newer with Google Play services and an up-to-date Android System WebView. Download the APK above and open it from Downloads. Android may ask whether you trust the download source. Review the prompt and keep device protections enabled. If installation is blocked, you can use the website.
2. Sign in with the same Google account you use on the website. Check that your library matches. Guest libraries stay on the device where you created them. Back up guest data before switching apps.
3. In **Watchlist → Tracking**, choose only players you use by yourself. Tracking is optional. You can use the library without enabling it.
4. For Stremio, use **Connect Stremio** on a personal account. Install the Dead Media · Android add-on only once. If you're moving from Dev, verify pending saves and disconnect the old add-on first. Do not run both trackers.

This is a beta. Some episodes cannot be identified, background updates may be delayed, and the Stremio test service supports 15 Android connections in total. Stremio may ask you to pick a source. Check this repository for updates. Install newer versions over the existing app and keep a library backup.

## Privacy and controls

- The app stores library data on this device. Google sign-in connects to the Dead Media account and uses Firebase for authentication and library sync. When tracking is enabled, the app matches selected player information on the phone and syncs recognized titles, episode numbers and progress to that account. Offline progress may wait for a connection.
- Android notification access is a broad permission. The playback listener uses media controls for the players you select. The app does not need message contents or sign-in codes. The separate **Keep tracking after restart** option shows a quiet notification and can use more battery.
- The Stremio add-on works without notification access. Its private link sends playback events including IMDb IDs, episode numbers, action, position and duration to a Cloudflare receiver. It can collect playback across the linked Stremio account. Separate profiles cannot be distinguished. The receiver buffers up to 128 events for a day with hourly cleanup. An active connection renews its 30-day pairing. Keep the link private.
- When Watching is visible in Privacy, accepted friends can see a confirmed playing title and episode. Playback time and player details stay private. Review your other sharing choices separately.
- You can turn players off in Tracking, revoke notification access in Android settings, disconnect Stremio and remove its add-on. Stopping tracking can discard unsynced changes. Saved progress stays in your library. Use Manage data for backups and resets.
- The app uses the Dead Media website for public catalog files, and third-party providers for artwork and title information. GitHub serves this download. These services receive ordinary connection information when used.

For help or privacy requests, use [Dead Media's support contact](https://deadmedia.fun/tracker-privacy.html). Never send a password, login code or pairing link.
