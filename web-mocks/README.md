# Clara — A feeling for sound

A dependency-free, clickable web direction for Clara. The native JUCE application is unchanged.

## Open the concept

Open `index.html` directly in a modern browser, or serve it from the repository root:

```sh
python3 -m http.server 4173 --bind 0.0.0.0 --directory web-mocks
```

Then visit <http://localhost:4173>. No package installation or build step is needed.

## Three connected mockups

- **Listening room** (`#listen`): an expressive simulated emotional state, three internal signals, audio features, and a suggested queue.
- **Music memory** (`#memory`): feeling-led collections, search, filtering, and saved tracks.
- **Session insights** (`#insights`): illustrative signal histories and session reflections.

The visual direction pairs a forest-green listening space with warm paper, editorial serif headings, and botanical line art. It keeps the original application's music memory, audio telemetry, and simulated neurochemical responses, but gives them a quieter, more approachable hierarchy.

## Interactive scope

Navigation, play/pause, seeking, previous/next, track previews, favorites, collection filters, search, the session selector, explanatory dialogs, and adding a sample track work locally. Playback is a **silent visual simulation**. All data resets on reload; no audio is played, no files are uploaded, and no account or network request is required. The named artist tracks are illustrative library entries; no recordings or album artwork are bundled. The geometric artwork is original SVG.

All signal values, charts, audio features, and sessions are fixtures, not outputs from the C++ engine. The emotional language describes **Clara's simulated state**, never a user's biological or psychological state. Browser audio analysis, local file handling, persistence, and a connection to the native engine are future implementation work, not part of these mocks.

Layouts adapt from mobile to desktop, use keyboard-accessible native controls and labeled dialogs, and respect reduced-motion preferences. Fonts and illustrations are embedded or system-provided, so the concept also works offline.
