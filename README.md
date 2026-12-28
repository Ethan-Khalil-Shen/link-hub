# Imperial Hub

<p align="center"><em>A frosted-glass panel of quick links on your Mac desktop.</em></p>

<p align="center">
  <img alt="Platform: macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-black">
  <img alt="Native SwiftUI and AppKit" src="https://img.shields.io/badge/Native-SwiftUI%20%2B%20AppKit-orange">
  <img alt="License: All rights reserved" src="https://img.shields.io/badge/License-All%20Rights%20Reserved-lightgrey">
</p>

> **About this repository.** This is the official showcase, documentation, release and feedback repository for Imperial Hub. The application's source code is private and proprietary and is not included here.

> [TODO: add screenshot] — the desktop link panel and the manager window.

Imperial Hub is a native macOS menu bar app, built with SwiftUI and AppKit. It places a frosted-glass panel of grouped shortcut links on the desktop, so frequently used websites open with a single click. The panel stays on the desktop, behind all windows, so it never covers what you are working on. It does not require Accessibility, Screen Recording or any other system permission.

## Features

**Desktop panel**
- A translucent frosted-glass link panel that lives on the desktop, behind all windows, and appears on every Space. On macOS 26 it can optionally use Liquid Glass instead (off by default).
- Links are arranged in groups. Click a link to open it in your default browser; hovering shows its full name and URL.
- Starts automatically and appears by default in the top-left corner of the main display.

**Collapse**
- Collapse the panel to just its title row. It animates down to sit above the nearest companion panel below it (such as Status Hub or Weekly Plan), or above the Dock if there is none, and returns to its original position when expanded.

**Layout and editing**
- Edit mode lets you drag the panel and resize it from any edge or corner. It snaps 14 pt from screen edges and 12 pt from neighbouring panels, like the system's desktop widgets.
- The Layout section of the manager window adjusts position and size numerically, offers quick positions, display selection and edge distance.
- **Bring to front temporarily:** ⌃⌥⌘H, or the menu bar menu, floats the panel above all windows without moving it.
- Remembers which display the panel is on. If that display is disconnected, the panel moves temporarily to the main display and returns when it is reconnected.

**Editing links**
- Right-click a link or group name to edit its name, emoji, URL or group directly on the panel, with a live preview.
- Drag a URL from the browser onto the panel, or onto a group in the manager window, to create a new link.
- The manager window's link manager supports creating, deleting, renaming, reordering, hiding and searching groups and links, plus notes.

**Appearance and settings**
- Appearance: title, theme, material, opacity, font size and other dimensions.
- General: launch at login, shortcuts, configuration import/export and backups, and version information.
- Menu bar icon: open the manager window, show or hide the panel, unlock the layout, and more.

**Works with StatusHub**
- When [StatusHub](https://github.com/Ethan-Khalil-Shen/status-hub) is running, the menu bar icon is also shown on the StatusHub panel and hidden from the menu bar by default.

**Configuration and backups**
- The configuration file can be edited by hand and is reloaded automatically when saved.
- Automatic backups are made at launch, before deleting a group and before importing, keeping the most recent 5 copies.

## Requirements

- macOS 14 or later. Liquid Glass requires macOS 26 or later.

## Download

> [TODO: add download link] — release builds will be published on this repository's Releases page.

## Feedback

Found a bug or have an idea? Please [open an issue](https://github.com/Ethan-Khalil-Shen/imperial-hub/issues/new/choose).

## License

Copyright (c) 2026 Ethan Khalil Shen. All rights reserved. See [LICENSE](LICENSE).

For commercial licensing enquiries, please get in touch via [LinkedIn](https://www.linkedin.com/in/ethan-shen-b1aa07395/) or [ethankshen.com](https://ethankshen.com).
