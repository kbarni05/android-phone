# Changelog (recent releases)

## v1.2.64
- **Netflix-Style Curated Genres & Sub-Catalog Filters in Explore:**
  - Added a new **Genres** button in the Explore sheet header with **14 curated color-gradient collections** (*Action & Adrenaline*, *Sci-Fi Worlds*, *Edge-of-Seat Thrillers*, *Laugh Out Loud*, *Dark Horror & Chills*, *Crime & Noir*, *Deep Drama*, *Mystery & Twists*, *Epic Fantasy*, *Feel-Good Family*, *Animated Universes*, *Romance & Heart*, *True Stories*, *Great Adventures*) plus a **Catalog genres** tab.
  - Restored live per-catalog **genre** and **sub-catalog extra** filters (`genre`, `year`, `sort`, `language`, `country`, `rating`, `network`) in Row 3 right beneath the catalog rail, with multi-catalog deduplicated round-robin merging for curated collections and persistent `discEx0` / `discEx1` / `discCurGenre` state.
- **Localized Titles Across Cards, Explore & “More like this”:**
  - `card_prep()`, `card_body()`, `card_standin()`, Explore's featured card, card action menus, and `similar.c` (*More like this* & Collections) now automatically show localized TMDB titles and posters on Hungarian and other non-English UI languages.
- **Deep Stability, Memory & Concurrency Hardening:**
  - Hardened shared core modules (`mkvpeek.c`, `hproxy.c`, `parental.c`, `credits.c`, `setsync.c`, `scrobble.c`, `stremio.c` with real `sb_streams_cancel()`, `trailer.c`, `ai.c`, `tmdb.c`, `trakt.c`, `addonhealth.c`).
  - Fixed `player.c` PGS/VobSub leak & `mkv` UAF, `player_phone.c` 8 Hz ambient glass throttle & stinger layout, restored dead `Best fit` stream badge (`st_recompute_best()`), fixed `s_title.c` `detail_refresh_watched()` memory bug, `s_settings.c` default highlights (`chDef`), and `nerds.c` 64-bit mutex safety.
- **Verification & Tests:**
  - Added `tests/core_safety/` and expanded `addonhealth`, `mkvpeek`, and `setsync` regression tests (**5/5 suites green**), **22/22** shared module parity, and **0 missing** Hungarian i18n keys.

## v1.2.63
- **Smart Auto-Failover (`autoTryNext`):** Fatal stream errors now display a 3-second countdown and automatically jump to the next best stream (tap to switch immediately, configurable in Settings → Playback).
- **MKV Header Peek in Stream Picker:** Long-pressing any stream card automatically inspects its actual embedded video codec/Dolby Vision profile, audio tracks (language, codec, channels) and subtitle languages inside the action sheet.
- **TV ↔ Phone 1-Click Handoff:** Encrypted Cloud Sync carries your active playback handoff across devices — Home displays a 1-tap **Continue from TV** banner above Continue Watching, and the player tools include **Send to another device**.
- **Addon Speed & Health Monitor:** Added **Test all addons** in Settings → Addons to ping all enabled addons concurrently with live latency, success rate, HTTP status and circuit-breaker badges; fixed `ah_slot()` overflow eviction bug.
- **AMOLED / OLED Care:** Added **Subtitle pixel shift** and automatic **HDR subtitle brightness** dimming in Settings → Night & Comfort (with proper HDR cache invalidation in `sub_style()`).
- **Live Stream Diagnostics (Stats for nerds):** Added a compact translucent diagnostics HUD in the phone player (toggleable in player tools & Settings → About) showing live relay throughput, film average bitrate, active path, resume count, buffer ahead and stall count.
- **QoL & proactive bugfixes:** Added **Resume rewind buffer** (`0 / 3 / 5 / 10 s`), persistent stream sort mode (`streamsSortMode`), deduplicated `seekLongStep` & synced all new keys in `setsync.c`, reset relay stats on slot reuse, and updated Hungarian localization (`0 missing`).

## v1.2.62
- **Stream stability & relay hardening (big fix):**
  - **Transparent mid-stream resume in relay:** if a debrid/CDN/proxy drops a connection mid-stream while playing or paused, the local relay seamlessly reconnects upstream at the exact byte offset (`Range: bytes=<at>-<end>`) without closing the player's socket.
  - **HTTP/1.1 + 256 KB buffers + shared TLS sessions in relay:** eliminates HTTP/2 `RST_STREAM`/`GOAWAY` mid-stream disconnects on large remuxes, prevents `LOW_SPEED_TIME` from killing paused streams after 60 s, and cancels abandoned upstream requests immediately.
  - **Redirect & MIME fixes:** raised header line limit from 1 KB to 4 KB so long signed redirect URLs (AIOStreams/TorBox/CDN) are never truncated; `text/plain` responses are magic-byte sniffed before rejecting; LAN loopback rewriting preserves the stream's own port (`127.0.0.1:11470` → `<lan-host>:11470`).
  - **Player reconnect & startup contention fixes:** fixed `earlyEnd` state leaking across reloads, 45 s healthy-playback retry budget reset, delayed seek-preview startup until playback is live (with capped 4K fetcher threads), and added concise diagnostic tags (`[HTTP 429]`, `[EOF]`) on final stream failure.

## v1.2.61
- **Loading animation polish:** richer, smoother loading motions across the app:
  - Player loading screen: two soft accent/violet glows now breathe behind the title/logo while a stream loads, together with the breathing logo and layered loading rail.
  - Loading rail: wider aura, brighter head halo with a gentle beat, a thin highlight along the tail and a trailing spark; the preview progress bar gained a moving gleam and a pulsing edge light.
  - Spinner (buffering, sheets, lists, phone): glowing head halo, animated outer ring, trailing spark and a gentle head pulse; the phone's spinner now respects the Animations setting too.
  - Splash: a slim violet comet turns around the mark while Home loads, on top of the refreshed loading rail.

## v1.2.60
- **Big fix – streams exiting to the title page:** a stream that ended prematurely (AIOStreams/debrid proxy error or limit page, a server cut, an empty or HTML answer) was treated as the end of the film and closed the player to the details page. The player now detects an early end (before 92% of the known length, or without duration within 10 s), shows **Reconnecting…** and reloads the same stream at the last position (up to 3 tries for LAN, 2 for internet); if it still fails, a clear "The connection to the stream dropped" error screen stays up instead of kicking you back to the title page.
- **Proxy error pages:** the relay detects HTML / JSON / plain-text or zero-length answers where video should be (e.g. an AIOStreams limit or error page) and returns an HTTP error to the player instead of passing the page as a video; long file names keep their tail (extension) in the relay address.

## v1.2.59
- **Local-network streams fixed (big fix):** home-network addons, media servers and phone/torrent-server streams now work from the phone and the TV:
  - LAN hostnames (`.local`, `.lan`, single-label names) are resolved with mDNS/LLMNR and the device's hosts file inside the app's HTTP layer; `.ts.net` still uses Tailscale's resolver.
  - Home-network hosts (private IP ranges, loopback, link-local, local names) accept self-signed HTTPS certificates (e.g. a NAS or Jellyfin/Plex on the LAN); internet hosts keep full verification.
  - Addon stream and subtitle links given as local paths or as `127.0.0.1:port` are joined to the addon's own LAN address, so a PC's Local Files addon plays on the phone/TV.
  - Home-network streams stay on the app's relay and remote torrent-server streams use it too.

- **Stream reliability & QoL:** LAN streams get 3 reconnect attempts with growing pauses (1.2 s, 1.8 s, 2.4 s) before showing an error; remote torrent-server streams report real HTTP errors instead of "Not enough peers yet"; relay file names with spaces or accents are percent-encoded for the player.

## v1.2.58
- **Big fix – stream error auto-reconnect:** a mid-playback error now shows "Reconnecting…" and reloads the same stream at the same position up to 2 times (1.2 s apart) instead of failing immediately; fallback URLs resume at the same position; retries reset after 45 s of stable playback and the status clears when playback resumes.
- **Seek preview size:** new 75% / 100% / 125% / 150% option in Settings → Playback, scaling the scrub preview strip and pointer preview. Also in the TV Player Studio, synced and copied into new profiles.

## v1.2.57
- Playback settings gained **Default playback speed** (0.5×–2×) and Subtitles gained **Hearing-impaired (SDH/CC)** preference.
- New preferences sync across TV and phone and copy into new profiles. The TV Player Studio now has Audio & Speed, subtitle matching and Stats for nerds; Home Studio edits UI font, glass, animations, menu glow and trailer quality live.

## v1.2.56
- Kids mode is fully parent-locked: leaving Kids mode needs a non-kids profile with a PIN, enabling Kids mode asks for a parent PIN to be set first, and a child cannot edit other profiles or add new ones.
- Added a feature request issue template, FAQ/troubleshooting notes in the README, a full recent changelog, and a two-fork source sync helper (`tools/sync_shared.py`).

## v1.2.55
- Kids profile safety: Settings are locked while a Kids profile is active; Kids mode cannot be disabled on the profile in use; deleting the active Kids profile is refused.
- Reduced-motion loading: skeleton shimmer, breathing placeholders and arc spinners follow the Animations setting and rest still when it is Off.
- Added `tools/check_i18n.py` (Hungarian coverage + JSON validation), `tools/ci-workflow.yml` (GitHub Actions sample) and fixed all missing Hungarian strings (including connection test labels).
- README refreshed to the current feature set, bug report template, font licence notes.

## v1.2.54
- Start screen loading motion: breathing violet halo, glass loading rail and live status lines under the ORIGIN mark.
- Player loading screen: glowing comet rail (also for previews-first progress) and clearer two-line status (real step + lighter playful line).
- New tapered accent-arc spinner used across buffering, tray, stream sheet and the phone UI.
- Skeleton shimmer refresh with a calmer comet trail and breathing glass edge; animated title page synopsis skeleton and Explore catalog loading with live status.
- Clearer loading texts: the real loading step remains visible while the playful line sits beneath it; 36 Hungarian loading lines polished.

## v1.2.53
- Readable long-form text: 29 px medium synopsis with 41 px line height and 26 px episode story cards; Home hero descriptions bumped to 26 px (28 px on tablets) with safer line clamping.
- Cast portraits, names and character roles larger with wider spacing; long cast rows still scroll smoothly.
- HTML entities decoded in credit names (`D&apos;Arcy` → `D'Arcy`) and duplicate cast entries merged across credits, Home, Explore and the title page.

## v1.2.52
- Unified title page with age certification and colour-coded pre-play Parents Guide / profanity advisory pills.
- Editorial fonts: Source Sans 3 default with live switching to IBM Plex Sans, Open Sans and fixed-opsz Inter.
- Actor character roles, top cast on Home/Explore, and UI-language trailers with translated subtitle fallback.
