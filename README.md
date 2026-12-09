# JBIPTVplayer

An IPTV player for compatible Android TV and Fire TV devices. Fresh installations open a checked public UK live-channel playlist automatically. Custom M3U playlists and provider login remain available.

## Download

**Downloader code: 5279028**

[Download APK](https://github.com/jbtv2445/jbtv/releases/latest/download/JBIPTVplayer.apk) · [Release notes, checksums and full application source](https://github.com/jbtv2445/jbtv/releases/latest)

Version **0.4.5 beta**, ARMv7, Android 6 or newer. Fire OS 5, Vega OS and 64-bit-only Android devices are unsupported. Install over the existing version to retain your saved source and preferences.

## UK channels

New installations open the UK library without a login. Existing saved sources remain selected after updating. To replace yours with the UK list, choose **Source & settings → Edit / replace source → Watch UK channels**. Only one source is saved at a time; keep your provider details if you plan to switch back.

The snapshot contains **236 video stream entries**, including regional variants and alternative feeds. All 377 unique URL/header combinations across three public lists received short decode tests on the development computer. Ten passing entries are sports-labelled, including FIFA+, Red Bull TV, DAZN Combat and talkSPORT. **No Sky-labelled stream passed. This is not a working Sky Sports or Sky Cinema package.**

[UK playlist](https://github.com/jbtv2445/jbtv/releases/latest/download/JBIPTV-UK-tested.m3u) · [Test report](https://github.com/jbtv2445/jbtv/releases/latest/download/UK-channel-test-report.txt)

Sources: [iptv-org](https://github.com/iptv-org/iptv), [Free-TV](https://github.com/Free-TV/IPTV), [dearbulut](https://github.com/dearbulut/iptv). Streams play directly from the listed hosts. Availability can change. A playback pass does not establish channel identity or redistribution rights.

## Your own source

Use **Source & settings → Edit / replace source** for your own M3U URL or Xtream-compatible provider login. The welcome recording plays on that screen with Stop and Replay controls. No private provider account or cached catalogue is bundled. Your saved source and library are encrypted on your device.

## Features and testing

- Live TV, categories, search and favourites.
- Movies, series, episodes and resume when supplied by your source.
- Built-in ExoPlayer and VLC with engine switching and stalled-playback recovery.
- Public playlist User-Agent/Referer support.
- 42 unit tests and 7 Android interface/integration tests passed. Automatic UK startup and BBC One, FIFA+ and Red Bull TV playback were checked in the Android TV emulator.

The full list has not been tested on physical Firestick hardware. EPG, catch-up, recording and multiple saved profiles remain unavailable. No developer ads or analytics.

## Application source

Download **JBIPTVplayer-0.4.5-source.zip** from the release attachments for the complete application source, build instructions and licence notices. GitHub’s automatically generated source archives contain this repository README only. Private signing keys and developer credentials are excluded.
