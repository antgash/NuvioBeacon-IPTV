# Nuvio Beacon + IPTV

[Nuvio + IPTV](https://github.com/homelessbrian/NuvioPlusIPTV) by homelessbrian, with the changes that make it work hand in hand with the [beacon launcher](https://github.com/antgash/BeaconHome). It installs next to Nuvio + IPTV and [Nuvio Beacon](https://github.com/antgash/NuvioTVbeacon) as `com.nuvio.tv.beacon.iptv`, named **Nuvio Beacon + IPTV**.

Everything else is Nuvio + IPTV, unchanged. Report problems with IPTV features to Nuvio + IPTV; report problems with beacon integration here.

## What's added

The same beacon integration as Nuvio Beacon:

- **Profiles from beacon:** beacon's profile button lists this app's profiles and switches between them (PIN-protected profiles still ask for their PIN). Titles opened from beacon open in the active profile.
- **Continue watching on beacon:** each profile's list, refreshed when the TV wakes and after a profile switch, with remove / mark watched from beacon.
- **Collections:** beacon's streaming row can show a profile's collections and open a folder directly.
- **Badges:** the Slate badge pack when a profile has no badge link, with beacon's Badges switch.
- **Trakt:** sign-in with only a client ID.
- **Pause screen:** round cast headshots (one per person, with all their roles), long names wrapping onto two lines, and long roles, episode titles and the synopsis (up to 3 lines) scrolling gently instead of being cut off. A title with no logo shows on one line.

<div align="center"><img src="beacon-docs/pause-screen.jpg" alt="The pause screen with round cast headshots" width="800" /></div>

## Updates

`.github/workflows/beacon-build.yml` runs every 6 hours. When Nuvio + IPTV publishes a release, it merges that release into `main`, builds signed APKs and publishes `<their version>+beacon.<n>`. The in-app updater follows these releases. If their release clashes with our changes, the workflow opens an issue and the previous build keeps working.

Always-newest link: `https://github.com/antgash/NuvioBeacon-IPTV/releases/latest/download/nuvio-beacon-iptv.apk`

Secrets: `BEACON_KEYSTORE_PASSWORD` (required: a long passphrase; the first release makes the signing key, locks it with it and saves it as `keystore/nuvio-beacon-iptv.jks`, and every update needs the same passphrase), and optionally `TMDB_API_KEY` (cast and crew pages), `TRAKT_CLIENT_ID` (Trakt sign-in), `SIMKL_CLIENT_ID`, `MDBLIST_CLIENT_ID`.

Licence: GPL v3, as Nuvio + IPTV and Nuvio. The OpenVPN 2 corresponding source is attached to every release.
