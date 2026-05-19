[← Portfolio](../README.md)

<br>

<div align="center">
  <img src="assets/damsimulator/logo.png" width="64" alt="Dam Simulator">

  # Dam Simulator

  See what extreme weather does to a dam — structural stress, water pressure, and failure risk, visualized in 3D in real time.

  <br>

  ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
  &nbsp;
  ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
  &nbsp;
  ![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)

  <br>

  [Live Demo ↗](https://dam-sim.netlify.app) &nbsp;&nbsp;·&nbsp;&nbsp; [Repo ↗](#)
</div>

<br>

<a href="https://dam-sim.netlify.app">
  <img src="assets/damsimulator/demo.gif" width="100%" style="border-radius: 10px;" alt="Dam Simulator Demo">
</a>

<br>

Dam Simulator is an interactive 3D visualization tool that models how dam infrastructure responds to environmental stress. Dial up a 100-year flood, a heatwave, or heavy snowmelt — the structure updates in real time with color-coded stress maps overlaid directly on the geometry. Complex infrastructure data made tangible, in a browser, with no install.

<br>

---

### 3D Structure View

<img src="assets/damsimulator/screenshots/screenshot-1.png" width="100%" style="border-radius: 8px;" alt="3D Structure View">

The dam is rendered as a fully interactive 3D model — orbit around it, zoom into specific sections, or fly through the structure. The geometry is tied directly to the simulation data, so visual changes are never cosmetic: they reflect actual calculated stress and deformation values.

<br>

---

### Stress Heatmap

<img src="assets/damsimulator/screenshots/screenshot-2.png" width="100%" style="border-radius: 8px;" alt="Stress Heatmap">

A GLSL shader overlays a real-time stress heatmap directly onto the dam's surface — green for safe zones, yellow for elevated load, red for critical stress concentrations. As environmental parameters change, the heatmap updates instantly across the full geometry.

<br>

---

### Weather & Climate Controls

<img src="assets/damsimulator/screenshots/screenshot-3.png" width="100%" style="border-radius: 8px;" alt="Weather Controls">

The control panel lets you dial in precipitation intensity, seasonal temperature cycles, snowmelt rate, and extreme weather event scenarios including 100-year flood conditions. Each variable feeds into the simulation engine and propagates through the structure in real time.

<br>

---

### Live Data Panel

<img src="assets/damsimulator/screenshots/screenshot-4.png" width="100%" style="border-radius: 8px;" alt="Live Data Panel">

Alongside the 3D view, a data panel tracks live simulation readouts — water pressure at depth, downstream flow rate, structural stress index, and estimated safety margin. Numbers update continuously as conditions change, giving a quantitative read on what the visualization shows.

<br>

---

<div align="center">
  <sub>Three.js &nbsp;·&nbsp; WebGL &nbsp;·&nbsp; GLSL &nbsp;·&nbsp; React &nbsp;·&nbsp; TypeScript &nbsp;·&nbsp; Netlify</sub>
</div>

<br>

[← Portfolio](../README.md)
