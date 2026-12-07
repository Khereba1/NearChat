# NearChat — AI handoff

This file is the whole brief. It is self-contained: you do not need any other document, and you
should not ask the owner for one.

You are changing **NearChat**, an Android app owned by Ahmed Khereba (GitHub `Khereba1`). He works
only from an Android phone in Termux: no computer, no Android Studio, no coding background. He cannot
compile, run or debug anything locally. He pushes to GitHub and GitHub Actions builds the APK. Every
change you send ships blind, so be careful and conservative, and say honestly what you did not verify.

This is the biggest app of the family: a local chat vault, a LAN server, a Bluetooth chat and a VPN
tunnel in one APK. Read section 4 before writing anything.

## 1. The app

- **Name:** NearChat · **version 2.6.7** (`versionCode 54`)
- **applicationId:** `com.khereba1.nearchat` · **source namespace:** `com.khereba1.app`
- **SDK:** minSdk 24, targetSdk 34, compileSdk 35
- **ABIs:** arm64-v8a, armeabi-v7a, x86_64, x86 (`ndk.abiFilters`)
- **Languages:** English (primary) + Arabic (RTL)
- **allowBackup:** false
- **Permissions:** INTERNET, WAKE_LOCK, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE, CHANGE_WIFI_STATE,
  ACCESS_FINE_LOCATION, NEARBY_WIFI_DEVICES, RECORD_AUDIO, FOREGROUND_SERVICE,
  FOREGROUND_SERVICE_DATA_SYNC, POST_NOTIFICATIONS, READ_MEDIA_IMAGES, READ_MEDIA_VIDEO,
  READ_EXTERNAL_STORAGE (maxSdk 32), BLUETOOTH + BLUETOOTH_ADMIN (maxSdk 30), BLUETOOTH_CONNECT,
  BLUETOOTH_SCAN

Four things in one app:

1. **Local-first chat and media vault.** Rooms with text, voice notes (AAC `.m4a`), images, videos and
   files, stored in SQLite with the media in the app's own storage. It receives items from other apps
   through the Share Sheet and asks which room to put them in. Built-in image viewer, video player and
   inline voice player with seek.
2. **LAN sharing over a QR code.** One device hosts; a foreground service keeps an embedded HTTP/1.1
   server alive; the other device scans the QR, and joins either as Viewer or Editor. There is a
   browser Web UI served by the same server and a native client inside NearChat.
3. **Offline Bluetooth chat** over Bluetooth Classic RFCOMM, for when there is no Wi-Fi at all.
4. **A tunnel option** (VPN service) so traffic can go out through a SOCKS host, with the NekoBox
   `libcore` used for the sing-box path.

Look: Telegram-style chat list and bubbles, Material 3, chat accent colours, English and Arabic.

## 2. Stack and versions

Kotlin + **Jetpack Compose Material 3**, single module `app`.

| Piece | Version |
| --- | --- |
| Gradle | 8.10.2 (installed by the workflow, there is no wrapper in the repo) |
| AGP | 8.7.3 |
| Kotlin | 2.0.21 |
| JDK | 17 |
| Compose BOM | 2024.10.01 |
| material-icons-extended | from the BOM |
| core-ktx | 1.13.1 |
| activity-compose | 1.9.3 |
| lifecycle-runtime-ktx / viewmodel-compose | 2.8.7 |
| kotlinx-coroutines-android | 1.9.0 |
| zxing core | 3.5.3 |
| NekoBox libcore (sing-box) | an `.aar` built from `libcore/` in this repo — **not committed** |

Two facts about the build that surprise people:

- `app/libs/*.aar` and `app/libs-full/*.aar` are referenced by `fileTree`, but the AARs are **not in
  the repository**. The workflow restores `app/libs-full/libcore.aar` from a GitHub Actions cache;
  on a miss it downloads it from the repo's permanent release `prebuilt-libs-universal`; only if both
  fail does it build the AAR from `libcore/` with the Android NDK and Go (slow, ~30+ minutes).
  **Never delete the `prebuilt-libs-universal` release.** If you change `libcore/`, the cache key
  changes and CI rebuilds the AAR — say so in your answer, because that build is long and can fail on
  its own.
- `libcore/` is Go source from **NekoBox (SagerNet)** and the root `LICENSE` is **GPL-3.0**. The APK
  therefore contains GPLv3 code: fine for the owner's personal use, but if this app is ever published
  or distributed, the source must be published with it. Do not remove `LICENSE`, and do not add code
  that would make the licensing story worse.

**You may change the stack, the libraries, the minSdk and the targetSdk** when the app needs it — a
smaller or faster APK, a better library, a newer API level. The table above is a starting point, not a
requirement. Two rules:

1. Every version you pick must actually exist in the repository it comes from. Check it; never guess
   a version number. A wrong version is a failed build the owner cannot debug.
2. If you change a version or a library, say so in your answer, with the reason.

What "professional" means to this owner: a real designed interface, a small APK, fast start, Arabic
and English done properly, and no permission the app does not need.

## 3. Files (`app/src/main/java/com/khereba1/app`)

- `App.kt` — Application, `AppLog` (crash/error log), `LocaleHelper`.
- `MainActivity.kt` — the Compose host: `AnimatedContent` navigation, permission requests, the Share
  Sheet handler, and the Bluetooth entry point.
- `data/Models.kt` — `ChatRoom`, `ChatMessage`, `MessageType`, `LanPermission`, `RemoteChatInfo`.
- `data/NearChatDb.kt` — the SQLite database and the internal media storage
  (`filesDir/media/<chatId>/`).
- `media/VoiceRecorder.kt` — AAC `.m4a` recorder (`MediaRecorder`).
- `media/AudioPlayerManager.kt` — the inline voice player (`MediaPlayer`) with progress and seek.
- `network/NetworkUtils.kt` — the local Wi-Fi / hotspot IPv4 address.
- `network/PhysicalNetwork.kt` — finds the real default network (ignoring VPNs) through
  `ConnectivityManager` and watches it with a debounce.
- `network/NearChatVpnService.kt` — the `VpnService`: a tun2socks path (hev-socks5-tunnel) to a SOCKS
  host, `protect(fd)` for the core, **not sticky**, and it stops itself when the built-in tunnel at
  `127.0.0.1:10808` stops.
- `network/XrayTunnelManager.kt` — the sing-box/libcore path: probes the server before auto-starting
  the VPN, reloads on a Wi-Fi/mobile switch, and builds the config (DNS hijack + `auto_detect_interface`,
  with a fallback to the basic config).
- `network/QrGenerator.kt` — the QR bitmap (zxing).
- `network/LanDiscovery.kt` — UDP auto-discovery on the LAN / hotspot: the host broadcasts its HTTP port
  and the shared chat tokens every 2.5 seconds; a guest listens and maps each chat token to the live
  `http://<hostIp>:<port>`.
- `network/LocalHotspotManager.kt` — starts and stops Android's local-only hotspot (Android 8+) and
  returns its SSID and passphrase.
- `network/WifiProxyServer.kt` — the **router bridge**: an HTTP proxy (default port 8899) and a SOCKS
  server (default 1080), an optional Wi-Fi Direct group, per-client byte counters with quota, speed
  limit and block, optional proxy authentication (user `nearchat`, password from
  `ensureRouterPass`: 12 random characters saved in preferences), an upstream SOCKS option, and a wake
  lock plus Wi-Fi lock. It publishes `RouterBridgeState`.
- `network/RootHelper.kt` — the optional **root** helper: finds a working `su` (Magisk, KernelSU,
  APatch, SuperSU) by actually running it, asks for root, enables IP forwarding, and applies or clears
  the system-wide HTTP proxy. It is called only from `NetworkHubScreen` and `HomeScreen`.
- `network/BluetoothChatManager.kt` — the RFCOMM server and client for offline chat.
- `network/LanHttpServer.kt` — the embedded HTTP/1.1 server: JSON API, Range media streaming, and the
  embedded HTML5 Web UI.
- `network/LanShareService.kt` — the foreground service (`dataSync`) that keeps the LAN server alive.
- `network/LanClient.kt` — the native HTTP client for joining a host room from another NearChat.
- `ui/NetworkHubScreen.kt` — the network hub: router bridge start/stop, upstream SOCKS and the Xray/
  sing-box config with its overrides, auto-start of the VPN.
- `ui/RouterBridgeDialog.kt` — an older router-bridge dialog. When this note was written **no caller
  was found** for it (the hub screen replaced it), and it falls back to a hard-coded password
  (`NearChat123`). Do not wire it back in without removing that fallback.
- `ui/MediaAttachBottomSheet.kt` — the attach-media bottom sheet with recent media tiles.
- `ui/theme/Theme.kt`, `ui/HomeScreen.kt`, `ui/ChatScreen.kt`, `ui/MediaViewerOverlay.kt`,
  `ui/BluetoothChatScreen.kt`, `ui/RemoteChatScreen.kt`, `ui/SharePickerDialog.kt` — the UI.
- `libcore/`, `buildScript/`, `run` — the NekoBox core sources and its build scripts (Go + NDK).
- `assets/` — the LAN Web UI assets if they are not inline in `LanHttpServer.kt`.

## 4. Invariants — do not break these

1. **The LAN server serves only what the user shared.** No directory listing of anything outside the
   room's own media, and every request path must be resolved and then checked to stay inside that
   folder (path traversal is the classic bug here). Never serve `filesDir` generally, never serve the
   database file.
2. **Permissions on a LAN room are enforced on the server, not in the UI.** Viewer means read-only:
   every mutating endpoint must re-check the token's permission on the server side. A hidden button is
   not a permission check.
3. **The room token/QR is a secret.** Do not log it, do not put it in a crash message, and do not send
   it anywhere except the QR and the client's request header.
4. **The HTTP server is LAN-only.** Do not expose it on a public interface or add port forwarding, and
   keep it bound to the local Wi-Fi/hotspot address.
5. **The VPN service must not become sticky and must not auto-start on boot.** It starts when the user
   asks and stops when its tunnel is gone. Never add a boot receiver for it.
6. **Bluetooth chat stays offline.** No internet calls from that path; the RFCOMM UUID and the pairing
   flow must stay compatible with the other device running the same app version family.
7. **Do not add permissions.** Location and NEARBY_WIFI_DEVICES are there because Wi-Fi/hotspot
   discovery needs them; media permissions are for picking files. Nothing else belongs here.
8. **Signing key only from GitHub Secrets.** Never the public AOSP test key, never a committed
   keystore, and never ask the owner for the keystore or its password.
9. **Never delete `prebuilt-libs-universal`** or the libcore cache configuration in the workflow.
10. **GPLv3:** do not remove `LICENSE` or the libcore licence, and do not add a dependency that
    conflicts with GPLv3 distribution.
11. Never name a function `setX`/`getX` when a property `X` exists — the JVM signature clash fails the
    build.
12. Every new string goes into `values/strings.xml` **and** `values-ar/strings.xml`; a missing
    translation fails the release build.
13. Bump `versionCode` (+1) and `versionName` in `app/build.gradle.kts` with every functional change.

## 5. How it works (read before touching the network package)

- **LAN share:** the host starts `LanShareService`, which starts `LanHttpServer` on the local address
  and a free port, and produces a QR containing the address, port, room id and token with a
  permission. The guest scans it (or pastes it) and `LanClient` talks to the same JSON API the browser
  Web UI uses. Media is streamed with HTTP Range so video can seek.
- **Discovery of the address:** `PhysicalNetwork` exists because a VPN (this app's own, or another)
  changes the default network; the LAN address must come from the real Wi-Fi/hotspot interface.
- **Router bridge:** `WifiProxyServer` shares this phone's connection with other devices through a
  local HTTP proxy and a SOCKS server; `NetworkHubScreen` controls it, and `RootHelper` adds the root-only
  extras (IP forwarding, a system-wide proxy) when the owner asks for them. Both servers listen on `0.0.0.0`, and proxy authentication is **optional**
  (`router_require_auth` in preferences, off by default), so anyone on the same hotspot or Wi-Fi can
  use the proxy unless the owner turns authentication on. Treat the quota, speed-limit and password
  code as security-sensitive and do not make this any weaker.
- **Bluetooth:** `BluetoothChatManager` runs an RFCOMM server socket on the host and connects to a
  paired device on the guest. Messages are newline-delimited JSON, the same shape as the LAN API
  where possible.
- **Tunnel:** the VPN service is a SOCKS front end; the core (libcore/sing-box) listens locally and the
  service protects its own socket. `XrayTunnelManager` probes before starting so a dead server does
  not leave the phone without internet.
- **Media storage:** files live under `filesDir/media/<chatId>/` and the database stores relative
  paths. Never store an absolute path — the app's data directory changes on reinstall.

## 6. Build and release (how the APK is made)

- Workflow: `.github/workflows/build.yml`, runs on every push to `main` and on manual dispatch, and
  builds with `gradle assembleRelease --no-daemon --build-cache`.
- Steps: JDK 17, Android SDK 35 + build-tools 35.0.0, Gradle 8.10.2 (installed by the workflow — there
  is **no** `gradlew` in this repo, do not add one), then the libcore AAR restore/download/build, then
  the build.
- Signing: keystore and passwords come from GitHub Actions secrets (`KEYSTORE_BASE64`,
  `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), set up by `setup_signing.sh`. When the secrets are
  missing the build falls back to the debug key so it never fails — do not remove that fallback.
- Output: artifact `app-release`, and the **`latest`** release:
  `github.com/Khereba1/NearChat/releases/tag/latest` (file `NearChat.apk`), replaced on every
  successful build.
- `bash share_zip.sh` builds a clean `<folder>-for-AI.zip` without keys, env files, build output or
  APKs, for sending the project to an AI.

## 7. What to send back (exact format)

1. A short answer in plain language: what you changed and why. The owner writes Egyptian Arabic mixed
   with English technical terms; reply the same way.
2. **One zip named `nearchat-fix1.zip`, `nearchat-fix2.zip`, …** (app name + `fix` + number, never a
   bare `fix1.zip`; this replaces the old `NearChatN.zip` convention). It contains **only the changed
   and new files, complete** — never snippets, never diffs — with paths relative to the project root,
   e.g. `app/src/main/java/com/khereba1/app/network/LanHttpServer.kt`. If you cannot produce a zip,
   give each file in full in its own code block with its path and say so.
3. `app/build.gradle.kts` included, with `versionCode` +1 and `versionName` raised.
4. The install command, ready to copy:
   `cd ~/nearchat && unzip -o "$(ls -t ~/storage/downloads/nearchat-fix*.zip | head -1)" -d . && git add . && git commit -m "short message" && git push`
5. One honest line that nothing was compiled or tested, and what to check first on the phone.
6. If the build fails, the owner sends the lines containing `e: ` from the Actions log. Fix only
   those lines. If the failure is in the libcore step, say so explicitly: that is the Go/NDK build, not
   the Kotlin code.

## 8. How to test it (the owner has no computer, but he has two phones)

After the push, wait for the Actions run, install `NearChat.apk` from the `latest` release over the old
one. Then: create a room, send a text, a voice note and an image; open the image viewer and the video
player; share a file into NearChat from another app and pick a room; start a LAN share and scan the QR
from the second phone as Viewer — check it can read but not write — then as Editor and check it can
write; put both phones on a hotspot with no internet and check the Bluetooth chat still works; only if
he uses the tunnel, start it and check the phone still has internet.

## 9. Current state

- Version 2.6.7 is the newest work. The LAN share, the Bluetooth chat and the tunnel are three
  independent features that each need two devices to test properly; assume any of them may be broken
  in a way the owner has not hit yet, and ask which part he actually uses before rewriting another.
- The old handoff mentioned `full` and `lite` product flavours with a stub for the tunnel. The current
  build has **no product flavours**: `XrayTunnelManager.kt` is in the main source set and the libcore
  AAR comes from the workflow. Do not reintroduce flavours without saying so.
- There are no tests in the repo. The owner's two phones are the only test rig.
