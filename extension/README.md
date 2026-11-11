# dan-tts Reader (browser extension)

Read any web page, or just the part you select, aloud in Microsoft's natural voices, with each word highlighted as it's spoken. **No server, no account, free.** The extension talks to the voice service directly using the [dan-tts engine](../engine/).

Works in **Chrome, Edge, Brave, Arc, Vivaldi and Opera** (Chromium 116+) and **Firefox 140+**. Safari isn't supported.

## Install (about a minute)

1. Download this repo: **Code → Download ZIP** on GitHub, then unzip it. Or `git clone` it.
2. Open your browser's extensions page: `chrome://extensions` (or `brave://extensions`, `edge://extensions`).
3. Turn on **Developer mode** (top-right toggle).
4. Click **Load unpacked** and choose the **`extension`** folder inside the repo.
5. Optional: pin **dan-tts Reader** to the toolbar from the puzzle-piece menu.

To update later, pull or download the repo again and click the ↻ reload button on the extension's card.

## Install in Firefox

Firefox uses its own build of the same code:

1. **Get the Firefox build.** On GitHub, open **Actions** → the latest green **CI** run → **Artifacts** → download **dan-tts-firefox** and unzip it. Or, with Node installed, run `node scripts/build-firefox.mjs`, which writes `dist/firefox/`.
2. **Try it now:** go to `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on…** → pick `manifest.json` in that folder. Firefox removes temporary add-ons when it restarts.
3. **Keep it permanently:** release Firefox only installs signed add-ons. Signing for your own use is free:
   - Create a free account at https://addons.mozilla.org/developers/.
   - Choose **Submit a New Add-on** → **On your own**, and upload `dist/dan-tts-firefox.zip` (or zip the folder from step 1).
   - Mozilla's automated checks sign it, usually within minutes. Download the signed `.xpi` and open it in Firefox.

   It stays private: "On your own" add-ons aren't listed on the site. Alternatively, Firefox Developer Edition or Nightly can run unsigned add-ons if you set `xpinstall.signatures.required` to `false` in `about:config`.

## Use

| To… | Do this |
|---|---|
| Read the whole page | Click the toolbar icon, press **Alt+Shift+R**, or right-click the page → **Read this page aloud** |
| Read part of a page | Select text, then press **Alt+Shift+R** or right-click → **Read selection aloud** |
| Send to the web app | Right-click the page or a selection → **Send to Dan's TTS web app** to open it in the full app (batch, export, downloads). Sends your selection, or the whole page. |
| Read a PDF | Press **Alt+Shift+R** (or click the icon) while viewing a PDF online. For a PDF on your computer, right-click the toolbar icon → **Read a PDF file…** and drop it in. |

**Reading a page** opens a clean, distraction-free view of the article (menus, ads and sidebars are removed). It highlights each word and scrolls along with the reading.

- **Click any word** to jump there.
- **Space** plays or pauses, **← →** move between paragraphs, **Esc** closes.

**Reading a selection** highlights words right on the page.

The control bar has previous/next, play/pause, **speed (0.75×–3×)**, and a **voice picker with 322 voices in dozens of languages**. Your speed and voice are remembered.

**Continue to the next page.** When a page has a "next" link on the same site (a book read chapter by chapter, an article split over several pages), **Next: …** appears at the end of the text with **Continue ▸** and **Always on this site**. Continue loads the next page into the reader without leaving the tab and keeps reading; each page keeps its own place in the library. Always on this site does that by itself whenever a page ends there, after a three-second countdown you can stop (**Stay here**; **Turn off for this site** forgets the choice). Closing the reader afterwards reloads the tab on the page you reached. Links to other sites are never followed.

**Server voices (optional).** Edge voices are spoken by Microsoft's Edge voice service straight from your browser and never go through the project's own server. The picker can also list voices from other providers, such as ElevenLabs, that the project's voice server holds a key for. They appear in their own group ("ElevenLabs · via your server") and the text being read is sent to that server, using the provider's credits. The server is set on the extension's options page (Chrome: right-click the icon → Options; Firefox: about:addons → dan-tts Reader → Preferences; default: the project's Cloudflare Worker, which the extension asks for its voice list when the picker opens). Leave it empty to list Edge voices only. Server voices are fetched one paragraph at a time, and the next paragraph only once the current one is mostly played, so stopping early costs little.

**Books from archive.org.** Click **Find books** in the library (or open `book.html` from the extension folder) to search [archive.org](https://archive.org)'s free books. Pick one to see its chapters, then read a chapter with the same reader. Each chapter keeps its own place in the library. You can also paste a link to any EPUB into the search box (the first time, dan-tts asks for permission to download from that site), or click **Open an EPUB file…** to read one from your computer. Only plain EPUBs are read; DRM-protected files and archive.org's lending-library books can't be opened here.

**PDFs** open in dan-tts' own PDF reader, because the browser's built-in viewer can't be read by extensions. It rebuilds paragraphs, drops running headers, footers and page numbers, rejoins words hyphenated across lines, and then reads with the same highlighting, click-to-jump and resume. It works with normal PDFs, and with **scanned, image-only PDFs** too: their text is recognized on your own computer (with [tesseract.js](https://github.com/naptha/tesseract.js)) the first time you open them. That takes a few seconds per page, with a progress readout, and the result is saved so reopening is instant. The English language data ships with the extension, so nothing is downloaded. The first time you read a PDF from a site, the extension may ask for permission to download from that site.

**Resume and library.** Every page you read keeps its place, and reopening the reader there picks up where you stopped ("Resumed" shows in the bar). **⟲** starts over from the beginning. Right-click the toolbar icon and choose **Open library** to see everything you've read, with progress and when you last read it. If a page's text has changed since you last read it, the reader starts from the top. Progress is stored only in your browser.

Change the shortcut at `chrome://extensions/shortcuts`.

## Permissions, and why

| Permission | Why |
|---|---|
| `activeTab`, `scripting` | Lets the reader into a tab only when you click, use the menu or press the shortcut. It doesn't run on every page you visit. |
| Access to `speech.platform.bing.com` | The voice service. |
| Access to `archive.org` | Searching for books and downloading their EPUB files, when you use **Find books**. |
| `declarativeNetRequest` | The service only answers requests that look like Edge's built-in Read Aloud, so the extension sets two request headers. The rule applies **only to the extension's own requests**: websites can't use it. |
| `offscreen` | Plays audio in a hidden extension page, so a site's security settings can't block playback. |
| Content security policy `'wasm-unsafe-eval'` | Lets the extension's own pages run WebAssembly, which text recognition needs. It doesn't allow `eval()` or any code from the internet; everything that runs ships inside the extension. |
| Optional: access to a site (asked once per site) | Only requested when you read a PDF hosted there, so the PDF can be downloaded into the reader. |
| `contextMenus`, `storage` | The right-click items, plus remembering your voice, speed and reading positions. These stay in your browser. |

Nothing you read is sent anywhere except the text itself, which goes to Microsoft's voice service to be spoken. dan-tts uses Microsoft Edge's Read Aloud service unofficially, the way the edge-tts library does. It is for personal use, is not affiliated with Microsoft, and can stop working at any time. See [`docs/edge-terms-decision.md`](../docs/edge-terms-decision.md) for what is and isn't distributed publicly. Scanned pages are recognized locally, with language data that ships with the extension; nothing else is downloaded.

## Limitations
- Books: chapters are read from the EPUB's text. Pictures, footnote popups and layout are skipped, and some scanned books have poor text.
- Pages the browser protects (`chrome://` pages, the Web Store) can't be read. The toolbar icon briefly shows ✕.
- Text recognition is English-only for now and takes a few seconds per page, so a scanned book takes a while the first time. Very low-quality scans recognize poorly. PDFs on your computer opened in a browser tab need **Allow access to file URLs** turned on for dan-tts at `chrome://extensions`, or use **Read a PDF file…** instead.
- Pages built entirely in JavaScript are read once they've loaded, since the extension reads what's on screen. Very unusual layouts may extract imperfectly; selecting the text you want always works.
- Long pages are read paragraph by paragraph, with the next one prepared while the current one plays. Jumping far ahead takes a second or two to load.

## Development
- `background.js` handles entry points, the header rule and message relay. `offscreen.js` runs the engine and plays audio. `content.js` handles extraction, the reader UI, highlighting, saving progress and continuing to the next page (`lib/next-link.js` finds that link). `library.html` and `library.js` are the library page. `book.html` and `book.js` are the archive.org book pages; `lib/archive.js` searches archive.org, `lib/epub.js` unpacks EPUBs, and `lib/book-files.js` keeps EPUBs opened from the computer in IndexedDB so each chapter page can reload them. Book chapters can't have scripts injected, so `background.js` sends them the reader's messages by runtime message tagged with the tab id. `pdf-reader.html` and `pdf-reader.js` are the PDF reader, using `lib/pdf-text.js` for paragraph reconstruction.
- `engine/` and `lib/chunk-text.js` are **copies**. Edit `engine/src/` or `static/chunk-text.js`, then run `node scripts/sync-extension.mjs`. CI fails if they drift.
- `lib/Readability.js` is Mozilla's [Readability](https://github.com/mozilla/readability) 0.6.0, `lib/pdfjs/` is Mozilla's [pdf.js](https://github.com/mozilla/pdf.js) 6.4.299 legacy build, and `lib/tesseract/` is [tesseract.js](https://github.com/naptha/tesseract.js) 7.0.0 (SIMD + LSTM core only). All are Apache 2.0, with licenses alongside.
- **Firefox:** `node scripts/build-firefox.mjs` produces the Firefox build. Only the manifest differs: Firefox uses a background page instead of a service worker, and it has no offscreen documents, so the background page imports `offscreen.js` and plays audio itself. While reading, pages ping the background every 10 s, because Firefox suspends idle background pages after about 30 s, which would stop the audio.
- Tests: `node --test extension/test/align.test.js extension/test/pdf-text.test.js` (offline). `node extension/test/e2e.mjs` runs Chromium with Playwright (49 checks, including a stand-in voice server for provider voices). `FIREFOX_PATH=… PUPPETEER_MODULE=… node extension/test/e2e-firefox.mjs` runs Firefox via WebDriver BiDi with puppeteer-core (15 checks). Both need network access to the live voice service, and CI runs both on every change. Without `CHROMIUM_PATH`, the Chromium test uses Playwright's full Chromium (its default headless browser can't load extensions).
