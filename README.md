

# 📻 Akashvani Beats

A static, single-page **retro Indian radio–style player** for YouTube playlists — built with plain HTML, CSS, and JavaScript, no frameworks, no build step.

🔗 **Live site:** [chetanmauth.github.io/Akashvani-Beats](https://chetanmauth.github.io/Akashvani-Beats/)

---

## ✨ Features

- 🎵 Plays any YouTube playlist end-to-end using the YouTube IFrame Player API
- ⏯️ Minimal controls only — **Previous · Play/Pause · Next** (no seek, no volume, no shuffle)
- 🖼️ Rotating vinyl-style disc that displays the current track's album art (YouTube thumbnail), spinning while playing
- 📊 Visual-only progress bar with a live time readout — not draggable, radio-dial style
- 🎚️ Small animated retro visualizer bar
- 🌐 Floating background words in multiple Indian regional scripts (Hindi, Tamil, Telugu, Bengali, Kannada, Malayalam, Gujarati, Punjabi, Urdu)
- 🎨 Full retro-Indian aesthetic — sunburst rays, halftone grain, mustard/terracotta/teal palette, cassette-deck styled control bar
- 📱 Fixed, non-scrollable viewport — works as a self-contained "now playing" screen on desktop and mobile

## 🚀 Usage

1. Open the [live site](https://chetanmauth.github.io/Akashvani-Beats/)
2. Tap **Tune In** to start playback (required once due to browser autoplay policies)
3. Use **Peechhe / Bajao / Aage** to go back, play or pause, and skip forward

## 🔧 Changing the playlist

Open `index.html` and edit this line near the top of the `<script>` block:

```js
const PLAYLIST_ID = "YOUR PLAYLIST ID";
```

Replace it with any public YouTube playlist ID (the part after `list=` in a YouTube playlist URL).

## ⚠️ Important note

This site **must be served over `https://` or `http://`** (e.g. via GitHub Pages, Netlify, or a local dev server). Opening `index.html` directly from your file system (`file://`) will **not** work — YouTube's embedded player blocks playback under the `file://` origin.

## 🛠️ Tech

- Single `index.html` file — HTML, CSS, and vanilla JavaScript
- [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference)
- Google Fonts: Baloo 2, Teko, Arvo, and Noto Sans/Nastaliq scripts for regional languages
- No build tools, no dependencies, no backend

## 📄 License

Free to use and modify.
