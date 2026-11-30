# 🔍 Custom Search Engines / Mesin Pencari Kustom

Bubble lets you add your own **Visual (Image) Search Engines** and **Selected-Text Web Search Engines** directly inside the **Search** tab without rebuilding the app.

*(Panduan Bahasa Indonesia juga tersedia di [docs/Custom-Engine_ID.md](https://github.com/AprionoN-Officials/Bubble-Android/blob/main/docs/Custom-Engine_ID.md).)*

---

## 1. Where to Add a Custom Engine

1. Open **Bubble** → tap the **Search** tab in the top navigation bar.
2. Scroll to:
   - **Visual Search Engines** → tap **+ Add Custom Engine** (reverse image search), or
   - **Selected-Text Web Search Engines** → tap **+ Add Custom Engine** (searching selected text in *Select Text* mode).
3. Drag the **`=`** handle next to any engine (or tap **`=`** to pick an exact position) to reorder, and tap **Default** to make it your primary engine.

---

## 2. Custom Visual (Image) Search Engines

### Method A — Web Visual Search (`https://...`)
Leave the **Android Package** field blank and enter a valid `http://` or `https://` URL that accepts image file uploads. Bubble optimizes your cropped image according to your **Image Quality Preset** (*Original / Balanced / Data Saver*) and opens the site inside Bubble's built-in AdBlocking WebView, **Firefox / Brave Custom Tabs**, or your external system browser.

> **Tip (v1.2.0):** All custom visual and text search engines are automatically included when you export a local backup via **More → Export (`.json`)**.

| Field | Requirement | Example |
| :--- | :--- | :--- |
| **Engine Name** | 2–48 characters | `IQDB` |
| **Base URL** | Must start with `https://` or `http://` | `https://iqdb.org/` |
| **Android Package** | Leave **blank** | *(empty)* |

#### Popular Web Visual Search Examples
| Engine Name | Base URL | Best For |
| :--- | :--- | :--- |
| **IQDB** | `https://iqdb.org/` | Anime / manga illustration lookup |
| **ASCII2D** | `https://ascii2d.net/` | Pixiv / Twitter Japanese artwork |
| **Lenso.ai** | `https://lenso.ai/` | General reverse image & object lookup |
| **PimEyes** | `https://pimeyes.com/` | Public web image lookup |
| **Karma Decay** | `http://karmadecay.com/` | Reddit image lookup |

> **Note:** Bubble never bypasses CAPTCHAs or anti-bot checks. If a site asks for human verification or manual file selection, complete it directly on the page or tap **Browser** in the top bar.

---

### Method B — Android App Package Intent (`com.example.app`)
If you have an installed Android app that accepts shared images via `Intent.ACTION_SEND` (`image/*`), enter its **Android Package Name** in the third field:

| Field | Requirement | Example |
| :--- | :--- | :--- |
| **Engine Name** | 2–48 characters | `Pinterest Lens` |
| **Base URL** | Optional fallback URL (`https://...`) | `https://www.pinterest.com/` |
| **Android Package** | Valid package ID (`a.b` format) | `com.pinterest` |

**How to find a package name:** Open the app's Google Play Store URL — the package name is the `id=` value (e.g. `https://play.google.com/store/apps/details?id=com.pinterest` → **`com.pinterest`**). If the app is missing or refuses the intent, Bubble falls back to Android's native **Open With** chooser.

---

## 3. Custom Selected-Text Search Engines (`{query}`)

Used when you highlight plain text in **Select Text** mode and tap **Web Search** (if the selected text is a URL, Bubble turns the button into **Open Link** automatically).

| Field | Requirement | Example |
| :--- | :--- | :--- |
| **Engine Name** | 2–48 characters | `Brave Search` |
| **Query URL Template** | Valid `http://`/`https://` URL containing `{query}` | `https://search.brave.com/search?q={query}` |

#### Ready-to-Use Templates
| Engine Name | Query URL Template |
| :--- | :--- |
| **Brave Search** | `https://search.brave.com/search?q={query}` |
| **Startpage** | `https://www.startpage.com/sp/search?query={query}` |
| **Kagi** | `https://kagi.com/search?q={query}` |
| **YouTube** | `https://www.youtube.com/results?search_query={query}` |
| **GitHub** | `https://github.com/search?q={query}` |
| **Wikipedia (ID)** | `https://id.wikipedia.org/wiki/Special:Search?search={query}` |
| **Jisho (Japanese Dictionary)** | `https://jisho.org/search/{query}` |
| **KBBI Daring (Indonesian)** | `https://kbbi.kemdikbud.go.id/entri/{query}` |

---

## 4. Troubleshooting Custom Engines

| Issue | Solution |
| :--- | :--- |
| *"Engine name must be 2–48 characters."* | Use a concise name between 2 and 48 characters. |
| *"Text search template must include `{query}`"* | Include `{query}` (lowercase, inside curly braces) where keywords go. |
| **Upload rejected as too large** | Switch **Image Quality Preset** to **Balanced** or **Data Saver** (or lower *Max Image Resolution*) in the **Search** tab. |
| **Restore built-in engines** | Scroll to the bottom of the **Search** tab and tap **Reset to Default**. |
