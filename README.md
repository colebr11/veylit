# Veylit Island

**A personal macOS notch utility with a focus on privacy and security.** I built this fork of [Veylit by code-savan and its contributors](https://github.com/code-savan/veylit) from version 2.5.0, commit `039b789`.

I wanted to control Spotify, run a focus timer and reuse recent copies from the notch on my MacBook. As a software engineering student with a cybersecurity minor, I also wanted to know what a utility running all day could read, retain and send. I traced those paths through the Swift source and changed how the app handles clipboard data, web requests and updates.

![The Clipboard tab inside the island, showing a pinned note, a link, a color and text alongside search, pin and delete controls](docs/clipboard-tab.png)

*The new Clipboard tab, rendered with sample data.*

## Security and privacy changes

| What I found | What I changed |
| --- | --- |
| The app sent usage events and a hashed installation ID to TelemetryDeck by default. | I removed the analytics implementation, its startup hook and the reporting switch. |
| A scheduled GitHub check could download an update and replace the app when it quit. | Checking, downloading and installing now require separate actions. The updater still verifies the signed download. [Updater](src/Updater.swift) |
| Clipboard history stored text and file paths in JSON and screenshots as PNG files. | History, pins, thumbnails and recognized text now stay in memory. Quitting clears the session. [Clipboard model](src/Clipboard.swift) |
| Resting the pointer over a copied link could visit the site after 200 milliseconds. | A preview now requires **Show Preview**. This applies to websites, images and video links. [Preview loader](src/ClipPreviews.swift) |
| Undo watched file changes and app closures by default. | Undo starts off. Enabling it starts the observers, and switching it off removes them. [Undo history](src/Recents.swift) |

## What I customized

- **Clipboard in the island.** Search recent copies, click a row to copy it, or use the pin and delete buttons. **Full history** opens the larger window with previews and filters. The tab respects Privacy mode and the optional device authentication lock. [Clipboard views](src/ClipboardBoard.swift)
- **Music during focus sessions.** While music plays, the collapsed island shows artwork and a waveform. The timer keeps counting down in Focus and returns to the notch when playback pauses or stops. [Island model](src/Models.swift)
- **A smaller set of defaults.** AirPods battery readings have their own switch. Calendar, notification mirroring, the second player and Lock Screen cards start off. Windows Nearby sharing stays available, with Android discovery, download links and transfer history off by default. [Settings](src/Settings.swift) · [Drop](src/DropEngine.swift)

## What still has access to data

Clipboard history is on by default. Veylit checks the pasteboard change count every half second and skips known password managers and items marked private. Sensitive text from other apps can still enter history. The optional lock protects access to the UI. Older clipboard files from a previous version stay on disk if they already exist.

Drop can discover devices on the local network and over Bluetooth when you open the tab or stage files. It can remember device names, addresses and fingerprints. Optional download links use plain HTTP. Notes are saved locally, and connecting Apple Notes can sync them through your account. [Drop details](docs/VEYLIT-DROP.md) · [Notes](src/Notes.swift)

**Manual updates point to the original Veylit repository.** Installing an official release replaces this fork and its customizations. To keep these changes, rebuild from this source.

## Build and try it

This is a native Swift app built with AppKit and SwiftUI. I tested it on Apple silicon with macOS 27.0.1 and Xcode 27.3. The universal build targets macOS 14 and later.

1. Clone this repository with its submodule using `git clone --recurse-submodules <repository-url>`.
2. Follow the [local build guide](docs/BUILD.md) to compile the media helper, generate Shortcuts metadata and verify the signed bundle.
3. Open the resulting `Veylit.app`. See [Getting started](docs/GETTING-STARTED.md) for shortcuts and permissions.

## Verification

- **Clipboard.** I tested text and image capture, thumbnails, search, pinning and deletion with a named test pasteboard. A two-process restart check confirmed that a new session started empty and an existing history fixture stayed untouched. [Tests](tests/NotesTests.swift) · [Image recognition](tests/RecentTests.swift)
- **Updates.** A simulated release feed recorded zero requests during the former startup delay and one request after a manual check. The available release triggered no download.
- **Playback.** Regression tests cover playing, pausing, resuming and stopping with an active focus timer. They check that the timer keeps its original deadline. [Tests](tests/ActivitiesTests.swift)
- **File transfers.** Optimized loopback tests passed with simulated Windows and Android receivers, including 1 GB transfers. These runs used local test connections and skipped Android Bonjour discovery.

These checks cover specific behaviors. Live network traffic, real-device transfers and full-day battery use remain open for measurement.

## Credits and license

The original app, design and core integrations come from [code-savan/veylit](https://github.com/code-savan/veylit) and its contributors. The [upstream changelog](CHANGELOG.md) records the original releases. This fork retains the [MIT license](LICENSE) and [third-party notices](docs/NOTICE.md), including the BSD-3-Clause MediaRemote adapter and MIT SkyLight references.
