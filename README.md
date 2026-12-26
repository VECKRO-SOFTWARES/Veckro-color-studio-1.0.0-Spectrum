# Veckro Color Studio

**Free, open-source, professional color grading for photos and video. Runs entirely in your browser.**

**Current release: VECKRO COLOR STUDIO 1.2 "Spectrum"**

[Older web version](https://veckro-softwares.github.io/Veckro-color-studio/) | [1.0.0 repository](https://github.com/VECKRO-SOFTWARES/Veckro-color-studio-1.0.0-Spectrum) | License: GPL v3 | Platform: Desktop (primary), Android (supported)

---

## What is Veckro Color Studio?

Veckro Color Studio is a color-grading-only studio. It does one job and goes deep on it: curves, color wheels, selective color, LUTs, scopes and node-based grading, in a single app that needs no installation, no account and no subscription.

It grades **images** and **video**, with a **node graph** for switching effects on and off and scoping them to layers.

> **Scope note:** Veckro Color Studio is for color grading. It is not a general photo editor or video editor, and it does not try to replace tools built for retouching, compositing or cutting.

---

## Platform support (please read)

| Platform | Status | Notes |
|---|---|---|
| **Desktop** (Chrome, Edge, Firefox on Windows / macOS / Linux) | **Recommended. Primary target.** | Best for video grading, the Cinematic engine, large images and heavy node graphs. Chrome or Edge recommended. |
| **Android** (Chrome, landscape mode) | Supported, with limits | Works, but there is a **large performance gap** compared with desktop. Use landscape orientation. Keep preview resolution and GPU usage low. |
| **iPhone / iOS** | Not a priority | May work for basic use, but is not tested or targeted. |

**Why the gap?** Veckro Color Studio is designed as a desktop application and runs its heavy processing (grading, scopes, video engines, keyframes) in the browser, mostly on the CPU. Phones have far less sustained headroom, so a project that is smooth on desktop can be slow on Android. On a phone, use **Page Setup** to lower preview resolution, set GPU usage to Low and raise the debounce.

---

## Quick start

### Option 1: Run it on desktop (recommended)
1. Download the studio file (`Veckro_Color_Studio_1_2_Spectrum.html`) from this repository.
2. Open it in a modern browser (Chrome or Edge recommended).
3. Start grading. No build step, no server and no install is required.

### Option 2: Run it on Android
1. Download the studio HTML file to your phone.
2. Open it in **Chrome** and **rotate to landscape**.
3. In **Page Setup**, set preview resolution low, GPU usage to **Low** or **Medium**, and a higher debounce.
4. Leave the on-device AI models **unloaded** unless your device is strong (see the AI section).

### Option 3: Try an earlier version online
**https://veckro-softwares.github.io/Veckro-color-studio/**

### System recommendations
- A modern browser with **WebGL** support. On-device AI models also need **WebGPU**.
- Desktop: a dedicated or recent integrated GPU and 8 GB RAM or more is comfortable.
- Android: a recent flagship or upper mid-range device, with plenty of free RAM.

---

## What it can do

### Image and video grading
- Grade **still images** and **video** with the same toolset.
- Controls across color, tone, film, color management and scopes.

### Control categories
- **Curves and tone**: master, per-channel and Lab curves, highlights, shadows, contrast and tone controls.
- **HSL and color mixer**: hue, saturation and luminance control per color range.
- **Color wheels and log**: lift, gamma, gain and log-style wheels for primary grading.
- **Selective color and channel mixer**: target specific colors or remix channels.
- **LUTs and film**: load `.cube` and `.3dl` LUTs, export `.cube`, and apply film-style looks.
- **Color management**: optional ACES 1.3 pipeline with camera log inputs, ASC CDL and PQ/HLG output.
- **Split toning, duotone and gradient maps**: stylized and creative toning.
- **Skin, portrait and memory colors**: controls for skin tones and familiar colors such as sky and foliage.
- **Color Match**: match the color of one image to another.

### Scopes and monitoring
- Scopes for measurement-based grading.
- **Gamut Lab** with a live CIE 1931 view.

### Node system
- Node-based grading graph with source, processing, compositing and output nodes.
- Connect nodes from either side, with multiple wires from one node.
- **Scoped effects**: wire an effect into a layer (for example a Light Leak into a Text layer) and it applies only to that layer.
- Batch export, and save/load of the graph as JSON.
- Keyframe support for animating chosen properties, including bypassing a node over time.

### Overlays and layers
- Add **custom overlay images from your gallery** as layers or nodes, with the same grading tools applied.
- Multiple gallery overlays, including duplicates.
- Manual background remover for overlay images.
- Typography panel for text layers.

### Video, timeline and 3D
- Four video color-grading engines, including the **Cinematic** engine, in which photo controls, video engines and the node graph can all be **keyframed**.
- **Timeline** with a layer for each keyframed property and scroll-to-zoom.
- **3D Motion workspace**, with renders usable as a reference track that has its own grade.
- Video-only helper tools are kept out of the export so the grade stays accurate.

### Export
- **Still images**: JPEG, PNG, TIFF, OpenEXR, plus WebP and AVIF where the browser supports them.
- **High bit depth files**: 16-bit PNG, 16/32-bit TIFF and OpenEXR.
- **Video**: MP4 and WebM, with resolution, codec and color settings.
- **Interchange**: EDL and FCPXML.
- Single export or batch export.

### Project setup
- **Page Setup** before grading: orientation, preview resolution, GPU usage (low / medium / high), debounce, project name and number of pages.

### Interface
- Desktop-style layout that also works in **mobile landscape**.
- Side toolbar for Before / After and pages, giving the picture more room.

---

## AI assistant (optional, experimental)

**Grade by chat** (images only for now), with a choice of engine:

- **Instant**: no model and no download.
- **On-device** Qwen3.5 models (about 1–3 GB), with a load / unload toggle, memory readout and auto-unload.
- A **local server**, or a **cloud provider** with your own API key.

> **Warning:** On-device models can cause **serious performance problems, lag or crashes on weaker devices**, especially on phones. If your device struggles, keep the model unloaded. The rest of the studio works without it.

---

## Privacy

Grading runs locally in your browser, and your images and videos are not uploaded. The Instant engine and on-device models run on your device (models are downloaded from the internet first). If you connect a cloud provider, your AI requests go to that provider. API keys are stored encrypted in the browser, but this cannot protect against malicious extensions or a modified copy of the file.

---

## Known limitations

### Bit depth and color
- Photos and video are read as 8-bit sRGB. Extra bit depth (including 10-bit log) and wider-gamut color are lost on import.
- Grading tools pass 8-bit data to each other, even with 32-bit selected, so heavy grades can show banding.
- 16-bit and 32-bit exports are not high precision from end to end. With ACES off, they mostly hold the 8-bit result in a larger file.
- With ACES on, export working precision is 32-bit up to 9 MP, 16-bit up to 24 MP and 8-bit above that.
- ACES is optional and off by default. PQ and HLG use Veckro's own highlight roll-off, not the ACES HDR transforms.
- Camera log inputs are S-Log3, LogC3 (EI 800 only), V-Log, Canon Log 3, Log3G10 and Blackmagic Film Gen 5. There is no LogC4, Apple Log, F-Log or D-Log.
- The preview is SDR and is not a calibrated reference monitor.
- Gamut Lab's live CIE plot analyzes a small 8-bit sample of the frame and can miss tiny color outliers.

### Import and export
- No camera RAW or EXR import. TIFF, HEIC and video format support depends on your browser.
- Images over 64 MP trigger a prompt to downscale to about 40 MP.
- The Export panel writes sRGB only, without ICC profiles or the original EXIF/GPS data.
- 16/32-bit export is capped at 60 MP. Very large 8-bit exports may be scaled down if the device runs short of memory.
- EXR export is scene-linear, so sharpening, watermarks, Pro finishing and video effects are not baked into it.
- Video export is 8-bit, with no ProRes or DNxHR. HEVC and AV1 are recorded in real time and can drop frames.
- Video export with heavy Cinematic keyframes may not match the preview exactly.
- Project files save your grade, not the source photo or video.

### Performance and platforms
- Android performance is much lower than desktop. iPhone is not a supported target at this time.
- Large images and video can lag or freeze the interface.
- The preview is 900 px on the long edge by default (up to 2400 px).

### Nodes and interchange
- The node graph does not change the processing order or mix parallel grades.
- OCIO import reads color space, view and look names. It does not run OCIO transforms.
- Timeline interchange is EDL and FCPXML only (no AAF or OTIO).

---

## Upcoming

- Gamut Lab 16-bit and 32-bit modes
- A primarily ACES-based processing pipeline

---

## Version history

| Version | Notes | Where |
|---|---|---|
| **1.2 "Spectrum"** | Timeline, optional ACES color management, Gamut Lab, 3D Motion workspace and high bit depth export. | This repository |
| 1.0.0 "Spectrum" | First full release. Image and video grading, node system, Cinematic engine, 20 scopes, image and video export, on-device AI assistant. | [Repository](https://github.com/VECKRO-SOFTWARES/Veckro-color-studio-1.0.0-Spectrum) |
| 0.0.0-beta | Initial public beta (stable older UI), 756 tools. | [Repository](https://github.com/VECKRO-SOFTWARES/Veckro-color-studio) |

---

## Contributing

Issues, bug reports and pull requests are welcome. When reporting a bug, please include your device, browser, and whether you were on desktop or Android, since behavior can differ a lot between them.

---

## License

Released under the **GNU General Public License v3.0 (GPL-3.0)**. Free to use, modify and distribute under its terms. Any distributed modified version must also be released under GPL v3 with its source code available. See `LICENSE`.

Includes Three.js (MIT) and the M PLUS Rounded 1c font (SIL OFL 1.1).

---

## Links

- Older web version: https://veckro-softwares.github.io/Veckro-color-studio/
- 1.0.0 repository: https://github.com/VECKRO-SOFTWARES/Veckro-color-studio-1.0.0-Spectrum
- Beta repository: https://github.com/VECKRO-SOFTWARES/Veckro-color-studio
- Instagram: https://www.instagram.com/veckro_color_studio
- Source: this repository
