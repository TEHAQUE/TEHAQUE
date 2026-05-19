[← Portfolio](../README.md)

<br>

<div align="center">
  <img src="assets/texturio/logo.png" width="64" alt="Texturio">

  # Texturio

  Compress hundreds of game textures in seconds. Native desktop speed, no Electron bloat.

  <br>

  ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
  &nbsp;
  ![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white)
  &nbsp;
  ![Platform](https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20Linux-lightgrey?style=flat-square)

  <br>

  [Live Demo ↗](https://toptimizer.netlify.app) &nbsp;&nbsp;·&nbsp;&nbsp; [Repo ↗](#)
</div>

<br>

<a href="https://toptimizer.netlify.app">
  <img src="assets/texturio/screenshots/to.gif" width="100%" style="border-radius: 10px;" alt="Texturio Demo">
</a>

<br>

Texturio is a native desktop app for game developers and 3D artists who spend too much time manually converting and compressing texture assets. Drop an entire folder in, configure your output targets, and let it run — hundreds of files processed simultaneously, originals always untouched.

<br>

---

### Main Interface

<img src="assets/texturio/screenshots/screenshot-1.png" width="100%" style="border-radius: 8px;" alt="Texturio Main Interface">

The main view gives a clear overview of the import queue — file names, detected formats, sizes, and current status at a glance. Drag an entire asset folder straight in and Texturio picks up everything automatically, ready to process.

<br>

---

### Batch Processing

<img src="assets/texturio/screenshots/screenshot-2.png" width="100%" style="border-radius: 8px;" alt="Batch Processing">

Processing runs fully parallel across all CPU cores. A live progress indicator tracks each file individually — estimated time remaining, current throughput, and a per-file status log. For large batches of several hundred textures, the difference in processing time versus alternative tools is significant.

<br>

---

### Format Profiles

<img src="assets/texturio/screenshots/screenshot-3.png" width="100%" style="border-radius: 8px;" alt="Format Profiles">

Every output format has its own profile — quality level, compression algorithm, mipmap chain settings, and alpha handling. Profiles are saved and reusable across projects, so a studio's pipeline settings only need configuring once.

<br>

---

### Output Preview

<img src="assets/texturio/screenshots/screenshot-4.png" width="100%" style="border-radius: 8px;" alt="Output Preview">

Before committing, the output preview lets you compare the compressed result against the original side by side — file size delta, visual diff, and any detected artifacts. Nothing gets written until you confirm.

<br>

---

<div align="center">
  <sub>Rust &nbsp;·&nbsp; Tauri &nbsp;·&nbsp; React &nbsp;·&nbsp; TypeScript</sub>
</div>

<br>

[← Portfolio](../README.md)
