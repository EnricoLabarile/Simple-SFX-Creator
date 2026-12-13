# SFX Maker

A little Android app (and web page) to make short lo-fi sound effects and export them as `.ogg` (Ogg Vorbis,
which Godot imports directly) or `.wav`. The sounds are made the same way as the Sail prototypes' ones:
a tone sliding in pitch, a burst of filtered noise, each with its own fade, then crunch (soft distortion,
fewer bits, a lower sample rate).

- **Install**: open the release [android-latest](../../releases/tag/android-latest) on the phone, tap
  `sfx_maker.apk`. Every push to `main` builds a new one (`.github/workflows/android.yml`).
- **Exported files** go into the phone's `Download/SFX Maker/` folder.
- **Loop mode** (the Loop button): sounds that repeat with no seam (pitch and filter rise and fall back over the loop, whole numbers of wobbles and pulses, the tone fitted to whole waves, the noise cross-faded, the low-pass warmed up); loop presets engine, wind, boiling, drone, alarm; the .wav gets a `smpl` loop chunk.
- **On a PC**: open `web/index.html` in a browser; exports become normal downloads.

## Files
- `web/index.html`: the whole sound maker (sliders, presets, the synth, the exports).
- `web/encoder.min.js` + `web/ogg_wasm.js`: the Ogg Vorbis encoder ([wasm-media-encoders](https://github.com/arseneyr/wasm-media-encoders) 0.7.0, MIT), the wasm kept as base64 so it loads from the app's local files.
- `android/`: the app, one WebView showing `web/index.html`; `SFXAndroid.save()` writes exports to Download, `SFXAndroid.http()` makes the GitHub requests.
- **To Ship**: sends the .ogg into a folder of a GitHub repo (default `EnricoLabarile/ship`, `Audio/SFX`, `main`) through the contents API, with a fine-grained token (that repo only, Contents read and write) pasted once in "Send to Ship"; kept in the phone's localStorage.
