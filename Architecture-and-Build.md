# 🏗️ Architecture & Build Guide

This page summarizes Bubble Android v1.1.1's verified runtime architecture (`com.bubble.screentools`, `versionCode = 10`, `minSdk = 24`, `targetSdk = 35`, `compileSdk = 35`) and how to test and build from source.

---

## 1. High-Level Runtime Flow

```mermaid
flowchart LR
    A["1. Trigger Bubble\n(Digital Assistant / A11y / QS Tile)"] --> B{"2. Safe Mode Gate\nExcluded or FLAG_SECURE?"}
    B -->|Blocked| C["Halt, Recycle RAM\n& Dismiss Overlay"]
    B -->|Allowed| D["3. Capture Snapshot in RAM\n(Assistant / A11y / Legacy MediaProjection)"]
    D --> E["4. Select Region, Full Screen,\nSelect Text, Smart Link, or Auto QR"]
    E -->|Translate| F["OCR (ML Kit / Tesseract)\n-> Context Reconstruction\n-> On-Device ML Kit Translate"]
    E -->|Visual Search| G["Custom Delay Countdown\n-> Cache PNG (5m TTL)\n-> Lens / Built-In AdBlock Browser"]
    E -->|Auto QR / Link| H["ML Kit Barcode / ScreenLinkDetector\n-> QRIS / Wi-Fi / Open or Copy Link"]
    F --> I["5. Render Overlay Boxes\n& Auto-Hide Bottom Controls"]
```

---

## 2. Core Packages & Responsibilities

| Package | Key Components | Purpose |
| :--- | :--- | :--- |
| `ui.main` & `ui.main.tabs` | `MainActivity`, 7 `*TabBuilder`s, `LanguageManagerActivity` | Material 3 Expressive 7-tab hub, live previews, offline model & `.traineddata` manager. |
| `ui.overlay` | `BubbleAssistantActivity`, `BubbleOverlayController`, `ActionPanelView`, `SelectionOverlayView`, `SelectionPathBuilder`, `SelectableTextOverlayView`, `TranslationOverlayRenderer` | Shared fullscreen & Accessibility overlay UI, 5 selection shapes, up to 7 action panel tools, Full Screen selection, link-aware Select Text, and translation boxes. |
| `service` | `BubbleVoiceInteractionService`, `BubbleAccessibilityService`, `BubbleTileService`, `MediaProjectionService` | OS trigger services (Default Digital Assistant, silent Android 11+ Accessibility screenshot, Quick Settings Tile, legacy API 24–29 fallback). |
| `capture` & `ocr` | `ScreenCaptureManager`, `BitmapCropHelper`, `OcrImagePreprocessor`, `OCRManager`, `TesseractOcrManager` | RAM screenshot capture, unified non-rectangular masking, contrast preprocessing, ML Kit + Tesseract 5 OCR, and Accessibility/AssistStructure fallback. |
| `translation` | `TranslationManager`, `TranslationContextProcessor`, `LanguageDetectionManager` | Fast/Accurate/Natural modes, paragraph & manga speech-bubble merging, vertical CJK reconstruction, 256-entry `LruCache`, ML Kit Translate. |
| `lens` | `SearchEngineRegistry`, `LensIntegrationManager`, `VisualSearchWebActivity`, `WebViewAdBlocker`, `TemporaryImageProvider` | Multi-engine visual & text search registry, custom engines, isolated-task WebView returning to previous app, local ad blocking, 5-minute temp cache. |
| `qr` & `util` | `QrCodeScanner`, `QrCodeParser`, `QrActionHelper`, `ScreenLinkDetector` | Unbundled ML Kit Barcode scanning, QRIS/EMVCo/Wi-Fi/URL/vCard parsing, and smart URL detection (`X.com`, `fb.watch`, web links). |
| `theme`, `security`, `update`, `donation` | `ThemeManager`, `SafeModeManager`, `UpdateManager`, `DonationReminderManager` | Light/Dark/AMOLED/Material You theming, Safe Mode exclusions, Play-Protect-friendly GitHub update checker (`JobScheduler`), and 72h non-intrusive voluntary support dialog. |

For the full diagram and package notes, see [`docs/architecture.md`](https://github.com/AprionoN-Officials/Bubble-Android/blob/main/docs/architecture.md).

---

## 3. Building & Testing from Source

**Requirements:** JDK 17 (or JDK 21 targeting 17), Android SDK Platform 35, Build-Tools 35.0.0, Gradle Wrapper 8.9.

```bash
# 1. Clone the repository
git clone https://github.com/AprionoN-Officials/Bubble-Android.git
cd Bubble-Android

# 2. Run all 7 JVM unit test suites
./gradlew testReleaseUnitTest

# 3. Build Debug APKs
./gradlew assembleDebug

# 4. Build R8-minified Release APKs (arm64-v8a & armeabi-v7a)
./gradlew assembleRelease
```

### APK Signing (Release Builds)
Place a PKCS12/JKS keystore at `keystore/bubble-release.jks` (ignored by `.gitignore` so private keys are never committed) and export:
- `BUBBLE_KEYSTORE_PASSWORD`
- `BUBBLE_KEY_ALIAS`
- `BUBBLE_KEY_PASSWORD`

When the keystore is present, Gradle signs `arm64-v8a` and `armeabi-v7a` release APKs with APK Signature Scheme v2 & v3.

### Voluntary Support Policy
Bubble is **100% free forever** with zero locked features. A voluntary donation reminder (`DonationReminderManager`) may show once on first install when opening an in-app customization tab (**Search**, **Selection**, **Panel**, or **Appearance**), followed by a global **72-hour cooldown**—never during overlay triggers, shortcuts, translation, Safe Mode, or update checks.
