# VECKRO COLOR STUDIO

**Professional colour grading for photos and video, in your browser. No install, no account, no uploads.**



![Version](https://img.shields.io/badge/version-1.2%20Spectrum-8a5cff)




![Status](https://img.shields.io/badge/status-Early%20Access-orange)




![License](https://img.shields.io/badge/license-GPL%20v3-blue)




![Runs in](https://img.shields.io/badge/runs%20in-the%20browser-success)



Veckro Color Studio is a free, open-source colour grading studio for people who want a dedicated colour tool but don't have a PC or the budget for paid software. The whole app is a single HTML file: open it and start grading.

It is built for **colour grading only**. Retouching and general photo or video editing are out of scope.

<!-- Add a screenshot or GIF here: 

![Veckro Color Studio](docs/screenshot.png)

 -->

> **Platform note.** Veckro is designed primarily for **desktop** browsers. It also runs on **Android** (Chrome, landscape layout), but expect a large performance gap compared with a desktop machine. iPhone is not a priority yet.

## Links

- Repository: https://github.com/VECKRO-SOFTWARES/Veckro-color-studio-1.0.0-Spectrum
- Older 0.0.0-beta (previous UI, still online): https://veckro-softwares.github.io/Veckro-color-studio/

## What's new in 1.2 Spectrum

- **Timeline** for video: every keyframed property gets its own timeline layer, scroll to zoom, edit and connect keyframes.
- **Colour management**: ACES-style pipeline, ASC CDL, LUT import/export, HDR (PQ and HLG), broadcast-safe QC and OCIO config import.
- **32-bit float pipeline**: the grade runs in floating point from the first stage to the last and drops to 8-bit only at the screen.
- **Colour Gamut panel** (Advanced tab): shows where your picture's colours dominantly sit, updates live and expands to full screen.
- **New scopes**: HDR waveform with a nits scale and a CIE 1931 chromaticity diagram.
- **New exports**: 16-bit PNG, OpenEXR (half and 32-bit float), HDR10 metadata JSON, `.cube` LUTs and `.cc` CDL files.
- **Layout**: a Timeline tab in the desktop header, plus ACES and Full screen buttons in the mobile landscape layout.

## Features

### Grading (750+ controls)

- Curves and tone, HSL and colour mixer, colour wheels and log controls
- Selective colour and channel mixer, LUTs and film looks
- Split toning, duotone and gradient maps
- Skin, portrait and memory-colour tools
- **Color Match**: match a picture to a reference image
- Layers, masks, gallery overlays, typography and effects (light leaks and more)
- Snapshots, history, presets, collage tool, batch processing and Export All
- Page Setup before grading: orientation, preview resolution, GPU usage, debounce, project name, pages

### Node graph

- Connect any node to any node, with multiple wires from one node and branching
- Wiring scopes effects: a light leak wired into a Text node affects only that text
- Save and load graphs as JSON, batch export from the graph

### Video

- Video colour grading with four engines, up to the **Cinematic** engine where photo controls, video controls and the node graph are all keyframable
- Timeline with a layer per keyframed property
- Video export settings: resolution, codec and colour mode (codec availability depends on your browser's WebCodecs and MediaRecorder support)

### Scopes

20+ scopes, including histogram, waveform, RGB parade, vectorscope, YUV, channels, chroma and hue curves, plus the new **HDR waveform (nits)** and **CIE 1931** views.

### AI assistant (experimental)

- Grade by chat, images only
- Runs on your device with Transformers.js on WebGPU, using Qwen3.5 ONNX models (0.8B, 2B and 4B). Models download the first time you load one, so you need a connection once
- Load and unload with a toggle, or connect your own local llama.cpp-compatible server (default `http://127.0.0.1:8080`)
- **Warning:** on weaker devices the AI can cause serious lag or crashes. Keep it unloaded unless you need it

## Colour management

Open it from the **🎞 ACES** button. Every stage is **off by default**, so your existing grades are unchanged until you switch a stage on. Settings are saved with the project.

The stage runs **after** Veckro's own grading stack (tone, colour, nodes, layers). It takes the graded picture and processes it in this order:

```
input transform (IDT) -> exposure -> working space (CDL, OCIO look)
-> tone map + output transform (SDR, or PQ/HLG with HDR trim)
-> colour space convert -> LUT -> broadcast-safe limiter -> overlays + QC
```

| Area | What you get |
| --- | --- |
| Input transforms | sRGB, Rec.709 (gamma 2.4), Sony S-Log3 / S-Gamut3.Cine, ARRI LogC3 EI800 / AWG, Panasonic V-Log / V-Gamut, Canon Log 3 / Cinema Gamut, RED Log3G10 / RWG, Blackmagic Film Gen 5 / Wide Gamut |
| Working spaces | ACEScct, ACEScg, ACES2065-1 |
| Output transforms | sRGB, Rec.709, P3-D65, Rec.2020, Rec.2020 PQ, Rec.2020 HLG, with ACES-style tone mapping |
| CDL | Slope, Offset, Power, Saturation. Import `.cc` / `.cdl` / `.ccc`, export `.cc` |
| LUTs | Import 3D `.cube` and `.3dl` with intensity, blend mode (normal, multiply, screen, overlay) and luma clip range. Export the grade as a 33-point `.cube` |
| HDR | PQ and HLG outputs, peak nits, highlight rolloff and shadow lift for the SDR trim, HDR/SDR split view |
| Broadcast safe | Luma, chroma and RGB limiter, full (0-255) and legal (16-235) presets, out-of-gamut overlay, QC report |
| OCIO | Import a `.ocio` config, pick colour spaces and display/views, save custom looks |
| Nodes | ACES Input Transform, ACES Output Transform, CDL, LUT, Color Space Convert, HDR Trim, Broadcast Safe, OCIO Look |
| Exports | 16-bit PNG, OpenEXR half and 32-bit float (ACES2065-1), HDR10 metadata JSON (MaxCLL / MaxFALL from the current frame), QC report |

### Quick start

1. Open **🎞 ACES**, pick your camera's input transform and switch on **ACES Input Transform**.
2. Choose a working space (ACEScct is the usual choice for grading).
3. Grade with the CDL controls or any of Veckro's tools.
4. Pick an output transform and switch on **ACES Output Transform**.
5. Optional: add a LUT, HDR trim or Broadcast Safe, then check the HDR waveform, CIE 1931 scope and Colour Gamut panel.
6. Export from the normal Export panel, or use the buttons in the **Precision** section for 16-bit PNG and EXR.

The preview canvas is SDR. For HDR work, use the nits waveform and the HDR/SDR split view to judge your grade.

## 32-bit float pipeline

Older versions rounded to 8-bit after every stage, which causes banding when you push a grade hard. In 1.2 the preview and export run on 32-bit float buffers through the tone LUT, the main colour stage, the remaining grading stages and the colour-management stage. Values are converted to 8-bit once, at the end, with dithering so gradients stay smooth. Pixels your grade didn't touch stay bit-exact.

Example: a gray ramp darkened with exposure and then amplified with a CDL slope keeps about 109 distinct levels in the float pipeline, against 65 in the old 8-bit path.

- Toggle: **🎞 ACES -> Precision -> 32-bit float pipeline** (on by default). If the float path ever errors, Veckro switches back to 8-bit automatically and tells you.
- Float buffers use roughly 4x the memory of 8-bit. Turn the toggle off if your device struggles.
- Your sources (JPEG, PNG, video frames) are still 8-bit, so float removes accumulated rounding and banding but can't add detail that isn't in the source.
- The on-screen preview is an 8-bit canvas. For true 16-bit or float output use the 16-bit PNG and EXR exports.

## Colour Gamut panel

Find it in the **Advanced** tab. It plots your picture on a CIE xy diagram as a density map:

- the **ring** marks the dominant colour and the **dot** marks the average
- it names the dominant hue and reports which gamut your picture fits inside (Rec.709, P3 or Rec.2020), with the percentage of pixels in each
- it updates live as you grade, and **Expand to full screen** opens a large version

## Getting started

### Desktop

1. Download or clone the repo:
   ```bash
   git clone https://github.com/VECKRO-SOFTWARES/Veckro-color-studio-1.0.0-Spectrum.git
   ```
2. Open the app's HTML file in Chrome or Edge (double-click it), or serve the folder:
   ```bash
   python -m http.server 8000
   ```
   then visit `http://localhost:8000`.
3. Load a photo or video and start grading.

Chrome or Edge is recommended. Other browsers may lack WebGPU, WebCodecs or AVIF support, which affects the AI assistant and some export formats.

### Android

1. Open the hosted page (or the downloaded file) in Chrome.
2. Rotate to **landscape**. Veckro switches to its mobile landscape layout.
3. Tap **Full screen** for more room for the picture.
4. In Page Setup, lower the preview resolution and GPU usage if rendering feels slow.

### Host it yourself

Push the repo to GitHub, then go to **Settings -> Pages**, deploy from your branch and open the URL it gives you.

## Where to find things

| Feature | Desktop | Mobile landscape |
| --- | --- | --- |
| ACES / colour management | **🎞 ACES** button in the header | **ACES** button in the left toolbar (or menu bar on narrower screens) |
| Timeline | **Timeline** tab in the header, Timeline in the left rail | **Timeline** in the tool hub and dock |
| Colour Gamut panel | Advanced tab | Advanced tab |
| HDR waveform, CIE 1931 | Scopes | Scopes |
| Full screen | **⛶** in the header | **Full screen** in the left toolbar (or menu bar) |

iPhone Safari doesn't support the Fullscreen API for web pages, so the button can't hide the browser bars there.

## Performance tips

- Keep the **AI assistant unloaded** unless you're using it.
- Turn off the **32-bit float pipeline** if memory is tight.
- Lower preview resolution and GPU usage in **Page Setup**.
- Close other tabs, especially on phones.

## Privacy

Everything runs locally in your browser. Your photos and videos are never uploaded, and there is no account, tracking or analytics. The only network requests are optional: the AI assistant's runtime and models (from jsDelivr and Hugging Face) and the optional Python runtime (Pyodide, from jsDelivr). Autosave, presets and settings are kept in your browser's local storage, so clearing site data removes them. Use project save (`.json`) for backups.

## Known limitations and roadmap

Not built yet:

- Timeline interchange: EDL (CMX3600), FCPXML / Premiere XML, OTIO and AAF import/export
- ProRes and DNxHR export
- OCIO configs are read for names and known colour spaces, but the config's own transforms are not evaluated
- 16-bit and EXR source import
- Per-clip CDL (the CDL is project-wide)
- LUT files are not stored inside the project (only the LUT's name is)

Good to know:

- The ACES transforms are built from published curve and primary data, and the tone mapping is an ACES-style approximation, not the reference CTL. Veckro is **not** an ACES-certified implementation.
- LUT export bakes the main tone and colour grade plus the colour-management stage. Masks, layers, spatial effects and some advanced-colour stages are not included in a LUT.
- 1D LUTs are not supported yet.

## Project info

- **Single file, no build step.** The app is one HTML file you can read, edit and host anywhere.
- **Scope:** colour grading only.
- **Contributing:** issues and pull requests are welcome. Please keep changes in the spirit of the project.
- **License:** GNU GPL v3.
- ACES and OpenColorIO are projects of their respective owners. Veckro is not affiliated with or endorsed by them.
