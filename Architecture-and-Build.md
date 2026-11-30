# 🏗️ Architecture & Build Guide

This page summarizes **Bubble Android v1.2.0**'s verified runtime architecture (`com.bubble.screentools`, `versionCode = 18`, `minSdk = 24`, `targetSdk = 35`, `compileSdk = 35`) and how to test and build from source.

---

## 1. High-Level Runtime Flow (`v1.2.0`)

```mermaid
flowchart LR
    A["1. Trigger Bubble\n(Digital Assistant / A11y / QS Tile)"] --> B{"2. Safe Mode Gate\nExcluded App or FLAG_SECURE?"}
    B -->|Blocked| C["Halt, Recycle RAM\n& Dismiss Overlay"]
    B -->|Allowed| D["3. Snapshot in RAM\n(Assistant / A11y / Legacy MediaProjection)"]
    D --> E["4. Strict Inside-Selection Region\n(or Explicit Full Screen)"]
    E -->|Translate| F["3-Engine OCR (ML Kit CJK / Paddle ONNX / Tesseract 5)\n-> Script-First Context Bridge\n-> ML Kit or Opus-MT Neural ONNX"]
    E -->|Visual Search| G["Custom Delay Countdown\n-> Temp Crop (5m TTL)\n-> Lens / Custom Tabs / AdBlock WebView"]
    E -->|Smart Detection| H["High-Res Region Scan\n-> QR / Stitched URL / Email / Phone / Unit / 25 FX\n-> Solid All (N) Popup"]
    F --> I["5. Render Adaptive WCAG 4.5:1 Overlay\n& Auto-Collapse Controls"]
```

---

## 2. Core Packages & Responsibilities

| Package | Key Components | Purpose |
| :--- | :--- | :--- |
| `ui.main` & `ui.main.tabs` | `MainActivity`, **8 `*TabBuilder`s** (incl. `DetectionTabBuilder`), `LanguageManagerActivity` | Material 3 Expressive **8-tab hub**, cumulative `NEW` pills, 1× What's New dialog, live previews, and 4-tab Offline Language/OCR/Neural NMT manager. |
| `ui.overlay` | `BubbleAssistantActivity`, `BubbleOverlayController`, `OverlayLanguageBarHelper`, `ActionPanelView`, `SelectionOverlayView`, `SelectionPathBuilder`, `SelectableTextOverlayView`, `TranslationOverlayRenderer` | Fullscreen & Accessibility overlay UI, Adaptive Background/Gradient `WCAG 4.5:1` overlay renderer, 5 selection shapes, up to 7 panel tools, Scoped Select Text, and unified **`All (N) ▾`** Material 3 Expressive popup. |
| `service` | `BubbleVoiceInteractionService`, `BubbleAccessibilityService`, `BubbleTileService`, `MediaProjectionService` | OS trigger services (Default Digital Assistant, silent Android 11+ Accessibility screenshot, Quick Settings Tile, legacy API 24–29 fallback). |
| `capture` & `ocr` | `ScreenCaptureManager`, `BitmapCropHelper`, `OcrImagePreprocessor`, `OCRManager`, `TextBlockRegionFilter`, `PaddleOcrOnnxManager`, `TesseractOcrManager` | RAM snapshots, unified non-rectangular masking, strict inside-selection region filtering, unbundled ML Kit Latin+CJK cascade, optional PaddleOCR `PP-OCRv4` ONNX, and permanent Tesseract 5. |
| `translation` | `TranslationManager`, `TranslationContextProcessor`, `ScriptLanguageResolver`, `NeuralNmtOnnxManager`, `UnigramTokenizer`, `LanguageDetectionManager` | Script-First language detection, pure-Kotlin SentencePiece Unigram tokenizer + Opus-MT INT8 ONNX with automatic English pivot, ML Kit 59-language fallback with ~30 MB download confirmation guard, and 256-entry `LruCache`. |
| `lens` | `SearchEngineRegistry`, `LensIntegrationManager`, `VisualSearchWebActivity`, `WebViewAdBlocker`, `TemporaryImageProvider` | Multi-engine visual & text search registry, Firefox/Brave Custom Tabs support, isolated-task WebView returning to previous app, local ad blocking, 5-minute temp cache. |
| `qr` & `util` | `QrCodeScanner`, `QrCodeParser`, `QrActionHelper`, `ScreenLinkDetector`, `SmartContentDetector`, `CurrencyRateManager`, `SettingsBackupManager`, `BubbleLogger` | Scoped QR/QRIS/Wi-Fi parsing, multi-line wrapped URL stitcher & OCR spacing repair, offline Email/Phone/Unit/25-Currency detection, SAF JSON backup (`schemaVersion = 1`), and privacy-safe 400-line diagnostic logger. |
| `theme`, `security`, `update`, `donation` | `ThemeManager`, `SafeModeManager`, `UpdateManager`, `DonationReminderManager` | Light/Dark/AMOLED/Material You theming, full `EN/ID/AR (RTL)` localization, searchable Safe Mode App Picker, GitHub update checker (`JobScheduler`), and smart 3-day voluntary support reminder (`SHOW_ON_FIRST_USE = false`). |

For the full diagram and package notes, see [`docs/architecture.md`](https://github.com/AprionoN-Officials/Bubble-Android/blob/main/docs/architecture.md).

---

## 3. Building & Testing from Source

**Requirements:** JDK 17 (or JDK 21 targeting 17), Android SDK Platform 35, Build-Tools 35.0.0, Gradle Wrapper 8.9.

```bash
# 1. Clone the repository
git clone https://github.com/AprionoN-Officials/Bubble-Android.git
cd Bubble-Android

# 2. Run all 90 JVM unit tests (Debug & Release)
./gradlew testDebugUnitTest testReleaseUnitTest

# 3. Build Debug APKs
./gradlew assembleDebug

# 4. Build R8-minified Release APKs (arm64-v8a: 18.23 MB & armeabi-v7a: 16.77 MB)
./gradlew assembleRelease
```

### APK Signing (Release Builds)
Place a PKCS12/JKS keystore at `keystore/bubble-release.jks` (ignored by `.gitignore` so private keys are never committed) and export:
- `BUBBLE_KEYSTORE_PASSWORD`
- `BUBBLE_KEY_ALIAS`
- `BUBBLE_KEY_PASSWORD`

When the keystore is present, Gradle signs `arm64-v8a` and `armeabi-v7a` release APKs with APK Signature Scheme v2 & v3.
