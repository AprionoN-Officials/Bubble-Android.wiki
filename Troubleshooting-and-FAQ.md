# ❓ Troubleshooting & FAQ / Pemecahan Masalah

Common questions and solutions for **Bubble v1.2.0** in **English** and **Bahasa Indonesia**.

---

## 1. Upgrading from v1.1.1 vs. legacy v1.0.0
- **From `v1.1.1` → `v1.2.0`:** Install the new APK **directly over `v1.1.1`** without uninstalling—all your themes, custom search engines, excluded apps, and downloaded offline models stay intact.
- **From legacy `v1.0.0` → `v1.2.0`:** Uninstall `v1.0.0` first because `v1.1.1+` introduced a new release signing key.
- *(ID: Upgrade dari `v1.1.1` ke `v1.2.0` langsung timpa tanpa uninstall; hanya pengguna `v1.0.0` lama yang perlu uninstall terlebih dahulu.)*

---

## 2. My banking app warns about Accessibility Service
- **Cause:** Some mobile banking apps detect *any* enabled third-party `AccessibilityService` on Android even when Bubble's overlay is closed.
- **Fix:** Switch to **Default Digital Assistant** mode (**General → Default Assistant → Bubble**) and turn **off** Bubble's Accessibility Service in Android settings. Default Assistant mode works on Android 7–15 without Accessibility or Overlay permissions.
- *(ID: Gunakan mode **Asisten Digital Default** dan matikan layanan Aksesibilitas Bubble agar tidak memicu peringatan pada aplikasi m-banking.)*

---

## 3. Screen capture is black or blocked in certain apps
- **Cause:** Android's `FLAG_SECURE` window protection (banking PIN screens, DRM streaming apps, incognito browser tabs) or **Bubble Safe Mode** (`Excluded Apps`).
- **Behavior:** Bubble strictly respects `FLAG_SECURE` and never attempts to bypass protected screens. If a non-sensitive app is accidentally blocked by Safe Mode, search and uncheck it in **More → Excluded Apps** (searchable Installed Apps Picker).

---

## 4. Bubble asks for confirmation before downloading a `~30 MB` language model
- **Cause:** New in `v1.2.0` (`#13`), Bubble's **Model Download Confirmation Guard** asks before downloading missing ML Kit offline translation packs (~30 MB) so you never accidentally use mobile data.
- **Fix:** Tap **Download** once on Wi-Fi, or pre-download your preferred languages in **Translation → Offline Languages & OCR Models**. Afterward, translation works 100% offline.

---

## 5. Non-Latin text (Japanese, Korean, Chinese, Manga) accuracy tips
- **Default ML Kit Multi-Script (v1.2.0):** Automatically cascades across Latin, Japanese, Korean, and Chinese! On the very first CJK scan, Google Play Services fetches a tiny script module once.
- **For stylized manga/games or 100% Play-Services-free offline CJK:**
  1. Open **Translation → Offline Languages & OCR Models**.
  2. Download an optional **PaddleOCR Mobile (`PP-OCRv4` ONNX)** pack or **Tesseract 5 `tessdata_fast`** pack.
  3. Under **Translation**, pick **Accurate** or **Natural** quality and **Manga / Game** context profile.
- **Mixed-language screens:** If a full screen is mostly English with a small Japanese caption, draw your selection box tightly around the Japanese block (or pick `JA` as source) so CJK recognition triggers immediately.

---

## 6. Why did Smart Detection show only the QR card when a link/price was also on screen?
- **By design:** Whenever a scannable **QR Code** is inside your selection, Bubble prioritizes the **QR Card** first so cards never overlap.
- **How to view all other detected items:** Tap **`X`** on the QR card (or draw your selection excluding the QR code) — Bubble immediately displays the **Smart Detection card** with the unified **`All (N) ▾` / `Semua (N) ▾`** pill containing every stitched URL, Email, Phone, Unit/Temperature, and Offline Currency inside your selection!

---

## 7. Does Bubble's AdBlocker block ads across my whole phone?
- **Answer:** No. `WebViewAdBlocker` operates **strictly inside Bubble's built-in Visual Search browser** (`VisualSearchWebActivity`) so reverse image search pages stay clean and fast without VPN or root. You can also open visual searches in **Firefox / Brave Custom Tabs** or your system default browser.

---

## 8. How do I back up settings or share crash diagnostics safely?
- **Backup:** Open **More → Export (`.json`)** to save all Bubble settings locally via Android SAF (restore anytime via **Import (`.json`)**).
- **Diagnostics:** Open **More → View Logs / Export (`.txt`)** to inspect or share technical metrics/errors. Logs **never record screen text, URLs, or images**.

---

## 9. Still need help?
- Join our community: **[Telegram (`t.me/BubbleAndroid`)](https://t.me/BubbleAndroid)**
- Open a bug report with your **Android version**, **device model**, **trigger mode**, and optional `.txt` diagnostic log at **[GitHub Issues](https://github.com/AprionoN-Officials/Bubble-Android/issues)**.
