<div align="center">

# 3D Gaming PC Setup

**An interactive, procedural 3D gaming desk & custom PC build crafted entirely in code with Three.js.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-0c1d21?style=for-the-badge&logo=githubpages&logoColor=ffffff)](https://sohail78692.github.io/3d-Gaming-Pc-Setup/)
[![Three.js](https://img.shields.io/badge/Three.js-r170-10272c?style=for-the-badge&logo=threedotjs&logoColor=ffffff)](https://threejs.org/)
[![Single File](https://img.shields.io/badge/Build-Zero_Bundler_HTML-2f4c52?style=for-the-badge&logo=html5&logoColor=ffffff)](./index.html)

<br />

<a href="https://sohail78692.github.io/3d-Gaming-Pc-Setup/">
  <img src="./assets/preview-setup.png" alt="Full 3D Gaming PC Setup in Spectrum RGB mode" width="100%" />
</a>

*Click the preview above to launch the live interactive 3D scene.*

</div>

---

## Visual Tour

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/preview-inside.png" alt="Inside the PC tower showing liquid cooler LCD, RAM, motherboard, and vertical triple-fan GPU" width="100%" />
      <br />
      <strong>Inside the Tower</strong> — Live CPU temp LCD, 4× RGB RAM, custom PCB traces, braided cables & vertical triple-fan GPU
    </td>
    <td width="50%" align="center">
      <img src="./assets/preview-exploded.png" alt="Exploded Take Apart view in Ice RGB mode with labeled components" width="100%" />
      <br />
      <strong>Exploded View (Ice RGB)</strong> — Pull apart glass panels, 360mm AIO radiator, fans, PSU, GPU & storage drive
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/preview-desk-ember.png" alt="Desk gear close-up in Ember RGB mode showing mechanical keyboard, mouse, stitched desk mat, and speakers" width="100%" />
      <br />
      <strong>Desk Gear (Ember RGB)</strong> — TKL mechanical keyboard, contoured mouse, woven 860×350 mm RGB mat & bookshelf speakers
    </td>
    <td width="50%" align="center">
      <img src="./assets/preview-pc-inspect.png" alt="PC close-up with interactive component labels and Graphics card detail panel" width="100%" />
      <br />
      <strong>Interactive Inspection</strong> — Toggle floating labels or click any component to read hardware details
    </td>
  </tr>
</table>

---

## Features

- **100% Procedural 3D Scene:** Every component—from screw heads, cooling fins, and fan blades to braided cables, wood grain, and woven desk-mat stitching—is built in JavaScript with Three.js geometry and canvas-generated PBR textures (no external `.glb` models or image files required at runtime).
- **Exploded "Take Apart" Mode:** Smoothly separates the tempered glass panels, 360 mm liquid cooler, case fans, graphics card, power supply, and storage drive so you can inspect the internal build.
- **Interactive Raycast Inspection:** Click any hardware part in the 3D viewport (or toggle **Labels**) to open a detail card describing that component.
- **Synchronized GLSL RGB Wave:** A single shared custom shader drives a continuous lighting wave across the fans, RAM, GPU rings, wall hexagons, desk edge, mat trim, and peripherals with **4 lighting presets** (`Spectrum`, `Ice`, `Ember`, `White`) and a **Power** toggle.
- **Live Animated Displays:** Both monitors and the AIO pump block render dynamic canvas textures (live game HUD, system telemetry graph, party chat, and CPU temperature).
- **Adaptive Performance & Accessibility:** Uses `ACESFilmicToneMapping`, `UnrealBloomPass`, automatic pixel-ratio scaling on slower GPUs, and `prefers-reduced-motion` support.

---

## Controls & Navigation

| Control | Action |
| :--- | :--- |
| **Drag** | Orbit smoothly around the scene |
| **Scroll / Pinch** | Zoom toward cursor |
| **Click any part** | Open the hardware info card for that component |
| **View Presets** | Jump to `Setup`, `PC`, `Inside`, `Desk gear`, or `Chair` |
| **Take apart / Put together** | Animate the PC tower into or out of exploded view |
| **Labels** | Show or hide floating component callouts |
| **Power** | Power down or boot up fans, screens, and RGB lighting |
| **RGB Modes** | Switch between `Spectrum`, `Ice`, `Ember`, and `White` |

---

## What's Modeled

<details open>
<summary><strong>PC Tower Internals</strong></summary>

- Dual-glass white mid-tower chassis with perforated mesh panels & magnetic dust detail
- ATX motherboard with procedural copper/silkscreen PCB texture & VRM heatsinks
- Vertically mounted triple-fan 16 GB graphics card with copper heat pipes & RGB fan rings
- 360 mm top-mounted AIO liquid cooler with animated CPU temperature LCD & braided tubing
- 4× RGB DDR memory modules, 850 W modular PSU, storage drive, 3× front intake + 1× rear exhaust spinning fans

</details>

<details open>
<summary><strong>Desk & Peripherals</strong></summary>

- 34" curved ultrawide primary monitor (`3440 × 1440 · 175 Hz`) with rear I/O ports & monitor light bar
- 24" vertical secondary monitor (`1080 × 1920`) displaying live FPS/temperature telemetry & chat, topped with a 1440p webcam
- Custom TKL mechanical keyboard, lightweight wireless gaming mouse, and overlocked `860 × 350 mm` RGB desk mat
- Bookshelf stereo speakers, wireless headset on illuminated stand, boom-arm studio microphone, and wireless controller
- Walnut-grain desk with drawer unit, under-desk cable management, ergonomic gaming chair, and wall RGB hex panels

</details>

---

## Tech Stack

- **3D Engine:** [Three.js r170](https://threejs.org/) (`OrbitControls`, `RoomEnvironment`, `RoundedBoxGeometry`, `BufferGeometryUtils`) via native ES import maps
- **Post-Processing:** `EffectComposer`, `RenderPass`, `UnrealBloomPass`, `OutputPass`
- **Shading & Textures:** Custom GLSL `ShaderMaterial` for synchronized world-space RGB waves + procedural `CanvasTexture` wood, cloth, weave, PCB, and HUD maps
- **Typography:** [Saira](https://fonts.google.com/specimen/Saira) (Google Fonts)

---

## Run Locally

Because `index.html` uses ES module import maps, serve it over a local HTTP server:

```bash
# Clone the repository
git clone https://github.com/sohail78692/3d-Gaming-Pc-Setup.git
cd 3d-Gaming-Pc-Setup

# Start any static server (pick one)
npx serve .
# or
python -m http.server 8080
```

Then open `http://localhost:3000` (or `http://localhost:8080`) in a WebGL-capable browser.

---

## Project Structure

```text
3d-Gaming-Pc-Setup/
├── index.html                   # Complete self-contained 3D scene, shaders, UI & controls
├── assets/
│   ├── preview-setup.png        # Full setup (Spectrum RGB)
│   ├── preview-inside.png       # Tower internals close-up
│   ├── preview-exploded.png     # Exploded view with labels (Ice RGB)
│   ├── preview-desk-ember.png   # Desk peripherals (Ember RGB)
│   └── preview-pc-inspect.png   # Component inspection panel & labels
├── .nojekyll                    # Direct static deployment on GitHub Pages
├── .gitignore
└── README.md
```
