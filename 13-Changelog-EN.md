# Changelog (English)

This page organizes ComiGo release history by version. It is based on the release notes published on GitHub Releases, with complete English summaries added where needed.

## v1.2.29 release preparation - Unreleased

- Updated the version to v1.2.29.
- Changed the repository root entrypoint to the no-tray build, suitable for CLI, Linux service, and Docker use.
- Changed the Docker image build to use ./cmd/comi so containers do not initialize the system tray.
- Added make release-check and make release-commands for pre-release validation and release command output.

## [v1.2.28](https://github.com/yumenaka/comigo/releases/tag/v1.2.28) - 2026-04-27

- Added the --base-path option for reverse proxy base paths such as /some/path.
- When omitted, ComiGo still serves from the site root.
- The Docker Compose sample shows how to deploy ComiGo under a subpath.

## [v1.2.26](https://github.com/yumenaka/comigo/releases/tag/v1.2.26) - 2026-04-26

- Added offline mode for reading local files directly in the browser.
- Files no longer need to be uploaded to a server; processing happens in the browser.
- The offline reader can be saved as a portable HTML page and used as a PWA.

## [v1.2.25](https://github.com/yumenaka/comigo/releases/tag/v1.2.25) - 2026-04-16

- Added synchronized page turning for scroll mode.
- Improved the settings page.
- Upgrade by running comi -u.

## [v1.2.24](https://github.com/yumenaka/comigo/releases/tag/v1.2.24) - 2026-03-25

- Released Terminal User Interface 1.0.
- Provides a more interactive entrypoint for terminal-based use.

## [v1.2.22](https://github.com/yumenaka/comigo/releases/tag/v1.2.22) - 2026-03-20

- Added version checking.
- Added a TUI interface.

## [v1.2.20](https://github.com/yumenaka/comigo/releases/tag/v1.2.20) - 2026-03-05

- Added a book search box to the right-side settings panel.
- Makes it easier to find books in large libraries.

## [v1.2.19](https://github.com/yumenaka/comigo/releases/tag/v1.2.19) - 2026-02-25

- Added support for custom themes.
- Started providing a DMG package for macOS.

## [v1.2.18](https://github.com/yumenaka/comigo/releases/tag/v1.2.18) - 2026-02-14

- Improved the web theme.
- Adjusted the color scheme for a more balanced appearance.

## [v1.2.17](https://github.com/yumenaka/comigo/releases/tag/v1.2.17) - 2026-02-08

- Added experimental support for remote libraries.
- Supports SFTP and SMB remote directories.
- Examples include sftp://user:pass@host:22/path and smb://guest@host:445/path.

## [v1.2.16](https://github.com/yumenaka/comigo/releases/tag/v1.2.16) - 2026-02-01

- Fixed an issue when adding a new library from the Windows context menu.
- Improved the initial interface.

## [v1.2.15](https://github.com/yumenaka/comigo/releases/tag/v1.2.15) - 2026-01-27

- Improved the server settings page.
- Related options are now grouped and collapsible.

## [v1.2.13](https://github.com/yumenaka/comigo/releases/tag/v1.2.13) - 2026-01-24

- Added manual bookmark creation.
- Added a reading history management page.
- Improved the upload page and related interactions.

## [v1.2.11](https://github.com/yumenaka/comigo/releases/tag/v1.2.11) - 2026-01-23

- Improved the reading history page.
- Added EPUB conversion.
- Added ZIP packaging.

## [v1.2.10](https://github.com/yumenaka/comigo/releases/tag/v1.2.10) - 2026-01-22

- Added real-time log display in the web UI.
- Fixed several minor issues.

## [v1.2.9](https://github.com/yumenaka/comigo/releases/tag/v1.2.9) - 2026-01-20

- Added a web player.
- Supports online audio and video playback.

## [v1.2.8](https://github.com/yumenaka/comigo/releases/tag/v1.2.8) - 2026-01-19

- Fixed the Windows icon.
- Fixed issues in Windows library management.

## [v1.2.6](https://github.com/yumenaka/comigo/releases/tag/v1.2.6) - 2026-01-14

- Added support for environment variable configuration.
- Added Docker images.
- Added Debian packages.

## [v1.2.4](https://github.com/yumenaka/comigo/releases/tag/v1.2.4) - 2026-01-12

- Added manual library scanning.
- Displays the number of books.
- Improved the page-turning interface.

## [v1.2.3](https://github.com/yumenaka/comigo/releases/tag/v1.2.3) - 2026-01-04

- Added a plugin system.
- Includes auto page turning, auto scrolling, and clock plugins.

## [v1.2.2](https://github.com/yumenaka/comigo/releases/tag/v1.2.2) - 2026-01-01

- Caches cover images to improve the experience with large libraries.
- Fixed a video file scanning bug.
- Improved the one-click install script and added a mainland China acceleration option.

## [v1.1.9](https://github.com/yumenaka/comigo/releases/tag/v1.1.9) - 2025-12-28

- Added reading history so users can quickly resume reading.
- Added scheduled automatic library scanning to find new or changed books.
- Unified the UI style and fixed installation script issues.

## [v1.1.7](https://github.com/yumenaka/comigo/releases/tag/v1.1.7) - 2025-12-15

- Skips already scanned files to speed up batch scanning.
- Fixed stale book data remaining after deleting a library.

## [v1.1.6](https://github.com/yumenaka/comigo/releases/tag/v1.1.6) - 2025-12-08

- Added system tray application support: comigo.exe on Windows and Comigo.app on macOS.
- The Windows tray can register and clean up context menu entries.
- Web page-turning mode now supports mouse wheel navigation.

## [v1.1.4](https://github.com/yumenaka/comigo/releases/tag/v1.1.4) - 2025-11-12

- Automatically saves and restores reading progress.
- Built-in Tailscale remote connection makes cross-device access easier.
- Improved multi-library batching, tab synchronization, hidden file handling, and slow-network loading behavior.

## [v1.0.3](https://github.com/yumenaka/comigo/releases/tag/v1.0.3) - 2025-05-06

- Rewrote page-flip reading mode with swipe turning and auto alignment.
- Overhauled the settings panel so changes take effect immediately.
- Added shortcuts, paged loading, and experimental static mode to scroll mode.
- Migrated from Vue to HTMX + Alpine.js and fixed many scanning-related issues.

## [v0.9.13](https://github.com/yumenaka/comigo/releases/tag/v0.9.13) - 2024-12-03

- Fixed a crash when scanning non-UTF-8 Zip files.

## [v0.9.12](https://github.com/yumenaka/comigo/releases/tag/v0.9.12) - 2024-12-01

- Deletes corresponding book records when files are removed.
- Redesigned upload so files go to the first available library.
- Fixed web cropping and page number display bugs.

## [v0.9.11.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.11.1) - 2024-08-25

- Fixed issue #40.
- Fixed EPUB total page count detection.

## [v0.9.10](https://github.com/yumenaka/comigo/releases/tag/v0.9.10) - 2024-08-18

- Comitia version.
- Published event-oriented introduction and download information.

## [v0.9.9_fix](https://github.com/yumenaka/comigo/releases/tag/v0.9.9_fix) - 2024-08-12

- Fixed incomplete book display on the bookshelf.

## [v0.9.8beta2](https://github.com/yumenaka/comigo/releases/tag/v0.9.8beta2) - 2024-03-02

- Fixed the upload folder not being rescanned after file upload.

## [v0.9.8beta1](https://github.com/yumenaka/comigo/releases/tag/v0.9.8beta1) - 2024-02-24

- Added support for image-only PDF files.
- Scroll mode supports infinite scrolling or paged loading.

## [v0.9.7-1](https://github.com/yumenaka/comigo/releases/tag/v0.9.7-1) - 2024-01-10

- Fixed needing an extra button tap to return to the top level of the bookshelf.

## [v0.9.7](https://github.com/yumenaka/comigo/releases/tag/v0.9.7) - 2023-12-29

- Added quick switching to the next chapter from the top or bottom of the reader.
- Improved server settings so configuration can be saved on the server.
- Improved UI and icons, and added English and Japanese tooltip translations.
- Fixed EPUB ordering, back navigation, comi --config, and crashes after adding paths from settings.

## [v0.9.5](https://github.com/yumenaka/comigo/releases/tag/v0.9.5) - 2023-09-15

- Added web support for adding libraries and editing server configuration.
- Fixed several bugs.
- Changed cross-page matching and remembers scroll position when returning to the bookshelf.

## [v0.9.4](https://github.com/yumenaka/comigo/releases/tag/v0.9.4) - 2023-07-20

- Improved configuration hot reload.
- Fixed login page bugs.

## [v0.9.3](https://github.com/yumenaka/comigo/releases/tag/v0.9.3) - 2023-07-18

- Fixed bookshelf sorting bugs.

## [v0.9.2.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.2.1) - 2023-06-26

- Added a new bookshelf display mode.
- Fixed several bugs.

## [v0.9.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.1) - 2023-06-17

- Fixed Japanese locale errors.
- Changed username/password login to a JWT implementation.
- Includes a test fix for issue #25; some new features were still incomplete.

## [v0.9.0](https://github.com/yumenaka/comigo/releases/tag/v0.9.0) - 2022-12-13

- Reads EPUB OPF settings by default and reorders images.
- Scroll mode supports custom margins.
- Fixed several bugs.

## [v0.8.9](https://github.com/yumenaka/comigo/releases/tag/v0.8.9) - 2022-07-24

- Added cross-device synchronization so a phone can act as a remote control.
- Added file upload.
- Added Windows context menu support.
- Improved scroll mode, server status display, and top-right shortcut icons.
- Simplified book title display and fixed Linux issues.

## [v0.8.2](https://github.com/yumenaka/comigo/releases/tag/v0.8.2) - 2022-06-16

- Added a fullscreen toggle button to the settings page.
- Fixed several bugs.

## [v0.8.1](https://github.com/yumenaka/comigo/releases/tag/v0.8.1) - 2022-06-15

- Added reordering for books and bookshelves by filename, modified time, and file size in ascending or descending order.
- Can save scan data in SQLite to avoid repeated scanning.
- Supports PDF and MP4 files, mainly by opening them in the browser.

## [v0.7.3](https://github.com/yumenaka/comigo/releases/tag/v0.7.3) - 2022-04-09

- Added QR code to the web UI and made the settings area square.
- Added GIF support.
- Fixed edge cropping and black-and-white conversion errors when web cache is enabled.

## [v0.7.2](https://github.com/yumenaka/comigo/releases/tag/v0.7.2) - 2022-04-04

- Added caching for already-read images.
- Fixed crashes when scanning or displaying many files.

## [v0.7.1](https://github.com/yumenaka/comigo/releases/tag/v0.7.1) - 2022-03-30

- Optimized reading logic and removed the decompression step.
- Added a bookshelf for reading multiple books online.
- Added auto edge cropping, black-and-white mode, background color settings, and more.
- Added a Windows ARM64 build and fixed several bugs.

## [v0.6.0](https://github.com/yumenaka/comigo/releases/tag/v0.6.0) - 2021-12-25

- Upgraded to Vue 3.0.
- Improved appearance and usability.

## [v0.5.0](https://github.com/yumenaka/comigo/releases/tag/v0.5.0) - 2021-12-09

- Fixed bugs.
- Added support for more systems.

## [v0.4.5](https://github.com/yumenaka/comigo/releases/tag/v0.4.5) - 2021-12-06

- Added a new maid icon.
- Added support for .cbr and .cbz files.
- Can specify Zip file encoding and the temporary image extraction folder.

## [v0.4.4](https://github.com/yumenaka/comigo/releases/tag/v0.4.4) - 2021-04-07

- Changed temporary file cache settings.

## [v0.4.3](https://github.com/yumenaka/comigo/releases/tag/v0.4.3) - 2021-02-17

- Added web-side selection of reading templates.

## [v0.4.2](https://github.com/yumenaka/comigo/releases/tag/v0.4.2) - 2021-02-07

- Fixed several command-line issues.

## [v0.4.1](https://github.com/yumenaka/comigo/releases/tag/v0.4.1) - 2021-01-27

- Added internationalization with Chinese, Japanese, and English support.
- Added web reading templates such as scroll, double-page, single-page, and sketch modes.
- Limited thread usage and fixed several bugs.

## [v0.3.0](https://github.com/yumenaka/comigo/releases/tag/v0.3.0) - 2021-01-14

- Improved command-line display and fixed bugs.
- Added initial multi-language support.
- Updated Go to 1.16 beta.

## [v0.2.3](https://github.com/yumenaka/comigo/releases/tag/v0.2.3) - 2020-10-23

- Analyzes image resolution on the server by default.

## [v0.2.2](https://github.com/yumenaka/comigo/releases/tag/v0.2.2) - 2020-09-02

- Analyzes image resolution in the web UI and improves startup speed.
- Improved image analysis speed.
- Supports custom domains for reading links.

## [v0.2.1](https://github.com/yumenaka/comigo/releases/tag/v0.2.1) - 2020-08-16

- Maintenance release.

## [v0.2.0](https://github.com/yumenaka/comigo/releases/tag/v0.2.0) - 2020-08-15

- First release.
