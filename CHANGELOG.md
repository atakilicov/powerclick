# Changelog

All notable changes to PowerClick, newest first. Versions and dates follow the Mac App Store version history. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.5.1] - 2026-11-30

### Added

- PowerClick file actions in cloud folders through Finder's Services menu.
- PDF-to-Markdown conversion.
- Select which editors are shown for each supported file type.
- Fifteen additional localizations; 38 in total in the release notes.

### Changed

- The Discord compression target is now 20 MB.
- Help and Support are available from the menu bar and Settings.

### Fixed

- Settings controls, including Add Folder, on macOS 13 through 15.
- Upside-down text in PDFs converted from documents.

Source: [Mac App Store version history](https://apps.apple.com/us/app/powerclick-right-click-toolbox/id6762026455).

## [2.5.0] - 2026-10-21

### Added

- Convert from the Finder right-click menu. Photos (HEIC, PNG, WebP, AVIF, TIFF, GIF, BMP, PSD, camera RAW) to JPEG, PNG, HEIC, AVIF, TIFF, GIF, BMP or WebP. Any image to an ICO or ICNS app icon. Video (MOV, MP4, M4V, AVI) to MP4 in H.264 or HEVC at 1080p or 720p, to an animated GIF, or to just the audio. Audio (MP3, WAV, AIFF, FLAC, OGG, Opus, M4A) to AAC, Apple Lossless, FLAC, WAV or Opus. Word, RTF, OpenDocument, HTML and text into each other or into PDF. Markdown to PDF, HTML or Word. PDF to images or text.
- Compress for sharing: shrink videos, photos and PDFs to fit Discord (10 MB), email (25 MB), or to half their size.
- QR toolkit. Scan QR on Screen from ShortClick or a shortcut: drag around a code, click one, or press Return for all of them (macOS 14 or later; works on external displays). Read QR & Barcodes in images and PDFs. Wi-Fi, contact and event codes are understood. Links are checked on your Mac for phishing tricks. Create QR codes for links, text or Wi-Fi and save them as PNG.
- Translate selected text from Services > Translate with PowerClick, then copy the translation (macOS 15 or later, Apple's on-device Translation).
- Transcribe audio and video to a text file, subtitles (.srt) or the clipboard (macOS 26 or later, Apple's on-device speech models).
- Background jobs: conversions, compression, large copies and transcriptions run in the background with progress and Cancel in the menu bar.
- Ten new languages: Polish, Czech, Ukrainian, Hungarian, Romanian, Greek, Swedish, Danish, Norwegian and Portuguese (Portugal), for 23 in total.

### Changed

- New File from Clipboard picks the file type from the content: .json, .csv, .md, .html, .webloc, .txt or .png.
- Undo Last Action moves files to the Trash instead of deleting them, leaves alone anything you edited since, and expires after 24 hours.
- Copy To and Move To no longer freeze the app on large copies.

### Removed

- Window snapping (ShortClick's Windows ring), auto-paste of snippets, and picking a Shortcut from a list. They relied on sandbox exceptions that the Mac App Store no longer allows. Snippets are copied for you to paste with ⌘V, and automations run a Shortcut by its name.
- The Command + Shift + right-click trigger for ShortClick, which needed Input Monitoring. The ring opens from your keyboard shortcut; hold the shortcut, point at an item and release to pick it.

### Fixed

- PowerClick shows a message inside the app when notifications are turned off, instead of finishing silently.
- Many translation and stability fixes.

## [2.2.0] - 2026-07-26

### Added

- Appearance settings in Settings > Appearance: Light, Dark or Auto. Auto follows your macOS setting, including the automatic switch at sunset. Your choice applies to the dashboard and the menu bar popover, and never changes your system appearance.
- Nine theme colors, applied across the whole app: Multicolor (follows your system accent color), Blue, Purple, Pink, Red, Orange, Yellow, Green and Graphite.
- A Clear or Tinted Liquid Glass look. On macOS 26 this uses the native Liquid Glass material.

### Changed

- Better contrast and readability in Light mode. Card materials, separators, captions and text on colored fills were reworked so they read well in both appearances.

### Fixed

- Missing translations filled in across all 13 languages. Four Finder menu labels no longer fall back to raw keys, and missing strings were restored in Spanish, French, Dutch and Portuguese.

## [2.0.2] - 2026-07-22

### Fixed

- Minor bug fixes.

## [2.0.1] - 2026-06-28

### Fixed

- A performance issue. The dashboard layout was simplified and redundant view work removed, for smoother scrolling.
- Snippet and clipboard rows in the menu bar popover now size consistently.
- Missing Italian translations.

## [2.0.0] - 2026-06-26

### Added

- Cloud folder support for iCloud Drive, Dropbox, Google Drive, OneDrive, Box and other folders you grant access to. Grant access once and PowerClick remembers it.
- Open in Editor, to open selected files and folders in VS Code and other supported editors.
- Batch Rename with prefix, suffix, lowercase, uppercase, title case, kebab-case, snake_case, date prefix, sequence numbers, whitespace cleanup and more. Save presets and reuse recent ones.
- Copy To, with favorite folders and recent destinations.
- Access to multiple folders instead of a single granted folder.
- Undo Last Action for supported move and rename operations.
- Quick File Info, to copy file names, paths, extensions, sizes, dates and image dimensions.
- 6 new languages: Italian, Japanese, Korean, Russian, Simplified Chinese and Traditional Chinese, for 13 in total.

### Changed

- Move To now offers favorite folders and recent destinations. If an item with the same name already exists, choose Replace or Keep Both.
- Redesigned app interface with clearer sections and smoother interactions.
- Better organized Finder menu with clearer action labels.
- Improved performance, sandbox access handling and overall reliability.

## [1.1.0] - 2026-04-30

### Added

- "Cut with PowerClick" and "Move Here", to move files and folders within Finder.
- Create PNG files from images or screenshots on your clipboard.
- The Menu Editor can now edit existing custom items, and has a new icon picker.
- Localization in 7 languages: English, Spanish, German, French, Portuguese, Turkish and Dutch.

### Changed

- Redesigned the Settings window into clearer categories: Finder, Clipboard, Appearance and About.
- New File from Clipboard now handles both text and images.
- Performance improvements, better sandbox access handling and clearer Finder menu labels.

## [1.0.1] - 2026-04-24

### Changed

- General performance improvements.

### Fixed

- More reliable file creation from the Finder extension.
- More stable sandbox access, using secure folder bookmarks so granted folders stay available.
- The clipboard history toggle could show the wrong state.

## [1.0] - 2026-04-24

### Added

- First release on the Mac App Store, with New File templates, clipboard history, a snippet library and Finder right-click tools.

[2.5.1]: https://github.com/atakilicov/powerclick/releases/tag/v2.5.1
[2.5.0]: https://github.com/atakilicov/powerclick/releases/tag/v2.5.0
[2.2.0]: https://github.com/atakilicov/powerclick/releases/tag/v2.2.0
[2.0.2]: https://github.com/atakilicov/powerclick/releases/tag/v2.0.2
[2.0.1]: https://github.com/atakilicov/powerclick/releases/tag/v2.0.1
[2.0.0]: https://github.com/atakilicov/powerclick/releases/tag/v2.0.0
[1.1.0]: https://github.com/atakilicov/powerclick/releases/tag/v1.1.0
[1.0.1]: https://github.com/atakilicov/powerclick/releases/tag/v1.0.1
[1.0]: https://github.com/atakilicov/powerclick/releases/tag/v1.0
