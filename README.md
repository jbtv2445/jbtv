# JBIPTVplayer

Native Android TV / Fire TV IPTV player. **Version 0.4.10 beta**.

## Download

**Downloader code: 5279028**

[Download the Fire TV APK](https://github.com/jbtv2445/jbtv/releases/latest/download/JBIPTVplayer.apk) · [Latest release](https://github.com/jbtv2445/jbtv/releases/latest)

Install over the existing app to keep your saved source and preferences. The application ID and signing key are unchanged. Do not uninstall first.

## New in 0.4.10

- Provider sign-in loads live channels without waiting for the complete movie and series catalogue. Movies and series load by category when opened.
- Favourites saved while browsing have separate encrypted metadata, so they remain available after restarting without a full VOD import.
- Existing saved library snapshots, account settings and Continue Watching progress are retained. Plain M3U imports keep their existing behaviour.
- Fixed an ExoPlayer crash caused by a callback releasing the same player again while its view was being detached.

## Included from 0.4.9

- **Continue Watching** on Home for unfinished films and episodes; resume from the saved position when opening them again.
- **Saved playlists** in Settings: add, switch, edit and remove multiple M3U playlists or provider logins. The last selected playlist reconnects after restarting the app. Favourites and viewing progress stay separate by source.
- **Manage categories** in TV Guide, Movies and Series: pin favourites to the top, hide categories, search the list and show hidden categories again. Choices are stored per source and section. Hidden groups are excluded from the section's All/search results.
- **Clean fullscreen live TV**: the channel label and controls fade after two seconds. Remote Select or a tap reveals them; Back returns to the guide without opening another stream.
- Settings and Favourites use the same navigation header as TV Guide, Movies and Series. Missing channel artwork displays TV.
- Home shows the connected provider username and expiry when supplied. Plain M3U lists without account metadata show the playlist label and Expiry: Not supplied.
- Credits: Developed by Liam Humphreys and Joe Barrow.

The charcoal sign-in screen, animated lighting and silent startup from 0.4.8 remain. Personal profile pictures and greeting screens are not included.

No developer login, private channel relay, cached provider catalogue, welcome recording or personal photograph is included in this release. Content comes from the user's source; a subscription or access rights may be required by that source.

## Features

M3U and provider-login forms, encrypted saved credentials/library, categories, search, favourites, movie details and resume, seasons and episodes, and manual next-episode playback. Metadata and programme schedules depend on what the source supplies. The header includes the device clock, weather status and device-appropriate control hints.

Playback uses Media3/ExoPlayer and embedded LibVLC. Automatic mode uses ExoPlayer for live TV and VLC for movies/episodes. The player/settings provide engine switching and startup/stall recovery. Unsupported codecs and unavailable provider endpoints can still prevent playback.

## TV controls

Use the D-pad and OK to navigate. Back returns to the previous screen. Hold OK or press Menu on a library item to save it to Favourites. Play/Pause controls playback. Settings lets you manage saved playlists, refresh the library and select the playback engine. Use Manage above a category list, or hold OK / press Menu on a category, to pin or hide it.

## Compatibility and limits

This APK targets ARMv7 devices with Android API 23 or newer, including compatible Android-based Fire TV devices. It is not a Vega OS app and does not support Fire OS 5 or 64-bit-only Android devices. The PC emulator uses a separate x86 build.

Physical Firestick animation performance and broader provider/codec compatibility still need device testing. The player does not provide catch-up, recording, DRM configuration, personal profiles or automatic app updates. Very large catalogues remain constrained by device memory and provider response times.

## Source and build

Download **JBIPTVplayer-0.4.10-source.zip** from the release assets for the full application source and licence notices. The repository's automatic source archives contain the release README; use the named application source attachment.

Use JDK 17, Android SDK Platform 36 and the bundled Gradle 8.11.1 wrapper. AGP is 8.10.1; Media3 is 1.9.3 and LibVLC is 3.7.8.

```powershell
.\gradlew.bat testDebugUnitTest lintRelease assembleDebug
.\gradlew.bat assembleRelease -PtargetAbi=armeabi-v7a
```

Release signing reads `JB_KEYSTORE` and `JB_STORE_PASSWORD`; use your own signing key for forks. The signing key, passwords, local.properties and build caches are excluded from the source archive. The application ID remains `com.joebarrows.iptvplayer` so existing installations can update in place.

Use `-PisolatedTests` for a separate `.validation` debug app. Test fixtures use fictional credentials and generated media. The opt-in `localSkyPreview` development branch is never enabled in the public APK; no local preview flags are used for the published build.

## Validation and licences

Unit tests cover parsing, provider authentication, catalogue organisation, caching and metadata. Android emulator checks cover saved-login migration and switching, source-scoped progress, resume and next-episode playback, category hiding/pinning/recovery, and fullscreen controls, touch/remote input and player lifecycle. See the attached validation report for this build; emulator checks do not establish physical-device performance.

UI patterns and provider flow were adapted from the Apache-2.0 project [SERFF/iptv-app](https://github.com/SERFF/iptv-app). The Android UI, JB artwork, background animation and source integration have been changed for this player. Retained notices are in `third_party`, `REFERENCE-NOTES.md` and the app's open-source licences screen.
