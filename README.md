# Pad Player

**A free, offline-ready ambient pad player for worship teams and musicians.**
Warm string-ensemble pads, generated live on your device. No streaming, no subscription, no account.

**[▶ Open the app](https://marcuspee.github.io/string-pads)**


<p align="center"><img src="string-pads.png" alt="Pad Player" width="640"></p>


---
## Using it

### In the browser
Open **https://marcuspee.github.io/string-pads** and tap a key.

### Install it as an app (recommended for performance use)
Installing lets it run full-screen and offline.

| Device | How to install |
| --- | --- |
| **iPhone / iPad** (Safari) | Tap **Share → Add to Home Screen** |
| **Android** (Chrome) | Open the menu and choose **Install app** (or **Add to Home screen**) |
| **Desktop** (Chrome / Edge) | Click the **install icon** at the right of the address bar |

> Open the app once while online so it can save itself. After that it works with no connection.

## Why this exists

Our church uses an old iPhone as a playback device for ambient pads underneath the keys during worship. We wanted to stop paying for a service just to play pads, and to stop relying on Spotify or YouTube streams. We also wanted something quick enough to change sounds between songs without fumbling.

So this is a small, free pad player that does exactly that. It is free for any church or musician who wants to add a layer of music to their set.

## Features

- **On-device audio.** Every sound is synthesised in your browser. Nothing is streamed or downloaded, so there are no ads, no buffering and no dropouts from bad Wi-Fi.
- **All 12 keys.** Tap a key to start a pad and tap it again to release. Moving between keys crossfades smoothly rather than cutting.
- **Shape your sound.**
  - **Volume** sets the overall level.
  - **Tone** runs from warm and velvety to bright and open.
  - **Motion** runs from still to slowly evolving.
  - **Octave** shifts the pad down or up by one octave.
- **Six presets.** Dial in a key and sound during rehearsal, then hold a slot to save it. Tap a slot to recall it, and the sound glides to the new settings instead of jumping.
- **Fade out.** One button (or the spacebar) fades the pad away over four seconds.
- **Works offline.** Install it once and it runs with no connection.
- **Private by design.** Settings and presets are stored on your device only. No tracking and no server.


### Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Play / release a key | Tap the key | `A W S E D F T G Y H U J` (a piano-style layout, `A` = C) |
| Fade out | **Fade out** button | `Space` |
| Save a preset | **Hold** a Memory slot | Hold the slot (or `Shift` + `Enter` on a focused slot) |
| Recall a preset | **Tap** a Memory slot | `Enter` on a focused slot |
| Clear a preset | Tap the **×** on the slot | — |

**Suggested workflow:** during rehearsal, play a key, adjust Tone and Motion until it sits right in the mix, then hold a slot to save it. Order your slots by song, and during the set just tap the next slot between songs.

## How it works

Pad Player is a **single-page Progressive Web App** written in plain HTML, CSS and JavaScript. It has no framework, no build step and no dependencies.

| Piece | What it does |
| --- | --- |
| **Sound engine** (Web Audio API) | Each note is a small string ensemble of cellos, violas and first and second violins. Every section is made of several slightly detuned oscillators using a softened waveform. Gentle vibrato, slow pitch drift and a touch of filtered noise add the bowed, organic feel. |
| **Signal chain** | Voices go through filters (the Tone control), a slow swell (Motion), a three-voice stereo chorus for the "ensemble" width, a dark concert-hall convolution reverb and a compressor. |
| **Smooth transitions** | Key changes, octave shifts and preset recalls use equal-power crossfades. Tone and Motion glide over several seconds to avoid audible jumps. |
| **Presets and settings** | Saved to the browser's `localStorage`, so they stay on the device and survive restarts. |
| **Offline support** | A service worker caches the app so it opens without a connection. It tries the network first, so updates arrive when you're online. |
| **Installable** | A web app manifest lets it install to the home screen and run full-screen. |
| **Performance-minded details** | Keeps the screen awake while a pad is sounding, plays through the iPhone silent switch, and limits overlapping fade-outs to stay light on older phones. |

### Project layout

```
├── index.html             # The whole app: UI, styles and audio engine
├── sw.js                  # Service worker (offline caching)
├── manifest.webmanifest   # PWA manifest (name, icons, display mode)
└── README.md
```

### Run it locally

There is nothing to build. Serve the folder over HTTP (service workers need `localhost` or HTTPS):

```bash
git clone https://github.com/marcuspee/string-pads.git
cd string-pads
python3 -m http.server 8080
# then open http://localhost:8080
```

## Origin

This was vibe coded with [Cora](https://www.canva.com/canva-cora) and exported to be hosted here on GitHub Pages.
It was cool seeing this come to life within Canva, and that it can export this to something like this! It even gave me a step-by-step plan on how to move it over to GitHub. 

## Feedback and contributions

Suggestions and feedback are welcome. Please [open an issue](https://github.com/marcuspee/string-pads/issues). This is a small side project, so bug reports and ideas that help churches and musicians in general are the most useful. Small personal-preference changes will be considered case by case.

## Browser notes

Pad Player uses standard Web Audio and PWA features. It's built and used mainly on iOS Safari and Chrome. Installing to the home screen is supported on iOS Safari, Android Chrome and desktop Chrome / Edge.

---

*Made with ♥ for churches and musicians. Have fun!*
