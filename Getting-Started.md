# 🚀 Getting Started / Panduan Memulai

This guide walks you through installing **Bubble v1.1.1**, choosing the best activation mode for your Android device, and downloading offline translation models.

---

## 1. Download & Install the APK

Download the signed release APK from **[GitHub Releases](https://github.com/AprionoN-Officials/Bubble-Android/releases/latest)**:

| File | Architecture | Recommended For |
| :--- | :--- | :--- |
| `Bubble-v1.1.1-arm64-v8a-release.apk` | 64-bit (`arm64-v8a`) | Most modern Android phones **(Recommended)** |
| `Bubble-v1.1.1-armeabi-v7a-release.apk` | 32-bit (`armeabi-v7a`) | Older 32-bit Android devices |

> [!IMPORTANT]
> **Upgrading from v1.0.0:** `v1.1.1` uses a fresh release signing key. If you already have **Bubble v1.0.0** installed, please **uninstall v1.0.0 first** before installing `v1.1.1`. Future releases (`v1.1.2+`) will update in place.

*(Bahasa Indonesia: Jika Anda sebelumnya memasang **Bubble v1.0.0**, silakan **uninstall v1.0.0 terlebih dahulu** sebelum memasang APK **v1.1.1** karena perubahan kunci penandatanganan rilis.)*

---

## 2. Choose Your Trigger Mode (Only Grant What You Need)

Bubble supports three activation methods so you never have to grant permissions you don't need:

### Option A — Default Digital Assistant *(Recommended, Android 7–15)*
- **Permissions needed:** None (no Accessibility, no Overlay permission required).
- **How to enable:**
  1. Open **Bubble** → stay on the **General** tab.
  2. Tap **Default Assistant** → select **Bubble** as your device's Digital Assistant app.
- **How to summon:** Long-press the **Home button** (3-button navigation) or **swipe diagonally inward from a bottom corner** (gesture navigation) over any app.
- **Why recommended:** Completely avoids Android's "Start recording or casting?" prompt and avoids triggering banking app Accessibility warnings.

### Option B — Accessibility Service & Quick Settings Tile *(Android 11+ Silent Capture)*
- **How to enable:**
  1. Open **Bubble** → tap **Accessibility** → enable **Bubble** in Android Accessibility settings.
  2. *(Optional)* Edit your Android Quick Settings shade and drag the **Bubble Screen** tile into your active tiles.
- **How to summon:** Tap the floating **Accessibility Button**, use your Accessibility hardware shortcut, or tap the **Bubble Screen** Quick Settings Tile.
- **Note for Android 7–10:** If you use Accessibility/Tile mode on Android 7–10 without Default Assistant mode, Bubble will request Legacy Capture (`MediaProjection`) permission.

---

## 3. Configure Languages & Offline Models

1. Tap the **Translation** tab in the top navigation bar.
2. Choose your **Source (`From`)** language (or leave as **`AUTO`** for automatic detection) and **Target (`To`)** language (e.g., Indonesian or English).
3. Tap **Offline Languages & OCR Models** (`LanguageManagerActivity`) to download the ML Kit offline language packs (~30 MB each) you need.
4. *(Optional)* For Japanese, Korean, Chinese, Arabic, Thai, or stylized manga/game fonts, switch to the **Custom OCR** section to quick-download official `tessdata_fast` packs or import your own `.traineddata` file.

---

## 4. Check Privacy & Safe Mode

1. Open the **More** tab and scroll to **Privacy & Safe Mode**.
2. **Bubble Safe Mode** is **enabled by default** with **14 pre-configured excluded apps** (banking, e-wallets, authenticators, password managers, digital ID).
3. Tap **Excluded Apps (14)** to inspect, add, or remove packages anytime.

---

## 5. Next Steps

- Explore every interactive feature in **[✨ Features Guide (v1.1.1)](Features-Guide)**.
- Personalize shapes, action buttons, and True AMOLED Black in **[🎨 Personalization & Themes](Personalization-and-Themes)**.
- Add custom visual or web search engines in **[🔍 Custom Search Engines](Custom-Search-Engines)**.
