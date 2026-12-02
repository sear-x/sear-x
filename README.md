<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="sear-x — Native Windows utilities, zero-dependency WebGL 2 graphics, and hardware-adjacent tools" src="assets/header-light.svg" width="100%">
</picture>

### Selected Work

<table width="100%">
  <tr>
    <td>
      <a href="https://github.com/sear-x/the-forge-of-the-fallen-star">
        <img src="assets/forge-hero.jpg" width="100%" alt="The Forge of the Fallen Star orbiting voxel megastructure">
      </a>
      <br><br>
      <a href="https://github.com/sear-x/the-forge-of-the-fallen-star"><strong>The Forge of the Fallen Star</strong></a>
      &nbsp;&nbsp;|&nbsp;&nbsp;
      <a href="https://sear-x.github.io/the-forge-of-the-fallen-star/">Live Demo</a>
      <br>
      Offline procedural WebGL 2 voxel megastructure orbiting a dying star with dual real-time cubemap shadows, HDR AgX bloom, and HRTF spatial audio.
      <br>
      <sub><code>WebGL 2</code> &nbsp; <code>GLSL 300 es</code> &nbsp; <code>94 rigid bodies</code> &nbsp; <code>Zero dependencies</code></sub>
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/sear-x/make-ready">
        <img src="assets/card-make-ready.jpg" width="100%" alt="Make-ready interactive letterpress prints on WebGL 2 press bed">
      </a>
      <br><br>
      <a href="https://github.com/sear-x/make-ready"><strong>Make-ready</strong></a>
      &nbsp;&nbsp;|&nbsp;&nbsp;
      <a href="https://sear-x.github.io/make-ready/">Live Edition</a>
      <br>
      Six interactive letterpress prints pulled synchronously on scroll with mipmap-derived relief normals, raking light, and towed-sheet grip physics.
      <br>
      <sub><code>TypeScript</code> &nbsp; <code>WebGL 2</code> &nbsp; <code>~11 KB gzipped</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/sear-x/BeforeEmpty">
        <img src="assets/card-before-empty.png" width="100%" alt="BeforeEmpty Windows 11 battery flyout in dark and light themes">
      </a>
      <br><br>
      <a href="https://github.com/sear-x/BeforeEmpty"><strong>BeforeEmpty</strong></a>
      &nbsp;&nbsp;|&nbsp;&nbsp;
      <a href="https://github.com/sear-x/BeforeEmpty/releases/latest">Releases</a>
      <br>
      Native Win32 + Direct2D Windows 11 tray app reading Bluetooth, BLE GATT, Google Fast Pair cases, and 2.4 GHz HID battery levels on demand.
      <br>
      <sub><code>C++</code> &nbsp; <code>Win32 / Direct2D</code> &nbsp; <code>~520 KB</code> &nbsp; <code>0% CPU idle</code></sub>
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/sear-x/sidekick-ipad">
        <img src="assets/card-sidekick.png" width="100%" alt="Sidekick iPad mini Home, Music, and Lights control screens">
      </a>
      <br><br>
      <a href="https://github.com/sear-x/sidekick-ipad"><strong>Sidekick</strong></a>
      &nbsp;&nbsp;|&nbsp;&nbsp;
      <a href="https://github.com/sear-x/sidekick-ipad/blob/main/docs/DESIGN.md">Design Note</a>
      <br>
      Repurposes a 2012 iPad mini (<code>iOS 8.4.1</code>) into a fixed-layout Windows 11 desk control surface over a key-pinned SSH reverse tunnel.
      <br>
      <sub><code>C# .NET 10</code> &nbsp; <code>Objective-C / ES5</code> &nbsp; <code>CoreAudio / GSMTC</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/sear-x/citadel-of-the-azure-tide">
        <img src="assets/card-citadel.jpg" width="100%" alt="Citadel of the Azure Tide voxel harbor sanctuary and lighthouse beam at sunset">
      </a>
      <br><br>
      <a href="https://github.com/sear-x/citadel-of-the-azure-tide"><strong>Citadel of the Azure Tide</strong></a>
      &nbsp;&nbsp;|&nbsp;&nbsp;
      <a href="https://sear-x.github.io/citadel-of-the-azure-tide/">Live Demo</a>
      <br>
      Self-contained single-file WebGL 2 Mediterranean voxel sanctuary with planar water reflections, 24-hour lighting, four seasons, and spatial audio.
      <br>
      <sub><code>WebGL 2</code> &nbsp; <code>Single HTML file</code> &nbsp; <code>~645 KB</code></sub>
    </td>
  </tr>
</table>

### Applied ML

| Repository | Task & Architecture | Dataset | Reported Result |
|---|---|---|---|
| [**sar-flood-detection**](https://github.com/sear-x/sar-flood-detection) | Sentinel-1 flood segmentation with ResNet-34 U-Net & Earth Engine inference | Sen1Floods11 (446 tiles) | `0.66` val IoU |
| [**hindi-ner**](https://github.com/sear-x/hindi-ner) | Hindi NER fine-tuned from `bert-base-multilingual-cased` (IOB2) | WikiAnn Hindi test split | `0.913` entity F1 |
| [**speech-emotion-recognition**](https://github.com/sear-x/speech-emotion-recognition) | 7-class emotion 1-D CNN over time-averaged Librosa acoustic features | RAVDESS (1,440 clips) | `58.1%` accuracy (clip-split caveat) |
