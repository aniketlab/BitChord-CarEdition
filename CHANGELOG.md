# Changelog - BitChord (Car Edition)

This port modifies the original BitChord application to make it compatible with Android Car Head Units and Tablets.

## [1.5.5 (Car Edition)] - Synced with Upstream v1.12

### Added & Upgraded (Upstream Car-Optimized)
- **~43% Smaller APKs**: Removed bundled `.onnx` AI models from APK assets (`ignoreAssetsPattern`) and switched to the stripped `onnxruntime-android-1.28.0-automix.aar` (Automix models download on demand only if enabled).
- **Major YouTube Playback & Reliability Fixes (`v1.11.1` / `v1.12`)**: Upgraded `InnerTubeX` `v0.7.0 → v0.14.0`, `Media3` `1.11.0 → 1.11.1`, `Kotlin` `2.3.20 → 2.4.21`, IPv4 auto-retry, parallel stream fallback racing, account-first fetching, Discord re-auth/hang fixes, and addon HTTP 429 fast-fail.
- **Smart Track Buffering (`v1.12`)**: Optional setting (off by default) that keeps the playing track cached on disk (including DASH/HLS) to survive short signal drops and seeks while driving.
- **Android Auto Rebuilt (`v1.11`) & Notification Fixes (`v1.10.1`)**: 4 tabs, sharp cover grids via `CarArtworkProvider`, offline browse, Shuffle, and consistent Next/Prev/Seek behavior on headsets, notifications, and Android Auto.
- **Driving & Tablet UX**: Added `Keep Screen On` and `Auto-Play on Bluetooth Connection` toggles, full-screen landscape/tablet cover art with live/legacy mesh backdrop, Library search & default list view, Speed Dial, customizable Home layout, pill chips, Keep Liked Songs Downloaded, Download Recovery Worker, offline Scrobble outbox, Queue swipe/undo/multi-select, Sleep Timer 30s fade-out, and Best Part skip button.
- **Upgraded OTA Updater & Privacy**: Added SHA-256 + size verification and resumable `.part` downloads while preserving Car Edition repo & ABI matching; removed accidental `READ_PHONE_STATE` permission; cleared hardcoded `ADDON_AUTH_SERVER` default; removed `Musixmatch`/`PaxSenix` per upstream legal notice.

### Car Edition Optimizations & Bloatware Removal
- **Disabled Heavy Video & GPU Effects by Default**: `disableArtistVideo = true`, `disableSpotifyCanvas = true`, `animatedCanvas = false`, `disableBlendEffects = true`, `glassPerformance = true`, `reduceDynamicBlur = true`, `preferMusicOnly = true`, `hideVolumeBar = true`, `onboardingComplete = true`, `stopOnTaskRemoved = true`.
- **Removed Lock Screen Overlay Permission & Activity**: Dropped `SYSTEM_ALERT_WINDOW` permission, disabled portrait-locked `LockScreenActivity`, and hid Lock Screen settings from both menu and search.
- **Disabled Heavy/Unneeded UI & Seasonal Snowfall**: Disabled Santa Cap / Christmas snowfall GPU animation, kept `WearCommandService` disabled and Wear OS APK bundling off, kept `AndroidPresence` disabled, and hid `Listen Together`, `BitChord Connect`, `Karaoke`, and `In-built Equalizer` entry points in Settings.
- **Native Build Slimming**: Dropped unused `bitchord_loopmix` native library (upstream change) while keeping 32-bit `armeabi-v7a` `libffmpegJNI.so` (with AC-4 decoding) and all Car Edition manifest hardware relaxations (`uses-feature required="false"`).

## [1.5.4 (Car Edition)] - Synced with Upstream v1.9.1

### Added & Upgraded (Upstream Car-Optimized)
- **Major UI & Player Lag Fixes**: Stops Home artwork loops while scrolling/covered, optimizes Now Playing sheet redraws (`drawWithContent`), and brings back the stable classic player layout.
- **Offline Folders & Local Library Overhaul**: Added Folders tab (great for USB drives/SD cards), device playlists, "Open with" audio files, and `libffmpegJNI.so` decoding (ALAC/AC-3/E-AC-3).
- **Cached Songs Library & Unlimited Cache**: Keep played songs accessible offline while driving.
- **Content Preferences & Convert to Audio**: Toggle visibility of Home Videos, Top Picks, Recents, and Moods, plus one-tap Convert to Audio mode.
- **Full Podcast Support, Landscape Lyric Centering & Bounded Queue Startup**: Lighter RAM usage on large playlists and improved 720p landscape readability.

### Car Edition Optimizations & Bloatware Removal
- **Disabled Heavy Blending & Glass Refraction by Default**: `disableBlendEffects = true`, `glassPerformance = true`, `reduceDynamicBlur = true`, `animatedCanvas = false`, `preferMusicOnly = true`, `hideVolumeBar = true`.
- **Disabled Wear OS Watch Bundling & Background Service**: Excluded bundled `BitChordWear.apk` from assets and disabled `WearCommandService` + Settings entry.
- **Disabled Background Presence Telemetry & Seasonal Splash**: Disabled `AndroidPresence` periodic server pings and seasonal Diwali greeting popup.
- **Disabled Listen Together & In-built Equalizer UI**: Preserved Nakamichi/car hardware DSP integrity and minimized background network/CPU usage.
- **Fixed OTA Version Parser & Smart ABI Matching**: Strips `(Car Edition)` suffix in `AppUpdateChecker` so updates never self-loop, while matching `armeabi-v7a`, `arm64-v8a`, or `universal` builds accurately.

## [Car Edition 1.0]

### Added
- **32-bit Architecture Support (`armeabi-v7a`)**: Many car stereos operate on a 32-bit OS despite having 64-bit processors to conserve RAM. The original app only compiled for 64-bit (`arm64-v8a`), causing "App not installed" errors on these units. This version compiles for both 32-bit and 64-bit.
- **Explicit Screen Support**: Added `<supports-screens>` tags in the manifest to ensure the system recognizes the app supports large and extra-large screens.

### Removed / Changed
- **Portrait Orientation Lock**: Removed `android:screenOrientation="portrait"` from the `MainActivity`. Car head units are fundamentally landscape devices (e.g., 1280x720). Removing this lock prevents installation errors and allows the UI to adapt.
- **Hardware Requirements Bypassed**: Car head units often lack standard smartphone hardware like Telephony, Camera, GPS, or specific sensors, causing the Android Package Installer to reject the APK. Added explicit `<uses-feature android:required="false">` tags for:
  - Telephony
  - Camera
  - Bluetooth
  - Location / GPS / Network Location
  - WiFi
  - Microphone
  - Sensors (Accelerometer, Compass, Gyroscope)

### Credits
All core logic, design, and original development by [Kushagra Singh](https://github.com/kushagrasinghx).
