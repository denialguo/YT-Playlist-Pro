<div align="center">
  <img src="icon128.png" width="96" alt="Playlist Pro for YouTube icon">
  <h1>Playlist Pro for YouTube</h1>
  <p>A better playlist editor for YouTube: multi-select, drag-and-drop reordering, bulk actions, and persistent saves.</p>

  <a href="https://chromewebstore.google.com/detail/playlist-pro-for-youtube/pfpppmlfbknnnhabihbffcmajgbogkeb"><img src="https://img.shields.io/badge/Chrome_Web_Store-Install-4285F4?logo=googlechrome&logoColor=white" alt="Install from Chrome Web Store"></a>
  <img src="https://img.shields.io/badge/Manifest-V3-34A853" alt="Manifest V3">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=111" alt="Vanilla JavaScript">
</div>

## Why I built it

YouTube playlists are fine for watching videos, but awkward for reorganizing them. Playlist Pro replaces the native playlist list with a denser, desktop-style editor designed for actually managing large playlists.

## Features

- **Multi-select** playlist entries with checkbox, Ctrl/Cmd, and Shift selection.
- **Drag and drop** one video or an entire selected group while preserving relative order.
- **Bulk actions** to move selected videos to the top or bottom, remove them, or clear selection.
- **Edge auto-scroll** while dragging through long playlists.
- **Optimistic updates** so reorders render immediately, with automatic rollback if YouTube rejects the write.
- **Full-playlist loading** through continuation tokens instead of stopping at the first batch of videos.
- **Owner-aware UI**: editing controls only appear when YouTube exposes the identifiers required to modify the playlist.
- **Fallback to YouTube's original list** if the custom interface cannot mount safely.

## How it works

Playlist Pro runs as a Manifest V3 content script in YouTube's **MAIN world**. That gives it access to page-owned configuration such as `ytcfg` and `ytInitialData`, but also means it inherits YouTube's CSP and Trusted Types restrictions.

Because Trusted Types prevents the usual string-based `innerHTML` workflow, the custom interface is built with DOM APIs such as `createElement`, `textContent`, and `replaceChildren`.

### Reading playlists

The extension reads the initial playlist state from YouTube's page data when possible and falls back to the internal InnerTube `browse` endpoint when fresh data is needed. It follows continuation tokens until the complete playlist has been loaded.

### Writing changes

Playlist edits are sent through YouTube's internal `browse/edit_playlist` endpoint. For authenticated writes, the extension reconstructs the same SAPISID-based authorization hashes used by YouTube's web frontend and includes the current account/session context.

For drag-and-drop reordering, the UI first computes the new array locally and renders it immediately. It then translates that change into YouTube move actions. If the request fails, the previous array is restored and the UI re-renders.

## Architecture

```text
YouTube playlist page
        |
        v
  ytInitialData / InnerTube browse
        |
        v
 normalized playlist state
        |
        +--> custom multi-select UI
        |
        +--> local reorder / optimistic render
                    |
                    v
          browse/edit_playlist
                    |
             success / rollback
```

The entire extension is intentionally dependency-free, because the core implementation lives in a single content script plus CSS.

## Tech

`JavaScript` · `Chrome Extensions / Manifest V3` · `DOM APIs` · `YouTube InnerTube` · `Fetch API` · `Web Crypto` · `Trusted Types-aware UI`

## Install locally

1. Clone this repository.
2. Open `chrome://extensions`.
3. Enable **Developer mode**.
4. Choose **Load unpacked** and select this repository.
5. Open a YouTube playlist page.

Or install the published version from the [Chrome Web Store](https://chromewebstore.google.com/detail/playlist-pro-for-youtube/pfpppmlfbknnnhabihbffcmajgbogkeb).

> **Note:** Playlist Pro integrates with YouTube's private web APIs, which can change without notice. If YouTube changes its internal response shapes or edit endpoints, the extension will potentially need an update :/. I will definitely try to keep it updated though, so please don't review-bomb me while it's down!! 

---

Part of [**Daniel's QOL**](https://github.com/denialguo/Daniel-s-QOL), a collection of 9 published Chrome extensions.
