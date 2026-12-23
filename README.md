<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="Blue Bloom icon">
</p>

<h1 align="center">Blue Bloom</h1>

<p align="center">High-quality Bluetooth audio for your Mac</p>

<p align="center"><b>English</b> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.fa.md">فارسی</a></p>

Blue Bloom is a menu bar app that streams your Mac's audio to Bluetooth headphones with the best codec they support: **LDAC, LHDC V5, aptX HD, aptX, AAC or SBC**. On its own, macOS only uses AAC or SBC.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/panel-dark.png">
    <img src="docs/images/panel-light.png" width="348" alt="The Blue Bloom menu bar panel streaming LDAC at 96 kHz / 24-bit">
  </picture>
</p>

## About this fork

This is an **unofficial** fork of [jonathanlu98/bluebloom](https://github.com/jonathanlu98/bluebloom), with a build tuned for fewer short dropouts with LDAC at 606 kbps.

**[Download 1.2.0-ali.2](https://github.com/aliafshany/bluebloom/releases/tag/v1.2.0-ali.2)** (Apple silicon) · [Intel: 1.2.0-ali.1](https://github.com/aliafshany/bluebloom/releases/tag/v1.2.0-ali.1) · [Source branch](https://github.com/aliafshany/bluebloom/tree/local/ali-build) · [Official app](https://github.com/jonathanlu98/bluebloom/releases)

The code changes are in the source branch; `main` has the original code. Please report problems with this build [here](https://github.com/aliafshany/bluebloom/issues), not to the original project.

### Differences from the official 1.2.0

| | Official 1.2.0 | This build |
|---|---|---|
| LDAC fixed at 606/660 kbps | Bitrate never changes, so a busy radio stalls the stream | **Quick dips**: drops at once (606 to 452 kbps, lower if needed), back after about 3 calm seconds, never above the chosen bitrate |
| LDAC Adaptive | After a failed step up, can stay at a lower bitrate for minutes even when conditions improve | Tries higher bitrates again as soon as Wi-Fi leaves 2.4 GHz or a bitrate setting changes |
| Calls | A program without an input device can leave the headphones stuck in call mode | Fixed ([PR 21](https://github.com/jonathanlu98/bluebloom/pull/21)) |
| Connecting | If the link drops during the takeover, the first minutes can sound rough | Notices the drop and repeats the takeover, twice at most (new in ali.2, Apple silicon only) |
| Quitting or switching off | The headphones may stay disconnected from macOS | Reconnects them to macOS ([PR 23](https://github.com/jonathanlu98/bluebloom/pull/23)) |
| Samsung SSC codec (Galaxy Buds) | Not included | Included, experimental, by SamadiPour ([PR 20](https://github.com/jonathanlu98/bluebloom/pull/20)) |

To turn quick dips off, run `defaults write app.bluebloom LDACQuickDips -bool false` and reopen the app.

### Measurements

Handoff makes a Mac send a burst of Bluetooth LE advertisements (one every 30 ms for about 2 seconds), often when switching apps. The bursts share the radio with the music. These are 10-second windows of LDAC at 606 kbps that contained at least one burst:

| During Handoff bursts | Official 1.2.0 | This build | Change |
|---|---|---|---|
| Stalls of 50 ms or more, per window | 2.76 | **0.48** | 83% fewer |
| Times the send buffer was full, per window | 385 | **122** | 68% fewer |
| Windows with a stall of 40 ms or more | 85% | **71%** | |
| Longest stall | 118 ms | **76 ms** | |
| Windows measured | 68 | 21 | |

| Overall | Official 1.2.0 | This build |
|---|---|---|
| Average bitrate | 606 kbps (fixed) | about 610 kbps measured, dips and packet overhead included (about 618 without dips) |
| Audio samples dropped by the app | 0 | 0 |
| CPU while streaming | about 5% | about 5% |
| Memory | 37 MB | about 50 MB after opening the menu, then steady |
| Memory leaks (`leaks`, running app) | Not measured | 0 |

**How to read this:** measured with 1.2.0-ali.1, on one setup only (Sony WH-1000XM5, 13-inch MacBook Pro M2, macOS 27.3, 5 GHz Wi-Fi), different listening sessions for each build, and a small sample for this one. Quick dips reduce stalls; they don't remove them all. The two memory figures were not taken under identical conditions.

**Not tested:** real Galaxy Buds, Intel Macs, other headphones, and a first install on a Mac without Blue Bloom. Samsung describes SSC as patented; see the [release notes](https://github.com/aliafshany/bluebloom/releases/tag/v1.2.0-ali.2).

*Everything below is the original README and describes the official app, except the install, build and issue links, which point to this fork.*

## Features

- **Better codecs**: LDAC up to 96 kHz / 24-bit (330, 660 or 990 kbps), LHDC V5 up to 96 kHz / 24-bit (256 to 1000 kbps, experimental), aptX HD (24-bit), aptX, AAC up to 320 kbps, and SBC including SBC XQ (dual channel, about 500 kbps).
- **Adaptive bitrate**: when the Bluetooth link gets congested, LDAC, LHDC V5, SBC and AAC step down and come back up once it clears.
- **Wi-Fi coexistence**: detects 2.4 GHz Wi-Fi and adapts packet size and bitrate recovery automatically, plus an optional **Pause AirDrop and AirPlay while streaming** toggle in **Settings › Advanced › Wi-Fi Interference** to prevent AWDL and Wi-Fi Aware (`nan0`) dropouts on Macs with shared Wi-Fi and Bluetooth radios.
- **Bluetooth link priority & BLE mouse coexistence**: **Settings › Advanced › Bluetooth Link › Inherit the link priority from macOS** (on by default) helps keep high ACL link priority when taking over headphones; while a Bluetooth LE mouse or trackpad shares the radio, SBC and aptX automatically use 2-DH3 short packets and slower adaptive bitrate recovery.
- **Headset plugins & Plugin Studio**: supports format 3 `.bbplugin` plugins that send vendor commands on connect (such as unlocking LDAC on HUAWEI FreeBuds Pro 5) or add controls like ANC, EQ and LED settings directly to the menu bar, with a built-in visual **Plugin Studio** for live preview and offline dry runs. See [`docs/plugins.md`](docs/plugins.md) and the example plugins in [`docs/plugins/`](docs/plugins).
- **Sample rate that follows your music**: while Apple Music plays, Blue Bloom aims for the track's sample rate (within what the codec supports); otherwise it follows the output device. When a player sets the device to a rate the codec doesn't take (Roon in exclusive mode playing a 96 kHz album into aptX headphones, say), Blue Bloom converts it to the nearest rate the codec does take.
- **Volume and buttons**: the Mac volume drives the headphones' own amplifier (AVRCP absolute volume), and the headphones' play, pause and skip buttons control the Mac. For players that ignore AVRCP buttons, **Headphone buttons as media keys** in **Settings › Audio › Playback** (off by default; requires Accessibility permission, and a press wakes a sleeping display) sends system media keys instead.
- **Use the headphones for calls**: optional toggle in **Settings › Audio › Playback** (off by default). When an app uses a microphone, Blue Bloom pauses music and hands the headphones back to macOS, then takes them back and resumes playback about 5 seconds after the call ends.
- **Battery level** of the headphones in the menu.
- **Automatic mode**: Blue Bloom takes over only when the headphones support a better codec than macOS (LDAC, LHDC or aptX). Otherwise macOS keeps them.
- **Update checks**: optionally checks GitHub Releases once a day (can be turned off in **Settings › General**, or triggered manually from **Settings › About**).
- Available in English, Simplified Chinese, Traditional Chinese, Japanese, Korean, German, French and Spanish.

## Requirements

- A Mac with Apple silicon or an Intel processor, running macOS 14.2 or later.
- Tested on macOS 27 with Apple silicon, and briefly on macOS 26 on an Intel machine. On other versions Blue Bloom asks before it takes over your headphones.

## How it works

- Blue Bloom talks to the macOS Bluetooth daemon directly and opens the A2DP channels to your headphones itself, so it can choose the codec and bitrate. It also holds the hands-free and remote control channels, so macOS doesn't switch the headphones to call mode and the volume and buttons go through Blue Bloom.
- It adds a virtual audio device named **Blue Bloom**, which is there while Blue Bloom runs. Audio that apps play to it is encoded and streamed to the headphones.
- When you quit Blue Bloom or turn it off, the headphones go back to macOS. If the music was playing through Blue Bloom, it is paused first and the sound output goes back to the previous device.

## Limitations

- By default, Blue Bloom keeps the headphones in playback mode and does not switch them to their microphone. If you enable **Use the headphones for calls** (**Settings › Audio › Playback**), Blue Bloom hands the headphones back to macOS when an app uses a microphone (switching takes a few seconds) and takes them back about 5 seconds after it finishes.
- macOS uses the same Bluetooth radio to scan for nearby devices (for about 15 seconds when you come back to the Mac after a pause, and when the Sound menu or Control Center opens), and Macs with shared Wi-Fi and Bluetooth radios can also pause Bluetooth briefly during AWDL (AirDrop/AirPlay) or Wi-Fi Aware (`nan0`) discovery. At a fixed bitrate, especially the highest one, the sound can drop out then; Adaptive steps down while a scan lasts, and enabling **Settings › Advanced › Wi-Fi Interference › Pause AirDrop and AirPlay while streaming** prevents AWDL and Wi-Fi Aware (`nan0`) bursts while audio is playing.
- LHDC V5 is experimental. Its encoder produces exactly the same output as the one in Android, an independent LHDC V5 decoder accepts its streams, and it plays on the real headphones tried so far, but firmware differs between brands and models (especially with the bitrates between the standard tiers); if it doesn't work, turn it off in **Settings › Codecs**. A **Headphones report** from anyone with LHDC V5 headphones helps a lot, whether it works or not. Earlier LHDC versions (3.0, 4.0) aren't supported.
- Blue Bloom relies on private macOS interfaces, so a macOS update can break it. If that happens, turn Blue Bloom off or quit it.

## Install

### Download

1. Download `BlueBloom-1.2.0-ali.2-arm64.dmg` from [this fork's release](https://github.com/aliafshany/bluebloom/releases/tag/v1.2.0-ali.2) (on an Intel Mac, [1.2.0-ali.1](https://github.com/aliafshany/bluebloom/releases/tag/v1.2.0-ali.1)), open it and drag Blue Bloom to Applications.
2. Open Blue Bloom. It isn't signed with an Apple Developer ID yet, so macOS blocks it the first time: go to **System Settings › Privacy & Security** and click **Open Anyway**.
3. Allow Bluetooth access, read the first-run notice, and install the Blue Bloom audio device when asked. This needs an administrator password once.

After each update macOS asks for Bluetooth access again, because the app isn't signed with a Developer ID yet. If **Headphone buttons as media keys** is enabled, you may also need to re-grant **Accessibility** permission after updating.

### Build from source

You need Xcode 26 or later and [Bazelisk](https://github.com/bazelbuild/bazelisk) (`brew install bazelisk`).

```sh
git clone -b v1.2.0-ali.2 https://github.com/aliafshany/bluebloom.git
cd bluebloom
tools/install-app.sh
```

`install-app.sh` builds the app, installs it to `/Applications` (replacing any copy there) and opens it.

## Usage

- Click the Blue Bloom icon in the menu bar to turn it on or off, pick headphones, and change the codec or quality from the streaming card.
- Blue Bloom connects when you pick the headphones or click **Connect**, and when the headphones connect to the Mac by themselves, for example when you turn them on. It doesn't connect or retry on its own.
- **Settings** has General, Codecs, Audio, Devices, Plugins, Advanced and About.
- To remove everything, use **Settings › Advanced › Uninstall Blue Bloom…**. It removes the audio device, the AWDL helper (if installed), the login item, settings and log, then moves the app to the Trash.

## Reporting problems

The developer doesn't have most headphones, so logs are what make a problem fixable.

1. Right after the problem happens, open **Settings › Advanced › Export Diagnostics…**. It saves `BlueBloom-Diagnostics-<date>.zip` to your Desktop with Blue Bloom's logs and the last two hours of the macOS Bluetooth log. Bluetooth addresses are masked; device names are included.
2. [Open an issue](https://github.com/aliafshany/bluebloom/issues/new/choose) with the **Bug report** form and attach the zip. The form also asks for the summary from **Copy Diagnostics**.

Headphones that haven't been tested yet are very welcome: the **Headphones report** form collects how Blue Bloom works with yours, good or bad. You can write in English or Chinese.

## Development

```sh
bazel build //App:BlueBloom //CLI:bluebloom
bazel run //tools/codectest:sbc_roundtrip    # also aac_roundtrip, ldac_roundtrip, lhdcv5_conformance
```

To build a smaller release bundle with stripped symbols and Swift `-Osize` (`tools/install-app.sh` uses `--config=release` by default):

```sh
bazel build --define=private_codecs=0 --config=release //App:BlueBloom
```

The command-line tool `bluebloom` is mainly for development:

```sh
bazel-bin/CLI/bluebloom list                 # paired devices
bazel-bin/CLI/bluebloom probe "<name>"       # codecs the headphones declare
bazel-bin/CLI/bluebloom codectest            # encode a test tone with every codec, no headphones needed
```

UI text is localized with String Catalogs. After changing it, run `zsh tools/i18n/update-strings.sh`, add translations to `tools/i18n/translations/<language>.json`, then run `python3 tools/i18n/apply-translations.py`.

## License

Blue Bloom is released under the [MIT License](LICENSE). It includes third-party code under its own licenses (Apache 2.0, BSD 3-Clause and LGPL 2.1); see [`third_party/README.md`](third_party/README.md). The app shows the full notices in **Settings › About**.

LDAC is a trademark of Sony Corporation. LHDC is a trademark of Savitech Corporation. aptX is a trademark of Qualcomm Technologies, Inc. Bluetooth is a registered trademark of Bluetooth SIG, Inc. Other names are trademarks of their respective owners. Blue Bloom is not affiliated with, endorsed by or certified by any of them, and is provided as is, without warranty.
