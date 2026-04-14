## NAVNET // SCAN IDENTIFIER v8.6

**NAVNET** is a high-performance, Progressive Web App (PWA) designed for Star Citizen miners. It utilizes real-time Computer Vision (OCR) to identify ore signatures directly from your ship's HUD. By analyzing the **RS Signature** value, NAVNET instantly calculates the ore type and multiplier, allowing you to identify high-value rocks (like Quantainium) without leaving the pilot's seat.

---

### 🚀 Key Features

* **Automated OCR Scanning:** Real-time screen reading powered by `Tesseract.js`.
* **Tactical HUD Calibration:** Custom "Click and Drag" zone selection to target specific cockpit displays.
* **Focus Mode:** Dynamic UI that dims non-essential data when specific ores are tracked.
* **Smart Hold Logic:** 3-second identification persistence for confirmed database matches.
* **Binary Thresholding:** Advanced image filtering (Grayscale, Invert, Contrast) to handle glowing HUD text.
* **Progressive Web App:** Installable on desktop and mobile; works offline via Service Worker caching.

---

### 🛠️ Setup & Installation

1.  **Host the Files:** Upload `index.html`, `sw.js`, `manifest.json`, and your `icon.png` to an **HTTPS** enabled server (GitHub Pages is recommended).
2.  **Install:** Open the URL in your browser and click **"Install App"** or **"Add to Home Screen"**.
3.  **Establish Link:** * Click **📡 LINK LIVE FEED**.
    * Select your **Star Citizen** window from the browser prompt.
    * *(Note: Use Borderless Windowed mode in-game for best results.)*
4.  **Calibrate:** * Click **🎯 CALIBRATE ZONE**.
    * Click and drag a box around the **RS Signature** numbers in your HUD.
    * Click **💾 LOCK SCAN ZONE**.

---

### 📊 Scan Protocol

| Feature | Description |
| :--- | :--- |
| **Numerical Whitelist** | The AI ignores letters to prevent "B" being read as "8". |
| **Target Tracking** | Use checkboxes to highlight specific ores you are hunting. |
| **Live Readout** | Instant status updates displayed directly below control buttons. |
| **Auto-Hold** | Valid ore matches stay on screen for 3s to ensure readability. |

---

### 📂 Technical Architecture

* **Frontend:** HTML5, CSS3 (Modern Flexbox/Grid), Vanilla JavaScript.
* **OCR Engine:** `Tesseract.js` (v5).
* **Stream API:** `navigator.mediaDevices.getDisplayMedia`.
* **Offline Support:** Service Worker (Cache Storage API) with version-controlled asset purging.

---

### 📝 Latest Version (v8.6)
* Implemented **Binary Thresholding** for improved OCR accuracy on cyan HUDs.
* Added **3-second Match Persistence** to prevent UI flickering during scans.
* Added **Interactive Calibration** overlay with upscaled canvas processing.

---
