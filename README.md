# CHOPLAB

A browser-based sample chopper and performance sampler. Import audio, slice it, assign slices to a 16-pad bank, perform from your keyboard or touchscreen, add master-bus effects, record a take and export it as WAV.

**Live locally:** open `index.html` in a modern browser, or serve the folder with any static web server. No build step, backend, account or external dependency is required.

## Current features

- Import multiple audio files through the file picker or drag and drop.
- Decode samples into in-memory `AudioBuffer` objects before playback.
- Waveform display with manual slice markers.
- Equal grid chopping into 4, 8, 16 or 32 slices.
- Assign slices to 16 playable pads.
- Keyboard triggering: `Q W E R`, `A S D F`, `Z X C V`, `1 2 3 4`.
- One-shot, gate and loop playback modes.
- Per-pad pitch, volume and reverse controls (right-click a pad).
- Master low-pass filter, delay, reverb and drive effects.
- Live master-output recording, WAV conversion and download.
- Save and restore a project locally using IndexedDB.

## Low-latency design

CHOPLAB uses the browser's Web Audio API directly:

- Requests an `AudioContext` with `latencyHint: "interactive"`.
- Decodes and keeps imported samples in memory, avoiding file/network reads on pad hits.
- Triggers `AudioBufferSourceNode` playback against `AudioContext.currentTime`.
- Keeps audio playback separate from UI rendering.
- Uses a prebuilt audio graph for the master effects and recording route.

The browser, operating system, audio driver, output device and enabled effects all affect real-world latency. The app does not promise a fixed millisecond figure. For the most responsive experience, use a desktop Chromium-based browser and wired headphones or a low-latency audio interface. Bluetooth audio can add substantial delay.

## Run

### Option 1: Open directly

Open `index.html` in Chrome, Edge or another modern browser. Browser security policies vary; if audio import or IndexedDB is restricted for a local file, use a local server instead.

### Option 2: Local static server

With Python installed:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

### Option 3: GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose `main` and `/(root)`.
4. Save. GitHub Pages will publish the static `index.html`.

## Browser notes

- Audio starts only after a user gesture, as required by browser autoplay policies.
- Audio format decoding depends on browser/OS codec support.
- Recording uses `MediaRecorder` and converts the captured recording to 16-bit PCM WAV in the browser. If WAV conversion is unsupported for a particular recording codec, the app falls back to downloading the browser recording.
- Project data, including imported sample audio, stays in the current browser's IndexedDB. It is not uploaded to a server. Clearing site data removes saved projects.

## Current scope

This is an initial standalone sampler, not a full DAW. The current tempo control is project metadata; there is not yet a tempo-synced sequencer, MIDI hardware mapping, per-pad effect chains, automation lanes or multi-track arrangement. The effects rack currently processes the master bus.

## Roadmap

- Per-pad effect chains and send routing.
- Transient detection and slice snapping.
- MIDI controller input and velocity mapping.
- Step sequencer with swing and quantization.
- Non-destructive trim/fade controls.
- Better project portability through downloadable project bundles.
- AudioWorklet-based custom DSP where it provides a measurable benefit.

## License

No license has been added yet. Add a license before accepting external contributions or redistributing the project.
