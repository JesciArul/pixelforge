<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,100:ec4899&height=210&section=header&text=PixelForge&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=A%20browser-based%20image%20editor%20and%20quote%20designer&descSize=18&descAlignY=60" width="100%" alt="PixelForge banner">

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Open_PixelForge-ec4899?style=for-the-badge)](https://jesciarul.github.io/pixelforge/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=github&logoColor=white)

[About](#-about-the-project) •
[Features](#-features) •
[Usage](#-how-to-use) •
[Tech](#%EF%B8%8F-under-the-hood) •
[Setup](#-run-locally) •
[Roadmap](#%EF%B8%8F-roadmap)

</div>

<!-- SCREENSHOT: upload screenshot.png, then delete this line and the closing arrow line
<p align="center"><img src="screenshot.png" width="90%" alt="PixelForge editor"></p>
-->

---

## 📖 About the Project

**PixelForge** is a lightweight image editor that runs entirely in the browser. It is made for quick everyday creative work, such as social media posts, quote cards, memes, stories and photo touch-ups, without installing heavy software or creating an account.

The whole application lives in a **single HTML file**. It uses the HTML5 Canvas API for editing, with no framework, backend or build step.

### 🎯 Why PixelForge?

- 🔒 **Private:** your images are processed on your device and never uploaded to a server
- ⚡ **Instant:** open the link and start editing
- 🧩 **All in one:** editing, typography, filters and export in one place
- 🌗 **Comfortable:** follows your system's light or dark theme
- 📱 **Responsive:** the layout adapts to smaller screens

---

## ✨ Features

### 📂 Getting Images In
- Upload from your device, drag and drop, or paste from the clipboard
- Start with one of **10 gradient backgrounds**
- Choose a canvas size: Square, Story, Landscape or Wide
- Try one of **6 sample photos**

### 🖼️ Photo on Gradient
- Place your photo on top of a gradient background
- Adjust photo size and corner roundness
- Toggle a soft drop shadow
- Switch gradients while keeping your photo

### 📐 Transform & Compose
| Tool | What it does |
|---|---|
| **Rotate & Flip** | 90° left or right, horizontal or vertical flip |
| **Resize** | Custom dimensions up to 8000 px, 50% and 200% shortcuts, aspect lock |
| **Crop** | Free selection, 1:1, 4:3, 16:9 or 3:4 |
| **Cut Out** | Erase the selected area to transparency |
| **Caption Space** | Add a colored border or space on any side |

### 🔤 Text Studio
- Add multiple text layers and drag them into place
- Snap text to **9 positions**
- Pick from **17 fonts**
- Apply **6 presets:** Neon, Meme, Elegant, Retro, Pop and Label
- Style with bold, italic, underline, uppercase and alignment
- Fine-tune color, gradient, outline, shadow, highlight box, opacity, rotation and letter spacing
- Decorate with **8 emoji stickers**

### 💬 Quote Designer
- **12 built-in quotes** with author names
- Add a formatted quote to your image in one click
- Get inspired with the random quote button

### 🎚️ Adjustments & Filters
- Live **brightness, contrast and saturation** sliders
- **11 filters:**

`Gray` `Sepia` `Invert` `B&W` `Blur` `Sharpen` `Edges` `Emboss` `Warm` `Cool` `Vignette`

### 💾 Export
| Format | Best for |
|---|---|
| **PNG** | Lossless quality and transparency |
| **JPG** | Smaller photo files |
| **WebP** | Efficient web images |
| **PDF** | Documents and printing |

---

## 🚀 How to Use

```mermaid
flowchart LR
    A[📂 Add image<br>or gradient] --> B[✂️ Crop and<br>resize]
    B --> C[🎚️ Adjust and<br>filter]
    C --> D[🔤 Add text<br>and stickers]
    D --> E[💾 Download]
```

> 💡 **Tip:** Add text last. Rotating, flipping, resizing or cropping merges text into the image.

### ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| <kbd>Ctrl/⌘</kbd> + <kbd>V</kbd> | Paste an image |
| <kbd>Ctrl/⌘</kbd> + <kbd>Z</kbd> | Undo |
| <kbd>Ctrl/⌘</kbd> + <kbd>Y</kbd> | Redo |
| <kbd>Delete</kbd> | Remove selected text |

---

## ⚙️ Under the Hood

| Area | Implementation |
|---|---|
| **Rendering** | HTML5 Canvas API |
| **Filters** | Custom pixel manipulation, convolution kernels and Sobel edge detection |
| **History** | Snapshot-based undo and redo (up to 20 undo steps) |
| **Styling** | CSS Grid, Flexbox and custom properties |
| **PDF export** | [jsPDF](https://github.com/parallax/jsPDF) |
| **Fonts** | [Google Fonts](https://fonts.google.com/) and system fonts |
| **Sample photos** | [Lorem Picsum](https://picsum.photos/) |

### 📁 Project Structure

```text
pixelforge/
├── index.html    # Complete app: markup, styles and logic
└── README.md     # Project documentation
```

---

## 💻 Run Locally

```bash
git clone https://github.com/jesciarul/pixelforge.git
cd pixelforge
```

Open `index.html` in a modern browser. An internet connection is needed for web fonts, sample photos and PDF export.

---

## 📝 Known Limitations

- Uploaded images over 2400 px on the longest side are scaled down
- Work is not saved after closing or refreshing the page
- Some text effects, such as letter spacing, may not work in every browser

## 🗺️ Roadmap

Ideas for future versions:

- [ ] Freehand drawing and shapes
- [ ] Custom stickers and image layers
- [ ] Save and reopen projects
- [ ] Better touch controls for mobile

## 🤝 Contributing

Suggestions and improvements are welcome. Fork the repository, create a branch and open a pull request, or [report an issue](https://github.com/jesciarul/pixelforge/issues).

---

<div align="center">

### ⭐ If you find PixelForge useful, please give it a star!

Made with ❤️ by [@jesciarul](https://github.com/jesciarul)

</div>
