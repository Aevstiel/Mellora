<div align="center">

# Mellora

**Image Processing Through Mathematics**

A desktop application exploring image processing through linear algebra.

[![License](https://img.shields.io/badge/License-GNU_GPL_v3-AC5ED6?style=flat&labelColor=3F3144)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Ready_%26_Packaged-FAB991?style=flat&labelColor=3F3144)](https://github.com/Aevstiel/Mellora/releases/latest)

<div align="center">

<a href="https://github.com/aevstiel/Mellora/releases/latest/download/Mellora-0.1.0-windows-x86_64.msi">
<img src="https://img.shields.io/badge/Windows-3F3144?style=flat&logo=data:image%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzdGQ0FGRiIgZD0iTTIgMmg5djlIMnpNMTMgMmg5djloLTl6TTIgMTNoOXY5SDJ6TTEzIDEzaDl2OWgtOXoiLz48L3N2Zz4%3D" height="20" alt="Windows 11">
</a>
<a href="https://github.com/aevstiel/Mellora/releases/latest/download/Mellora-0.1.0-macos-aarch64.dmg">
  <img src="https://img.shields.io/badge/macOS-3F3144?style=flat&logo=apple&logoColor=E5E1E2" height="25" alt="macOS">
</a>
<a href="https://github.com/aevstiel/Mellora/releases/latest/download/Mellora-0.1.0-debian-x86_64.deb">
  <img src="https://img.shields.io/badge/Debian-3F3144?style=flat&logo=debian&logoColor=FE3878" height="25" alt="Debian">
</a>
<a href="https://github.com/aevstiel/Mellora/releases/latest/download/Mellora-0.1.0-redhat-x86_64.rpm">
  <img src="https://img.shields.io/badge/Red%20Hat-3F3144?style=flat&logo=redhat&logoColor=CC4B63" height="25" alt="Red Hat">
</a>
<a href="https://github.com/aevstiel/Mellora/releases/latest/download/Mellora-0.1.0-linux-x86_64.AppImage">
  <img src="https://img.shields.io/badge/AppImage-3F3144?style=flat&logo=linux&logoColor=E8B3FF" height="25" alt="AppImage">
</a>

</div>
</div>

## Project Members

| Name | Student ID | Role |
|---|---|---|
| Ahmed Magdy | 8261581 | Team Leader |
| Mennatallah Reda | 82611258 | Team Member |
| Mohammed Ayman | 8261360 | Team Member |
| Asmaa Reda | 82611385 | Team Member |
| Khaled Mansour | 82611453 | Team Member |
| Sultan Talha | 8261426 | Team Member |

## About

Mellora is a desktop image-processing application that demonstrates mathematical and linear algebra concepts through image transformations.

## Features

### Image Adjustments

<div align="left">
<table>
<tr>
<td width="50%" valign="center">

<img src="https://api.iconify.design/lucide/sun.svg?color=%23AC5ED6" width="22" />

**Brightness**

Adjust the overall luminance of an image.

</td>
<td width="50%" valign="center">

<img src="https://api.iconify.design/lucide/contrast.svg?color=%23FAB991" width="22" />

**Contrast**

Control the difference between bright and dark areas.

</td>
</tr>
<tr>
<td valign="center">

<img src="https://api.iconify.design/lucide/palette.svg?color=%23FAB991" width="22" />

**Saturation**

Adjust the intensity of image colours.

</td>
<td valign="center">

<img src="https://api.iconify.design/lucide/rainbow.svg?color=%23AC5ED6" width="22" />

**Hue**

Shift colours across the hue spectrum.

</td>
</tr>
<tr>
<td valign="center">

<img src="https://api.iconify.design/lucide/thermometer-sun.svg?color=%23AC5ED6" width="22" />

**Warmth**

Adjust the warm and cool tones.

</td>
<td valign="center">

<img src="https://api.iconify.design/lucide/blend.svg?color=%23FAB991" width="22" />

**Opacity**

Control image transparency.

</td>
</tr>
<tr>
<td valign="center">

<img src="https://api.iconify.design/lucide/circle-dot.svg?color=%23FAB991" width="22" />

**Grayscale**

Convert images into shades of gray.

</td>
<td valign="center">

<img src="https://api.iconify.design/lucide/sun-moon.svg?color=%23AC5ED6" width="22" />

**Inversion**

Invert the image's colour values.

</td>
</tr>
</table>
</div>

### Geometric Transformations

- **Horizontal Flip:** Mirror an image horizontally.
- **Vertical Flip:** Mirror an image vertically.
- **Rotation:** Rotate images clockwise or counterclockwise.

### Editing Experience

- **Live Preview:** See adjustments as they happen.
- **Interactive Controls:** Fine-tune transformations using sliders.
- **Reset:** Restore adjustments to their defaults.
- **PNG Export:** Save processed images.

## Built With

- HTML, CSS, and JavaScript
- Tauri 2 and Rust
- Vite

## Downloads

Prebuilt versions are available for Linux, Windows, and macOS.

## License

This project is licensed under the **GNU General Public License v3.0**.

## Development

### Prerequisites

- Node.js
- npm
- Rust
- Tauri prerequisites for your operating system

### Setup

Clone the repository:

    git clone https://github.com/Aevstiel/Mellora.git
    cd Mellora

Install dependencies:

    npm install

Run the development server:

    npm run tauri dev

Build the application:

    npm run tauri build

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch for your changes.
3. Make your changes and test them.
4. Commit and push your changes.
5. Open a pull request describing your work.
