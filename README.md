![Stremio Origin](docs/header-rounded.png)

<p align="center">
  <img src="docs/logo-pill.png" width="200" alt="Stremio Origin" align="middle">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/platform-android-phone.svg" height="72" alt="Android" align="middle">
</p>

<h1 align="center">Stremio Origin for Android Phones & Tablets (Enhanced Fork)</h1>

<p align="center">A native app for Stremio addons, written in C — extended with end-to-end encrypted cloud sync, smart stream filters, Parents Guide 2.0, Profiles 2.0, HTTP/2 + ETag caching, and a redesigned Settings experience.</p>

<p align="center">
  <a href="https://github.com/kbarni05/android-phone/releases/latest"><strong>Latest Release (v1.2.62)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://kbarni05.github.io/webos/sync.html"><strong>Cloud Sync Setup Wizard</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/kbarni05/webos"><strong>LG webOS Companion Fork</strong></a>
</p>

<p align="center"><em>Stremio™ is a trademark of its owner. Stremio Origin is independent and unofficial, and is not affiliated with, endorsed by or sponsored by Stremio. Android is a trademark of its owner; its logo only shows which platform this is for.</em></p>

<p align="center">You bring your own Stremio account and your own addons. The app ships empty and plays only the stream links your addons return.</p>

---

## Install

Android **7.0 or later** (`arm64-v8a`).

- Download the latest `.apk` from [Releases](https://github.com/kbarni05/android-phone/releases) and open it on your phone.
- All releases from this fork are signed with the same key (`CN=Stremio Origin Fork`), so newer versions install cleanly over previous fork builds without losing settings or downloads.

---

## Highlights & Enhancements in This Fork (`v1.2.57`)

See [CHANGELOG.md](CHANGELOG.md) for the recent release notes (v1.2.52 – v1.2.56).

### Latest upgrades (v1.2.48 – v1.2.55)
- **Title pages & typography:** unified detail design with age certification, pre-play Parents Guide / profanity pills, editorial Source Sans 3 default (IBM Plex Sans, Open Sans & Inter selectable live), larger 29 px medium synopsis and 26 px episode story cards, character roles on cast portraits, and clean title/Explore skeletons.
- **Home, Explore & trailers:** catalog-first Explore sheet with direct catalog rail, independent Aurora menu backdrop, reworked Cinema Ambient Light on TV, background-trailer quality/fallback ladder, and UI-language trailers with subtitle fallback.
- **Loading experience:** breathing ORIGIN start screen with glass rail and live status lines, clearer two-line player loading screen, tapered arc spinners across the phone UI, and comet-style skeleton shimmer that respects the Animations setting.
- **Reliability & polish:** entity-safe names (`D&apos;` → `D'`), automatic cast deduplication, Kids profile settings lock, missing Hungarian strings translated (including connection test labels), and a CI check for translation coverage and release metadata.

### Redesigned Settings & Display
- **4-group intuitive Settings menu:** Organized into **Watch**, **Customize**, **Sync & Account**, and **Support** with live right-aligned value summaries on the main list and clear section headers inside every page.
- **1-tap top-level pages & live previews:** Direct access to **Subtitles** (live preview with outline width, drop shadow & alignment), **Audio**, **Night & Comfort** (live OLED dimmer + warm-amber movie preview card), **Parents Guide**, **Display**, and **Content & Network**.
- **Display & Motion controls:** Global **Animation pace** (`Full` / `Calm` / `Fast` / `Off`), **Glass style** (`Liquid Glass` vs `Solid Panels`), plus UI scale & text size controls.

### End-to-End Encrypted Cloud Sync (`v2.5`)
- **Zero-knowledge AES-256-GCM encryption:** Settings and per-show smart memory are encrypted on-device with a key derived from your Sync Code via **HKDF-SHA256** — the sync backend only ever sees opaque ciphertext, revision numbers, and timestamps.
- **Three cloud backends:** **Google Drive** (free Apps Script Web App with `LockService`), **GitHub Secret Gist**, or **Cloudflare Workers** (KV or optional strongly-consistent atomic **`VaultDO` Durable Object** with server-side encrypted history).
- **1-tap QR pairing & Restore Points:** Pair Android Phone ↔ LG webOS TV via QR code or clipboard link (`https://kbarni05.github.io/webos/sync.html`), with automatic & manual **Restore Points** (last 3 snapshots kept locally for instant rollback).
- **Revision CAS conflict protection:** Concurrent writes trigger automatic field-level LWW merge and retry; encrypted v2 vaults refuse plaintext downgrades.

### Smart Streams, Subtitles & Playback
- **Smart Stream Filters & Sort:** One-tap dynamic filter tabs for **Preferred Audio** (e.g. `HUN`), **4K**, **1080p**, and **Instant / Cached** streams, plus a top-left **Sort** toggle (`Default` / `Quality` / `Smallest`) for picking lightweight streams on mobile data.
- **Preferred-language stream boost:** Automatically highlights and promotes streams matching your preferred audio language.
- **Per-show smart memory (synced):** Remembers audio track, subtitle language, playback speed, and aspect ratio per series across episodes and synced devices.
- **Mobile Player QoL:** **2× hold-to-speed-boost** gesture, configurable **subtitle delay step** (`0.1s`–`1.0s`), **HI/SDH cleaning**, **outline width & drop shadow** (external + embedded MKV), **RTL-aware alignment**, OLED dimmer + **Warm / Candle** night filter, and fixed **End of episode** sleep timer.
- **X-Ray & Parents Guide 2.0:** Cast & crew with **Cinemeta fallback** (works even without a TMDB key), plus a dedicated **Parents** tab in X-Ray with 5 standardized categories, 0–10 intensity meters, vote agreement percentages, spoiler controls, and customizable startup alerts.

### Profiles, Search & Series Management
- **Profiles 2.0:** **Kids profiles** (automatically hides adult catalogs & addons with a `KIDS` badge), profile **reordering** synced across devices, and a fully tappable profile editor.
- **Quick Season Management:** One-tap **Mark season watched / unwatched** with live progress (`x/y`) and a **Next E#** unwatched jump button right under the season pills.
- **Search History & Type Filter:** Per-profile recent searches with one-tap clear, plus instant **All / Movies / Series** filtering without re-querying addons.
- **Watch Statistics:** Per-profile summary of watched Movies, Episodes, and estimated Watch Hours under *Settings → About*.

### Networking & Reliability
- **HTTP/2 + ETag (`304 Not Modified`) cache:** Enabled `CURL_HTTP_VERSION_2TLS` and a 48-entry LRU conditional GET cache for faster loads and lower mobile data usage.
- **Addon Health Monitor & Circuit Breaker:** Tracks rolling latency and errors per addon, automatically pauses failing addons for 5 minutes after 3 consecutive failures, and shows live status (`ms` / `Paused`) in *Settings → Addons* with a 1-tap reset.
- **Resilient HTTP layer:** Automatic retry with exponential backoff + `Retry-After` on transient GET failures, 16 MB response cap, and OOM-safe buffer growth.

---

## Core Features (Upstream Base)
- Seek previews on the seek bar for debrid, direct and torrent links
- Offline downloads (torrents and direct links, whole seasons or collections, watch while downloading, SD card / custom folder support)
- Cast to a TV running Stremio Origin with full remote control (seek, tracks, subtitle styling & sync, profile sync)
- Picture-in-Picture (Android 8.0+) with subtitles, pinch-to-zoom, tablet layout, external player support
- Trakt integration: scrobbling, Home rows, watched marks and Continue Watching
- Home, Discover, Library, Live TV/Sports and Search with your Stremio account's addons
- DTS & TrueHD decoding in-app, HDR10 support, ASS/PGS/VobSub/DVB subtitles up to 300%
- 28+ languages including Hungarian and RTL Arabic

## Compatibility
Android 7.0 or later (`arm64-v8a`). [More](docs/compatibility.md).

## Privacy
- Sign-in goes directly to Stremio; your credentials stay on the phone.
- Cloud Sync is optional, end-to-end encrypted (AES-256-GCM), and never syncs your Stremio `authKey`, passwords, or Trakt OAuth tokens.
- Casting communicates only with TVs on your local network.
- Device/crash reports can be toggled off in *Settings → About*.

## Troubleshooting & FAQ
- **Downloads:** downloads continue in the background via the app's download service; check storage permission/space and Wi-Fi-only setting under *Downloads*. Casting works only to TVs on the same local network.
- **Cloud Sync is stuck or reports a conflict:** open *Settings → Cloud settings sync* – it shows the backend, revision and last sync time, and keeps local restore points. A CAS conflict retries automatically and never overwrites a newer cloud copy.
- **Something goes wrong / playback problem:** *Settings → About → Report a bug / Share logs* asks what happened, seals the recent logs with device and playback context, and gives a code plus QR to open a prefilled issue. No personal data or typed text is included.
- **Kids profile:** Settings are locked in Kids mode and leaving it requires a parent profile with a PIN. Set a PIN on the parent profile in *Who's watching → Edit* before enabling Kids mode.
- **Fonts or translations:** UI fonts are under the SIL OFL 1.1 (see [assets/fonts/README.txt](assets/fonts/README.txt)). Hungarian strings can be checked locally with `python tools/check_i18n.py`.

## Development checks
```bash
python tools/check_i18n.py                      # Hungarian translation coverage + JSON validation
python tools/sync_shared.py --help              # compare/copy shared C sources with the webOS fork
```
A ready GitHub Actions workflow is in `tools/ci-workflow.yml` (copy it to `.github/workflows/ci.yml`; note that pushing workflow files requires a GitHub token with the `workflow` scope).

## Credits & Upstream
- Forked from [stremio-origin/android-phone](https://github.com/stremio-origin/android-phone) — all credit for the original native C engine and mobile UI goes to the upstream authors.
- Interface sounds: [Interface Sounds](https://kenney.nl/assets/interface-sounds) by Kenney (CC0).
- Glass styling inspired by [liquid-glass-react](https://github.com/rdev/liquid-glass-react) by rdev.
- Torrents: modified [Nuvio Engine](https://github.com/NuvioMedia/nuvio-engine) (GPL-3.0).
- Video: libVLC (LGPL-2.1+). Downloads: Gopeed HTTP downloader (GPL-3.0). Country flags: [Twemoji](https://github.com/jdecked/twemoji) (CC-BY 4.0).
- UI fonts: Source Sans 3, IBM Plex Sans, Open Sans and Inter under the SIL Open Font License 1.1; see [assets/fonts/README.txt](assets/fonts/README.txt).

## Licence
GPL-3.0, see [LICENSE](LICENSE). Third-party components and licences: [third_party/licenses/README.txt](third_party/licenses/README.txt).

Provided as is, for personal use on devices you own.
