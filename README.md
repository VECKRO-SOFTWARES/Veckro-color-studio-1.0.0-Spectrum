# Veckro Color Studio

**Free, open-source, professional color grading for photos and video. Runs entirely in your browser.**

**Current release: VECKRO COLOR STUDIO 1.0.0 "Spectrum" (Early Access)**

> **Early Access:** This is a pre-release build. It opens directly into the studio. A proper homepage will be added later, once the project is fully ready. Expect rough edges, and please report what you find.

[Repository](https://github.com/VECKRO-SOFTWARES/Veckro-color-studio-1.0.0-Spectrum) | [Older beta version](https://veckro-softwares.github.io/Veckro-color-studio/) | License: GPL v3 | Platform: Desktop (primary), Android (supported)

---

## What is Veckro Color Studio?

Veckro Color Studio is a color-grading-only studio. It does one job and goes deep on it: giving you the same kind of control that professional colorists expect, such as curves, color wheels, selective color, LUTs, scopes and node-based grading, in a single app that needs no installation, no account and no subscription.

It grades **images** and **video**, and it is built around a **node graph** so every effect can be scoped, branched and combined exactly the way you want.

> **Scope note:** Veckro Color Studio is for color grading. It is not a general photo editor or video editor, and it does not try to replace tools built for retouching, compositing or cutting.

---

## Platform support (please read)

| Platform | Status | Notes |
|---|---|---|
| **Desktop** (Chrome, Edge, Firefox on Windows / macOS / Linux) | **Recommended. Primary target.** | Full speed. Best for video grading, the Cinematic engine, large images and heavy node graphs. |
| **Android** (Chrome, landscape mode) | Supported, with limits | Works, but there is a **large performance gap** compared with desktop. Use landscape orientation. Keep preview resolution and GPU usage low. |
| **iPhone / iOS** | Not a priority | May work for basic use, but is not tested or targeted. |

**Why the gap?** Veckro Color Studio is designed as a desktop application and runs its heavy processing (GPU shaders, scopes, video engines, keyframes) in the browser. Phones have far less sustained GPU and memory headroom, so the same project that is smooth on desktop can be slow on Android. If you are on a phone, use the **Page Setup** options (below) to lower preview resolution, set GPU usage to Low, and raise the debounce.

---

## Quick start

### Option 1: Get it from the repository
Download the studio from the repository:
**https://github.com/VECKRO-SOFTWARES/Veckro-color-studio-1.0.0-Spectrum**

### Option 2: Run it locally (recommended for best performance)
1. Download the studio file (`Veckro_Color_Studio_1_0_0_Spectrum.html`) from this repository's Releases or code page.
2. Open it in a modern browser (Chrome or Edge recommended).
3. Start grading. No build step, no server and no install is required.

### Option 3: Run it on Android
1. Download the studio HTML file to your phone.
2. Open it in **Chrome** and **rotate to landscape**.
3. In **Page Setup**, set preview resolution low, GPU usage to **Low** or **Medium**, and a higher debounce.
4. Leave the on-device AI assistant **unloaded** unless your device is strong (see the AI section).

### System recommendations
- A modern browser with **WebGL / WebGPU** support.
- Desktop: a dedicated or recent integrated GPU and 8 GB RAM or more is comfortable.
- Android: a recent flagship or upper mid-range device, with plenty of free RAM.

### Want the older version?
The older **0.0.0-beta** (stable older UI) is still available to try here:
**https://veckro-softwares.github.io/Veckro-color-studio/**

---

## What it can do

### Image and video grading
- Grade **still images** and **video** with the same toolset.
- **750+ controls** across color, tone, film, color management and scopes.
- Preview and export stay matched, so what you see is what you get.

### Control categories
- **Curves and tone**: master and per-channel curves, highlights, shadows, contrast and tone controls.
- **HSL and color mixer**: hue, saturation and luminance control per color range.
- **Color wheels and log**: lift, gamma, gain and log-style wheels for primary grading.
- **Selective color and channel mixer**: target specific colors or remix channels.
- **LUTs and film**: load `.cube` LUTs and apply film-style looks.
- **Color management**: working and output color space handling.
- **Split toning, duotone and gradient maps**: stylized and creative toning.
- **Skin, portrait and memory colors**: controls for skin tones and familiar colors such as sky and foliage.
- **Color Match**: match the color of one image to another.

### Scopes and monitoring
- **20 scopes** for accurate, measurement-based grading.

### Node system
- Node-based grading graph with source, processing, compositing and output nodes.
- Connect any node to any node, from either side, with multiple wires from one node.
- **Scoped effects**: wire an effect into a specific node (for example a Light Leak into a Text node) and it applies only to that branch.
- Branching, batch export, and save/load of the graph as JSON.
- Keyframe support in the node graph for animating chosen properties, including bypassing a node over time.

### Overlays and layers
- Add **custom overlay images from your gallery** as layers or nodes, with the same grading tools applied.
- Multiple gallery overlays, including duplicates.
- Manual background remover for overlay images.
- Typography panel for text layers with a full set of controls.

### Video engines
- Four video color-grading engines, including the **Cinematic** engine, in which photo controls, video engines and the node graph can all be **keyframed**.
- Video-specific tools across seven areas: timeline and clip management, temporal and motion tools, video-specific color, video-specific effects, audio, scopes and monitoring, and export and delivery.
- Timeline in the side panel.
- Video-only helper tools are kept out of the export so the grade stays accurate.

### Export
- **Image export panel** with format and quality, size and resolution, color and metadata, naming and destination, and batch options.
- **Video export settings** including resolution, codec and color mode.
- Single export or batch export of multiple outputs.

### Project setup
- **Page Setup** before grading: orientation, preview resolution, GPU usage (low / medium / high), debounce, project name and number of pages.

### Interface
- Desktop-style layout that also works in **mobile landscape**.
- Side toolbar for Before / After and pages, giving the picture more room.

---

## On-device AI assistant (optional, experimental)

Veckro Color Studio includes an optional AI assistant for **grade by chat** (images only for now). It runs **fully on your device in the browser**. Nothing is sent to a server.

- Uses a Qwen-family model with a **load / unload toggle** and a memory-usage readout.
- Automatically unloads when memory usage gets too high.

> **Warning:** The AI assistant can cause **serious performance problems, lag or crashes on weaker devices**, especially on phones. If your device struggles, keep the AI unloaded. The rest of the studio works fine without it.

---

## Privacy

Everything runs locally in your browser. Your images and videos are not uploaded anywhere.

---

## Known limitations

- Android performance is much lower than desktop. Heavy video grading, Cinematic keyframes and large graphs are best done on desktop.
- The on-device AI can lag or crash on weaker hardware.
- Video export with heavy Cinematic keyframes is being refined to match preview exactly.
- iPhone is not a supported target at this time.

---

## Version history

| Version | Notes |
|---|---|
| **1.0.0 "Spectrum" (Early Access)** | First full-version build, released as Early Access. Opens directly into the studio, with no homepage yet. Image and video grading, node system, Cinematic engine, 20 scopes, image and video export, on-device AI assistant. |
| 0.0.0-beta | Initial public beta (stable older UI), 756 tools. Kept online in its own repository and still available to try. |

---

## Contributing

Issues, bug reports and pull requests are welcome. When reporting a bug, please include your device, browser, and whether you were on desktop or Android, since behavior can differ a lot between them.

---

## License

Released under the **GNU General Public License v3.0 (GPL-3.0)**. Free to use, modify and distribute under its terms. Any distributed modified version must also be released under GPL v3 with its source code available.

---

## Links

- 1.0.0 Spectrum (Early Access): https://github.com/VECKRO-SOFTWARES/Veckro-color-studio-1.0.0-Spectrum
- Older 0.0.0-beta: https://veckro-softwares.github.io/Veckro-color-studio/
```
