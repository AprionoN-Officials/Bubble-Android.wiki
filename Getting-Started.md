# 🚀 Getting Started / Panduan Memulai

This guide walks you through installing **Bubble v1.2.0**, choosing the best activation mode for your Android device, and configuring offline OCR, Neural NMT, and Smart Detection.

---

## 1. Download & Install the APK

Download the signed release APK from **[GitHub Releases](https://github.com/AprionoN-Officials/Bubble-Android/releases)**:

| File | Architecture | Verified Size | Recommended For |
| :--- | :--- | :---: | :--- |
| `Bubble-v1.2.0-arm64-v8a-release.apk` | 64-bit (`arm64-v8a`) | **18.23 MB** | Most modern 64-bit Android phones **(Recommended)** |
| `Bubble-v1.2.0-armeabi-v7a-release.apk` | 32-bit (`armeabi-v7a`) | **16.77 MB** | Older 32-bit ARM Android devices |

> [!TIP]
> **Upgrading from v1.1.1 → v1.2.0:** Installs directly over `v1.1.1` **without uninstalling**—all your themes, custom search engines, excluded apps, and downloaded offline models are preserved automatically! *(Only users upgrading directly from legacy `v1.0.0` need to uninstall `v1.0.0` first due to the signing key change introduced in `v1.1.1`.)*

---

## 2. Choose Your Trigger Mode (Only Grant What You Need)

Bubble supports three activation methods so you never have to grant permissions you don't need:

### Option A — Default Digital Assistant *(Recommended, Android 7–15)*
- **Permissions needed:** None (no Accessibility, no Overlay permission required).
- **How to enable:**
  1. Open **Bubble** → stay on the **General** tab.
  2. Tap **Default Assistant** → select **Bubble** as your device's Digital Assistant app.
- **How to summon:** Long-press the **Home button** (3-button navigation) or **swipe diagonally inward from a bottom corner** (gesture navigation) over any app.
- **Why recommended:** Completely avoids Android's "Start recording or casting?" prompt and avoids triggering strict banking app Accessibility warnings.

### Option B — Accessibility Service & Quick Settings Tile *(Android 11+ Silent Capture)*
- **How to enable:**
  1. Open **Bubble** → tap **Accessibility** → enable **Bubble** in Android Accessibility settings.
  2. *(Optional)* Edit your Android Quick Settings shade and drag the **Bubble Screen** tile into your active tiles.
- **How to summon:** Tap the floating **Accessibility Button**, use your Accessibility hardware shortcut, or tap the **Bubble Screen** Quick Settings Tile.
- **Note for Android 7–10:** If you use Accessibility/Tile mode on Android 7–10 without Default Assistant mode, Bubble uses the Legacy Capture (`MediaProjection`) fallback.

---

## 3. Configure Offline Translation, 3-Engine OCR & Neural NMT

1. Tap the **Translation** tab in the top navigation bar.
2. Choose your **Source (`From`)** language (or leave as **`AUTO`** for automatic Script-First detection) and **Target (`To`)** language (e.g., Indonesian, English, or Arabic).
3. Tap **Offline Languages & OCR Models** (`LanguageManagerActivity`) to manage all 4 offline runtimes:
   - **Offline Translation (ML Kit):** Download from **59 offline languages** (~30 MB each, protected by an in-overlay confirmation guard before downloading missing packs).
   - **Import OCR (`.traineddata`):** Quick-download official **Tesseract 5** `tessdata_fast` models or import local `.traineddata` files.
   - **PaddleOCR (ONNX):** Optional high-accuracy `PP-OCRv4` scene-text packs for stylized manga, games, and busy dark backgrounds.
   - **Neural NMT (ONNX):** Optional quantized **Opus-MT INT8** neural translation packs supporting direct pairs and automatic offline **English Pivot** (e.g., `JA → EN → ID`).

---

## 4. Tune Smart Detection, Safe Mode & Local Backup

1. Open the new **Detection** tab to toggle **Auto-Scan QR**, **Smart Links**, **Email & Phone**, **Unit/Temperature Converter**, and your target **Offline Currency** (100% offline inside the overlay using cached local rates).
2. Open the **More** tab:
   - Use **Excluded Apps** (searchable **Safe Mode Installed Apps Picker**) to protect sensitive banking and authenticator apps.
   - Export a local `.json` settings backup anytime via **Export (`.json`)** (Android SAF, zero cloud).

---

## 5. Next Steps

- Explore every v1.2.0 feature visually in **[✨ Features Guide (v1.2.0)](Features-Guide)**.
- Personalize shapes, action buttons, True AMOLED Black, and Arabic RTL in **[🎨 Personalization & Themes](Personalization-and-Themes)**.
- Add custom visual or web search engines in **[🔍 Custom Search Engines](Custom-Search-Engines)**.
