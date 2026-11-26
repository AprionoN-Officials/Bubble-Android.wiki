# ❓ Troubleshooting & FAQ / Pemecahan Masalah

Common questions and solutions in **English** and **Bahasa Indonesia**.

---

## 1. "App not installed / Package conflicts" when updating from v1.0.0
- **Cause:** Bubble `v1.1.1` uses a new release signing key.
- **Fix:** Uninstall **Bubble v1.0.0** first, then install `Bubble-v1.1.1-arm64-v8a-release.apk` (or `armeabi-v7a` for 32-bit devices). Future updates (`v1.1.2+`) will install directly over `v1.1.1`.
- *(ID: Uninstall Bubble v1.0.0 terlebih dahulu sebelum memasang APK v1.1.1 karena pergantian kunci signing rilis.)*

---

## 2. My banking app warns about Accessibility Service
- **Cause:** Some mobile banking apps detect *any* enabled third-party `AccessibilityService` on Android even when Bubble's overlay is closed.
- **Fix:** Switch to **Default Digital Assistant** mode (**General → Default Assistant → Bubble**) and turn **off** Bubble's Accessibility Service in Android settings. Default Assistant mode works on Android 7–15 without Accessibility or Overlay permissions.
- *(ID: Gunakan mode **Asisten Digital Default** dan matikan layanan Aksesibilitas Bubble agar tidak memicu peringatan pada aplikasi m-banking.)*

---

## 3. Screen capture is black or blocked in certain apps
- **Cause:** Android's `FLAG_SECURE` window protection (banking PIN screens, DRM streaming apps, incognito browser tabs) or **Bubble Safe Mode** (`Excluded Apps`).
- **Behavior:** Bubble strictly respects `FLAG_SECURE` and never attempts to bypass protected screens. If a non-sensitive app is accidentally blocked by Safe Mode, remove it in **More → Excluded Apps (14)**.

---

## 4. Offline translation says a language model is missing
- **Cause:** To keep the APK compact (~12 MB), Bubble does not bundle all 31 ML Kit offline language models inside the APK.
- **Fix:** Connect to the internet once, open **Translation → Offline Languages & OCR Models**, and download the source & target languages you need (~30 MB each). Afterward, translation works completely offline.

---

## 5. Non-Latin text (Japanese, Korean, Chinese, Manga) isn't recognized accurately
- **Fix:**
  1. Open **Translation → Offline Languages & OCR Models → Custom OCR**.
  2. Quick-download the matching official **Tesseract 5 `tessdata_fast`** pack (e.g. Japanese, Korean, Chinese) or import a local `.traineddata` file.
  3. Under the **Translation** tab, set **Quality Mode** to **Accurate** or **Natural** and **Context Profile** to **Manga / Game** for speech-bubble merging and vertical CJK column reading.

---

## 6. Visual search launches too fast (or too slow) after I release my finger
- **Fix:** Open the **Search** tab → **Visual Search Delay After Selection** and pick `1s`, `2s`, `5s`, `7s`, `10s`, or **Custom** to type your preferred delay in seconds. Touching any selection handle immediately cancels the countdown.

---

## 7. Does Bubble's AdBlocker block ads across my whole phone?
- **Answer:** No. `WebViewAdBlocker` operates **strictly inside Bubble's built-in Visual Search browser** (`VisualSearchWebActivity`) so reverse image search pages stay clean and fast without requiring VPN or root permissions.

---

## 8. Closing the built-in Visual Search browser used to open Bubble settings
- **Fixed in v1.1.1:** `VisualSearchWebActivity` now runs in an isolated task (`taskAffinity=""`, `excludeFromRecents="true"`), so pressing back or tapping `X` returns you directly to the app you were using before triggering Bubble.

---

## 9. Still need help?
Open an issue with your **Android version**, **device model**, **trigger mode** (Default Assistant vs. Accessibility), and reproduction steps at **[GitHub Issues](https://github.com/AprionoN-Officials/Bubble-Android/issues)**.
