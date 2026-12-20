# ♫ Music Bingo — Manager, Card Generator, LyricSync & LRC Manager

A feature-rich, browser-based Music Bingo hosting suite, custom Bingo card generator, karaoke lyric synchronizer, and bulk LRC lyric manager. Load local MP3 folders, manage game sessions with automatic ID3 tag reading, sync real-time karaoke lyrics, fetch `.lrc` files from LRCLIB, and generate printable or mobile-shareable Bingo cards via QR codes.

🔗 **Live Demo:** [https://richardtruong0123.github.io/MusicBingo/](https://richardtruong0123.github.io/MusicBingo/)

---

## ✨ Implemented Features & Capabilities

### 🌙 Dark & Light Theme Support
* **Theme Toggle Switch:** Instantly switch between light and dark modes with a dedicated header button.
* **Persistent Preference:** Automatically remembers your theme preference using `localStorage` and respects system color scheme preferences.

### ⌨️ Keyboard Shortcuts & Navigation Tooltips
* **Tab Hotkeys:** Quickly jump between tabs using number keys <kbd>1</kbd> (Song Manager), <kbd>2</kbd> (Bingo Cards Generator), <kbd>3</kbd> (LyricSync Studio), and <kbd>4</kbd> (LRC Manager). Hover tooltips on every tab display the assigned hotkey.
* **LyricSync Hotkeys:** Press <kbd>L</kbd> to toggle **Lyric Sync Only** full-width mode, <kbd>Space</kbd> to Play/Pause, <kbd>←</kbd> / <kbd>→</kbd> to seek 3 seconds, and <kbd>T</kbd> to stamp the current line timestamp in the Syncer Editor.

### 🎵 Song Manager & Live Player
* **Local Folder Loading:** Import an entire folder of `.mp3` files directly into your browser without uploading files to external servers.
* **Automatic ID3 Tag Parsing:** Uses `jsmediatags` to read embedded MP3 metadata and display tracks cleanly as **`Title — Artist`** (with automatic fallback to cleaned filenames if tags are missing).
* **Shuffle & Play:** Randomly selects a track from your available pool, starts playing it immediately, and moves it to your **Selected / Played** list so you never call the same song twice.
* **Live Search & List Management:** Quickly filter available songs, move tracks manually between *Available* and *Selected* lists, send the active track straight to LyricSync Studio, or export your played tracklist to a `.txt` file.

### 🎲 Bingo Card Generator & QR Sharing
* **Flexible Grid Sizes:** Generate **$3 \times 3$**, **$4 \times 4$**, or standard **$5 \times 5$** Bingo cards.
* **Custom Pool Selection:** Build cards from **All Loaded Songs** or **Selected Songs Only**.
* **Custom Branding & Free Space:** Personalize the card header title and toggle the center **FREE SPACE (`★`)** on odd-sized grids.
* **Editable & Persistent Card Labels:** Rename individual cards inline (e.g., player names or table numbers); labels automatically persist via `localStorage` and update printable outputs and QR share links.
* **Live Cell Highlighting:** Played/selected songs are automatically highlighted across generated cards during your session.
* **Batch Generation:** Create up to 50 randomized, unique cards at once.
* **Digital QR Sharing & Print Support:** Every card includes a QR code and direct link so players can open interactive digital versions on their phones. Built-in `@media print` styling formats physical cards cleanly for printing.

### 🎤 LyricSync Studio
* **Karaoke Mode & Dual Visualizer:** Features a real-time Web Audio API canvas with toggleable **Spectrum Analyzer** and **Time-Domain Waveform** modes, seekable progress bar, playback speed controls ($0.75\text{x}$–$1.5\text{x}$), and auto-scrolling karaoke lyrics.
* **Lyric Sync Only Mode:** Toggle a distraction-free, full-width karaoke layout with enlarged typography and a quick Play/Pause control.
* **Live Sync Offset Preview & Time-Shift Tool:** Drag the real-time offset slider ($-5\text{s}$ to $+5\text{s}$) to preview lyric timing adjustments on the fly, then **Bake Offset** to apply permanently. The Syncer Editor also includes quick-shift buttons ($-2.0\text{s}$, $-500\text{ms}$, $+500\text{ms}$, $+2.0\text{s}$) and a custom millisecond shifter.
* **Auto-Pairing & Embedded ID3 Lyrics:** Automatically pairs loaded MP3s with matching `.lrc` / `.txt` files from your folder and extracts embedded `USLT` ID3 lyrics when present.
* **Lyric Syncer Editor Studio:** Paste plain lyrics and press <kbd>T</kbd> or click **Stamp Current Line** while music plays to stamp exact `[mm:ss.xx]` timing tags and export `.lrc` files.
* **Built-in Synthesizer Demo:** Includes a built-in synthwave demo track and lyric set so you can test LyricSync instantly without loading an MP3 folder.

### 📑 LRC Manager & LRCLIB Bulk Search
* **Automatic `.lrc` Detection:** Automatically detects existing `.lrc` files when loading a local folder and registers them in memory.
* **Bulk LRCLIB Integration:** Searches [LRCLIB](https://lrclib.net/) automatically for missing tracks, intelligently skipping songs that already have local `.lrc` files. Supports **Refetch** and inline **Preview** for individual tracks.
* **Batch & Individual Exports:** Save fetched lyrics directly back to your song folder using the File System Access API (and sync them immediately in LyricSync) or download them in bulk via ZIP.

### 🔒 Privacy First
* **100% Client-Side Execution:** All audio playback, ID3 tag parsing, lyric synchronization, and QR code generation happen locally in your browser. Lyrics are only fetched when you explicitly query LRCLIB.

---

## 💡 Nice to Have (Future Roadmap)

Here are the planned features and enhancements slated for future implementation:

1. **Game Session & Winner Verification (Bingo Card Validator)**
   * Allow hosts to input the exact sequence of called songs and instantly verify whether a player's card (via Card ID or QR scan) contains a valid winning bingo (horizontal, vertical, diagonal, or four corners).
2. **Built-In Streaming Audio Previews (Spotify / YouTube API)**
   * Supplement local MP3 folders with optional streaming audio search integration to preview tracks or fetch missing album artwork on the fly.
3. **Custom Bingo Card Theme & Color Customizer**
   * Add options in the Bingo Cards Generator to select custom color palettes (e.g., Neon Synthwave, Retro Vinyl, Holiday) and upload event logos for branded printouts.

---

## 🚀 How to Use

1. **Open the App:** Visit [https://richardtruong0123.github.io/MusicBingo/](https://richardtruong0123.github.io/MusicBingo/).
2. **Load Your Music:** Click **Choose MP3 Folder** in the Song Manager tab and select a directory containing your MP3 tracks (and any existing `.lrc` files).
3. **Generate Cards:**
   * Switch to the **Bingo Cards Generator** tab (<kbd>2</kbd>).
   * Choose your **Grid Size**, **Quantity of Cards**, **Song Pool Source**, and **Header Title**.
   * Click **Generate Cards**, customize card labels if desired, and either print physical copies or share mobile QR codes.
4. **Host & Sync:**
   * Use **Song Manager** (<kbd>1</kbd>) to call songs or send tracks to **LyricSync Studio** (<kbd>3</kbd>) for karaoke display.
   * Use **LRC Manager** (<kbd>4</kbd>) to automatically find, preview, refetch, and save synced lyrics for your entire library.

---

## 🛠️ Built With
* **HTML5 / CSS3 / Vanilla JavaScript** (Single-file architecture with Tailwind CSS)
* [jsmediatags](https://github.com/aadsm/jsmediatags) — Client-side ID3 metadata reader
* [QRCode.js](https://github.com/davidshimjs/qrcodejs) — Client-side QR code generator
* [JSZip](https://stuk.github.io/jszip/) — Client-side ZIP bundle generator