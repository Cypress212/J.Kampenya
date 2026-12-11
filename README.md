# Vocal Studio DAW

A desktop-first multitrack vocal recording and mixing prototype built with Electron and the Web Audio API.

![Vocal Studio interface preview](assets/vocal-studio-preview.png)

> **Project status:** early MVP / experimental. This is a starting point for development, not a finished replacement for Cubase, Studio One, or Adobe Audition. See [known limitations](#known-limitations).

## Current features

- Electron desktop shell for Windows, macOS, and Linux
- Dark and light interface themes
- Multitrack session layout and track creation
- Import audio files supported by the host's browser audio decoder
- Microphone recording to the selected/armed track
- Playback of imported and recorded clips
- Track volume, pan, mute, and solo
- Waveform previews, timeline zoom, and clip selection
- Basic high-pass filtering, EQ, and compression
- Peak normalization
- Stereo WAV mixdown export
- Save basic session settings as JSON

## Requirements

- Node.js LTS (npm is included)
- Windows 10/11, macOS, or a supported Linux desktop
- A microphone for recording

## Run locally

```bash
npm install
npm start
```

On first launch, allow microphone access if you want to record vocals. Microphone permissions are controlled by the operating system.

## Build a distributable app

```bash
# Windows installer
npm run dist:win

# macOS disk image (build on macOS)
npm run dist:mac

# Linux AppImage (build on Linux)
npm run dist:linux
```

Build output is written to `dist/`. Platform packaging can have OS-specific requirements; build and test on the target operating system where possible.

## Publish this project on GitHub

1. Create a new **public** repository named `vocal-studio-daw` on GitHub. Do not initialize it with another README or license.
2. Extract this project ZIP.
3. In PowerShell or Terminal, open the extracted project folder and run:

```bash
git init
git add .
git commit -m "Initial Vocal Studio desktop DAW prototype"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/vocal-studio-daw.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Alternatively, upload the extracted files using GitHub's **Add file → Upload files** page.

### Create a Windows release on GitHub

After pushing the repository, create and push a version tag:

```bash
git tag v0.1.0
git push origin v0.1.0
```

The included GitHub Actions workflow builds a Windows installer and attaches it to a GitHub Release. Check the Actions tab for the build result. This workflow has not been run from this repository yet.

**Important:** GitHub Pages is for static websites and will not run this Electron desktop application. Use the GitHub repository for source code and GitHub Releases to distribute desktop installers.

## Known limitations

- No native low-latency ASIO/CoreAudio engine
- No VST3/AU plugin hosting
- No advanced pitch correction or automatic tuning
- No advanced comping/take lanes, time-stretching, MIDI instruments, or full automation lanes
- No project media bundling/relinking or crash recovery yet
- Reverb and delay/de-esser controls shown in the interface are not fully implemented as processing effects
- Session JSON currently saves basic track settings; it does not embed recorded/imported audio media
- Microphone recording uses the MediaRecorder API and may have latency/format limitations compared with a native audio engine

## Roadmap

1. Native audio engine with ASIO/WASAPI/CoreAudio support
2. VST3 plugin hosting
3. Non-destructive editing, take lanes, fades, crossfades, and snap/grid
4. Complete effect modules: gate, EQ, compressor, de-esser, reverb, delay, and limiter
5. Project bundles with audio assets, autosave, and recovery
6. Device configuration, installer signing, and release testing

## Contributing

Issues and pull requests are welcome. Please include your operating system, Node.js version, steps to reproduce, and relevant logs when reporting bugs.

## License

MIT. See [LICENSE](LICENSE).
