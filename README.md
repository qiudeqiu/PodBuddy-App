<p align="center">
  <img src="https://podbuddyapp.com/assets/img/app-icon-1024-20261223.png" width="112" alt="PodBuddy">
</p>

<h1 align="center">PodBuddy</h1>

<p align="center">
  <strong>iPod Classic management on macOS, without iTunes.</strong><br>
  A local music library, playback, podcasts, audiobooks and iPod management in one app.
</p>

<p align="center">
  <a href="https://podbuddyapp.com/en">Website</a> ·
  <a href="https://podbuddyapp.com/guides/en/">Guides</a> ·
  <a href="https://download.podbuddyapp.com/PodBuddy-1.22.6-macOS.dmg">Download</a> ·
  <a href="https://podbuddyapp.com/about/en/">About</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img src="https://podbuddyapp.com/assets/shots/cdbox-dark-20261223.png" width="900" alt="PodBuddy 1.22.6 in dark mode: the CD-case cover-flow view filled with album discs">
</p>

> **This is the product and release repository.** PodBuddy is proprietary software.
> The source code is not published here. This repository contains the product page,
> license documents and release builds only.

**1.22.6 · Developer ID signed and notarized by Apple.**

## Download

Download [PodBuddy-1.22.6-macOS.dmg](https://download.podbuddyapp.com/PodBuddy-1.22.6-macOS.dmg).
Each release lists the version, requirements, checksums and user-facing changes.
If the download does not resolve, check the [website](https://podbuddyapp.com/en).

## Requirements

- macOS 13 or later
- iPod Classic 6th or 7th generation

Other iPod models have not been tested on real hardware and are not supported.
The 1.22.6 build is signed with a Developer ID and notarized by Apple. macOS checks
the notarization ticket the first time you open it, so keep an internet connection
for that first launch. See the
[install notes](https://podbuddyapp.com/guides/en/ipod-classic-mac-sync/) for
first-launch help.

## New in 1.22.6

- Clearer wording across iPod Cover Repair and the folder import preview, including scan instructions, empty states and match results.

## New in 1.22.5

- **iPod Cover Repair.** The maintenance feature is now called iPod Cover Repair. Its scan is free, only reads the iPod, and lists tracks whose names cannot identify them. Matching covers and sound recognition are Pro features.
- After cover lookup fails, PodBuddy can recognize a track from the audio on the iPod, show the recognized title and artist, and match a cover only after you confirm.
- The folder import preview now calls out files that cannot be identified from their song information; the result dialog also lists tracks that were not matched.

## New in 1.22.4

- **Recognize songs by sound.** “Smart match covers & metadata” can now identify audio files that are incorrectly named, then match their covers and metadata.
- Refined the spacing on the Pro benefit cards and updated the Smart match description.

## New in 1.22.3

- The startup screen displays the subtitle “iPod多媒体内容管理助手” with clear spacing below the PodBuddy wordmark.

## New in 1.22.2

- **Import a whole music folder.** Add Music can now recognize the albums in a folder, with track counts and destinations shown before you confirm.
- **Choose what to add.** When a folder contains multiple albums, select the albums you want and set a cover for each one. Choose original folder names or suggested names.
- **Cover choices.** Use a local folder image or match a cover from several online sources.
- **Album details in a side panel.** Read a local album's tracks on the right, view a track's details and return to the album. Change Cover now offers a local image or an online match.
- Adding local music, podcasts, audiobooks or videos now shows whether files will be copied or moved, with their original and resulting paths.

## New in 1.22.0

- **A new PodBuddy.** A full-height glass sidebar, the new two-line PodBuddy wordmark,
  a darker interface and ten app-icon colorways — with light and dark themes.
- **CD-case cover flow.** Transparent CD cases with printed discs and spine art join
  Cover Flow, cover strip and stacked views for your music library.
- **Free trial and Pro activation.** Try Pro free for seven days; first activation
  needs internet and the license is verified on this Mac afterwards.
- **App updates.** Check for a new version from Settings → About.
- **Streaming content plugins.** Support for mainstream streaming content plugins; install,
  update or remove them in Settings.
- **A more flexible library.** Group music and cover grids by album, artist and more;
  podcasts, audiobooks, video and photos each have their own workspace.

See [CHANGELOG.md](CHANGELOG.md) for the full user-facing list.

## A closer look

<p align="center">
  <img src="https://podbuddyapp.com/assets/shots/music-grid-dark-20261223.png" width="900" alt="PodBuddy 1.22.6 dark local music library with cover grid, search, sorting and filters">
</p>
<p align="center"><sub>Your local library, podcast subscriptions and iPod music share one search, sort and layout system.</sub></p>

<p align="center">
  <img src="https://podbuddyapp.com/assets/shots/podcasts-dark-20261223.png" width="900" alt="PodBuddy 1.22.6 dark podcast management with subscriptions, show tiles and an episode list">
</p>
<p align="center"><sub>Podcast subscriptions with show covers, episode lists and one-click import to the iPod.</sub></p>

## What it does

- Local music library with cover grid, list, Cover Flow and CD-case layouts; search, sorting, filters and multi-select
- Tag editing for local files and iPod tracks; optional lyrics matching
- A player bar and top-bar mini player for music, podcasts and audiobooks; audiobook chapters can be viewed and jumped to
- Local music import with duplicate checks
- Format conversion: mp3, m4a, aiff and wav are copied as-is; lossless sources
  such as FLAC become 16-bit ALAC at up to 48 kHz; lossy sources such as OGG
  and Opus become AAC at 256 kbps. Original files are untouched.
- Optional metadata and embedded-artwork completion; existing tags are not
  overwritten
- Device library and playlist management: create, rename, delete, add and remove
- Podcasts with subscriptions, show artwork and episode lists; audiobooks, videos and photos
- Seven-day trash for deleted iPod files
- Backup and restore: device information, iTunesDB, playlists and artwork by
  default; music files are optional
- Library repair: clean files with no index entry, disconnect broken records
  and verify the database again

## Free and Pro

The free edition includes local content (music, podcasts, audiobooks, videos and photos), iPod management, and the cover grid and list views.

Pro adds the full artwork display set (Cover Flow, CD case, cover strip and stacked layouts) and mainstream streaming content plugin support for caching, conversion and import to the iPod. Try Pro free for seven days. There is no subscription.

## Important limits

- PodBuddy does not bypass account rights, paywalls or protected audio.
- Library repair is not data recovery and does not repair hardware damage.
- Only music you legally own should be used with the app.
- Back up before changing the library. Backups do not include music files by
  default.

## Guides

- [Put music on an iPod Classic from a Mac](https://podbuddyapp.com/guides/en/ipod-classic-mac-sync/)
- [Does the iPod Classic support FLAC?](https://podbuddyapp.com/guides/en/ipod-classic-flac-formats/)
- [Album artwork not showing](https://podbuddyapp.com/guides/en/ipod-classic-artwork/)
- [Library repair](https://podbuddyapp.com/guides/en/ipod-classic-repair/)
- [Backup and restore](https://podbuddyapp.com/guides/en/ipod-classic-backup/)
- [Choosing an iPod Classic manager](https://podbuddyapp.com/guides/en/ipod-classic-alternatives/)

## Feedback

Use [Issues](../../issues/new/choose) for reproducible bugs, compatibility
reports and feature requests. Do not upload personal music, account credentials
or other sensitive data. For device problems, include the iPod model, macOS
version, PodBuddy version, steps and the message on screen.

## License

PodBuddy is proprietary software. See [LICENSE](LICENSE) and
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Versions 1.0.0–1.4.0 were
released under the MIT License; the current license applies from 1.5.0 onward.

Not affiliated with Apple. iPod is a trademark of Apple Inc.
