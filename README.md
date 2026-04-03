# 🚀 NAVNET // Tactical Ore Analyzer

A high-performance, standalone web utility designed for deep-space mining operations. This tool allows miners to input raw **RS (Remote Scan) signatures** to instantly identify ore types and quantities based on signal multipliers.

[Live Demo Link] https://tjpoore.github.io/Ore-Analyzer/

---

## 🛠 Features

* **Instant Signal Logic**: Input any RS value to instantly see matching ore signatures.
* **Debris Detection**: Automatically flags hazard signatures (multiples of 2000).
* **Dynamic Signal Database**: A built-in reference grid with 1x through 5x multipliers for manual verification.
* **PWA Ready**: Can be "Installed" as a standalone desktop or mobile app for offline use during long mining hauls.
* **Lore-Friendly UI**: High-contrast, tactical interface designed for cockpit integration.

## 📊 Supported Signatures

The analyzer cross-references signals for a wide variety of materials, including:
* **High Value**: Quantainium, Gold, Bexalite, Laranite.
* **Industrial**: Titanium, Tungsten, Agricium.
* **Common**: Iron, Aluminium, Quartz, Corundum.

---

## 🚀 Getting Started

### Installation (Mobile or Desktop)
Since this is a **Progressive Web App (PWA)**, you don't need to download it from an app store:
1. Open the tool in your browser (Chrome, Edge, or Safari).
2. Click the **"Install Module"** button in the UI or use your browser's "Add to Home Screen" option.
3. The app will now launch in its own window without browser bars, even when offline.

### Local Development
If you want to host this yourself or modify the code:
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   ```
2. Ensure you have the following files in the same directory:
    * `index.html` (The main application)
    * `manifest.json` (For PWA installation)
    * `sw.js` (Service Worker for offline support)
3. Open `index.html` in any modern web browser.

---

## ⚙️ Technical Details

The analyzer uses a modular logic gate to check for exact divisibility between the user input and known base RS values:

$$\text{Input Value} \pmod{\text{Ore Base Value}} = 0$$

If the remainder is zero, the tool identifies the ore and calculates the stack size (multiplier).

---

## 📜 License
This project is open-source. Feel free to fork, modify, and improve the logic for your own fleet. 

**SYSTEM_READY // STACK_LOGIC_ACTIVE**

---

### Quick Tip for GitHub
To make this actually "useable" for others, make sure you go to your GitHub Repo **Settings > Pages** and set the branch to `main`. This will give you a URL you can put at the top of your README so people can use the tool immediately!
