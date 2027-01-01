# 🕌 Registan 3D Tour — Samarkand in Your Browser

An interactive **3D scene of the Registan square in Samarkand**, built with Three.js. 🏛 Three stylised madrasahs (**Ulugh Beg**, **Sher-Dor** and **Tilla-Kori**) stand on a tiled square under a starry night sky. Rotate the camera, zoom in and out, and click a building to read a short note about its history. ✨

Plain **HTML, CSS and JavaScript** with Three.js from a CDN. No build step and no packages to install. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/Three.js-r128-000000.svg?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js r128">
  <img src="https://img.shields.io/badge/WebGL-990000.svg?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🎮 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [✏️ Adding a Building](#️-adding-a-building)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🏛 **Three madrasahs** built from Three.js primitives: a main block, a golden dome with a finial, a front arch and two minarets with small domes each.
- 🎨 **A colour per building**: blue for Ulugh Beg, gold for Sher-Dor and red for Tilla-Kori, with metallic, slightly glowing materials.
- 🖱 **Orbit camera** (OrbitControls) with damping: drag to rotate, scroll to zoom, right-drag to pan.
- ℹ️ **Info modal**: click a madrasah and a card shows its name, the year it was finished and a short history note.
- 💡 **Five light sources** (ambient, a shadow-casting sun, fill, back and ground lights) and real-time shadows.
- 🌌 **Night atmosphere**: exponential fog, 800 slowly rotating stars, a tiled ground with a golden grid and a fountain in the middle of the square.
- 📐 **Resizes with the window**: the renderer follows the browser size, and on portrait screens the field of view widens so all three madrasahs stay in view.
- 🇺🇿 **Uzbek interface**: titles, hints and history notes are in Uzbek.

## 📸 Screenshots

### 🖥 Desktop

| Overview | Zoomed in |
| :---: | :---: |
| ![Overview of the square](./screenshots/overview.webp) | ![Zoomed in on the madrasahs](./screenshots/zoom.webp) |

| Camera rotated | Top view |
| :---: | :---: |
| ![Camera rotated around the square](./screenshots/orbit.webp) | ![Top view of the square](./screenshots/top-view.webp) |

### ℹ️ Info modals

| Ulugh Beg | Sher-Dor | Tilla-Kori |
| :---: | :---: | :---: |
| ![Ulugh Beg madrasah card](./screenshots/modal-ulugh-beg.webp) | ![Sher-Dor madrasah card](./screenshots/modal-sher-dor.webp) | ![Tilla-Kori madrasah card](./screenshots/modal-tilla-kori.webp) |

### 📱 Tablet and mobile

| Tablet (820 px) | Mobile (390 px) | Mobile info card |
| :---: | :---: | :---: |
| <img src="./screenshots/tablet.webp" alt="Tablet view" width="300"> | <img src="./screenshots/mobile.webp" alt="Mobile view" width="220"> | <img src="./screenshots/mobile-modal.webp" alt="Info card on mobile" width="220"> |

## 🎮 How to Use

1. 🖱 **Rotate**: hold the left mouse button and drag.
2. 🔍 **Zoom**: use the mouse wheel.
3. ✋ **Pan**: hold the right mouse button and drag.
4. 🏛 **Learn**: click a madrasah (or tap it on a touch screen) to open its info card. Close it with **Yopiş ✖**, the Escape key or a click on the dark backdrop.

## 🚀 Getting Started

You need a modern browser with WebGL and an internet connection (Three.js and OrbitControls load from a CDN).

```bash
git clone https://github.com/Iqbolshoh/javascript-registan-3d-tour.git
cd javascript-registan-3d-tour
```

Open `index.html` in the browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The VS Code **Live Server** extension works too.

## ✏️ Adding a Building

Every madrasah comes from the `madrasahData` array in `script.js`. Add an object and it is built, placed and made clickable automatically:

```js
{
    name: "New Madrasah",
    desc: "A short history note...",
    color: 0x22c55e,         // colour of the main block
    year: 1700,
    position: { x: 7, z: 2 } // place on the square
}
```

## 🗂 Structure

```text
javascript-registan-3d-tour/
├── index.html    # Page shell: title overlay, hints, modal, CDN scripts
├── style.css     # Overlay, hint pills, modal and responsive sizes
├── script.js     # Three.js scene, lights, madrasahs, stars, click picking
├── screenshots/  # Images used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧊 **Three.js r128**: scene, camera, lights, meshes, shadows and raycasting
- 🎥 **OrbitControls**: camera rotation, zoom and pan
- ⚙️ **Vanilla JavaScript (ES6)**: scene setup and interaction
- 🎨 **HTML5 / CSS3**: overlay, glassy hint pills and the animated modal

## 🤝 Contributing

🎯 Contributions are welcome! Some ideas:

- 🏗 More detailed models (iwans, tilework textures, real minaret proportions)
- 🗺 The real layout of the square, with the madrasahs facing each other
- 🌅 A day/night switch
- 🌐 English and Russian versions of the texts

Fork the repository, create a branch, commit your changes and open a pull request.

## 📄 License

This project is released under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
