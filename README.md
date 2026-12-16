<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/hero-dark.png">
  <img src="./.github/assets/hero-light.png" alt="Flipleaf: the light, private PDF editor for every desktop. Windows, macOS, Linux and web." width="100%">
</picture>

<br>

<p align="center">
  <a href="https://github.com/vasileiostripolidis/flipleaf/releases/latest"><img src="./.github/assets/btn-windows.png" height="52" alt="Download for Windows"></a>&nbsp;
  <a href="https://github.com/vasileiostripolidis/flipleaf/releases/latest"><img src="./.github/assets/btn-macos.png" height="52" alt="Download for macOS"></a>&nbsp;
  <a href="https://github.com/vasileiostripolidis/flipleaf/releases/latest"><img src="./.github/assets/btn-linux.png" height="52" alt="Download for Linux"></a>&nbsp;
  <a href="https://vasileiostripolidis.github.io/flipleaf/"><img src="./.github/assets/btn-web.png" height="52" alt="Open in browser"></a>
</p>

<p align="center">
  <a href="https://github.com/vasileiostripolidis/flipleaf/releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://vasileiostripolidis.github.io/flipleaf/stats/downloads-dark.svg">
      <img src="https://vasileiostripolidis.github.io/flipleaf/stats/downloads-light.svg" width="480" alt="Downloads">
    </picture>
  </a>
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech stack</a> &nbsp;·&nbsp;
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="#faq">FAQ</a> &nbsp;·&nbsp;
  <a href="#-ελληνικά">Ελληνικά</a>
</p>

<br>

## Overview

Flipleaf is a cross-platform PDF reader and editor: a small native shell (**Tauri 2 / Rust**) wrapped around a web core. Mozilla's **PDF.js** renders the documents and Google's **PDFium**, compiled to WebAssembly, handles editing. It installs in seconds, starts instantly and works fully offline.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/stats-dark.png">
  <img src="./.github/assets/stats-light.png" width="100%" alt="~6 MB installer (system web engine, no bundled Chromium) · 0 telemetry · 25 document tools · 4 targets: Windows, macOS, Linux, PWA · 2 languages: English and Greek">
</picture>

<br>

## Features

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/features-dark.png">
  <img src="./.github/assets/features-light.png" width="100%" alt="Read, Edit, Sign, Organize, Convert, Protect">
</picture>

<details>
<summary><b>Full feature list</b></summary>
<br>

| | |
|:--|:--|
| **Read** | Virtualized rendering, book and continuous layouts · thumbnails and outline · diacritic-insensitive search · presentation mode and read-aloud · light / dark themes that follow the system · English and Greek from *View → Language* |
| **Edit** | Retype existing text (font, size, style, color) · move, resize, replace and delete images · add text, images and signatures straight into the page content |
| **Sign** | Type your name in 4 script styles · draw · import a photo of your real signature with automatic background removal · generate variations · keep 12 signatures and place them with one click |
| **Organize** | Reorder, rotate, delete and insert pages · combine files in any order · split, extract, crop · headers, footers, page numbers, watermarks and Bates numbering |
| **Convert** | Images → PDF · PDF → Word (.docx), PNG / JPEG, plain text · shrink files with three compression levels |
| **Protect** | AES-256 encryption with permissions · true redaction that removes the content itself · sanitizing of metadata and attachments |

</details>

<br>

<table>
<tr>
<td width="33%"><img src="./.github/assets/edit.png" alt="Content editing"></td>
<td width="33%"><img src="./.github/assets/signature.png" alt="Signature studio"></td>
<td width="33%"><img src="./.github/assets/tools.png" alt="All tools"></td>
</tr>
<tr>
<td align="center"><sub><b>Edit PDF</b></sub></td>
<td align="center"><sub><b>Signature studio</b></sub></td>
<td align="center"><sub><b>All tools</b></sub></td>
</tr>
</table>

<br>

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/flow-en-dark.svg">
  <img src="./.github/assets/flow-en-light.svg" width="100%" alt="Animation: a PDF travels through Flipleaf in eight steps (open, allow-list, parse, render, search, edit, redact, save) while the network counter stays at 0 B">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/architecture-dark.png">
  <img src="./.github/assets/architecture-light.png" width="100%" alt="Architecture: web core (app.js, PDF.js, PDFium WASM, tools) talks over IPC to the Rust shell, which only touches allow-listed files">
</picture>

<details>
<summary><b>Data flow, step by step</b></summary>
<br>

| # | Stage | What happens |
|:-:|:--|:--|
| **1** | **Open** | The OS launches Flipleaf with a file path. Rust adds the path to an allow-list and hands the UI only that file's bytes. |
| **2** | **Parse & render** | PDF.js parses the document in a Web Worker. An `IntersectionObserver` renders only the pages near the viewport. |
| **3** | **Text layer** | A positioned text layer over each canvas provides selection, search highlights and accessibility. |
| **4** | **Annotate** | Annotations are created with the PDF.js editors and serialized with `saveDocument()`. |
| **5** | **Edit** | Content edits and document tools load the bytes into PDFium. They operate on page objects (`FPDFPageObj_*`, `FPDFText_SetText`, `FPDF_ImportPagesByIndex`, `EPDF_SetEncryption`, `EPDFText_RedactInRect`), save with `SaveAsCopy`, and hot-swap the document in the viewer. |
| **6** | **Save** | Save sends the bytes back over IPC. Rust writes only to allow-listed paths. |

</details>

<details>
<summary><b>Security model</b></summary>
<br>

| Layer | Measure |
|:--|:--|
| **Content Security Policy** | `default-src 'self'`, `connect-src` limited to IPC, `script-src 'self' 'wasm-unsafe-eval'`. No remote origins |
| **IPC surface** | 12 purpose-built commands. No generic fs or shell plugins exposed |
| **File scope** | Read/write only for files the user opened, picked in a native dialog, or has in the recent list |
| **Capabilities** | Minimal Tauri capability set: window controls only |
| **Network** | The web view has none. Rust performs the optional update check against GitHub Releases; links go to the OS browser through `open_url` (http, https, mailto only) |
| **Updates** | Signed with an Ed25519 key (minisign); unsigned or tampered packages are rejected. Never installed without confirmation |
| **Encryption** | AES-256 through PDFium's standard security handler |
| **Redaction** | Glyphs and images inside the marked area are removed from the content stream, not covered |

> [!IMPORTANT]
> Vulnerabilities: report privately, see [SECURITY.md](.github/SECURITY.md).

</details>

<details>
<summary><b>Web / PWA build</b></summary>
<br>

The same `src/` folder is deployed to GitHub Pages as an installable PWA. `platform.js` swaps the adapter: native dialogs and IPC on desktop, file picker and downloads on the web. A service worker caches the app shell for offline use. **Documents never leave the browser.**

</details>

<br>

## Tech stack

| Layer | Built with |
|:--|:--|
| **Shell** | [Tauri 2](https://tauri.app) · Rust · `tauri-plugin-dialog` · `tauri-plugin-opener` |
| **Rendering** | [PDF.js](https://mozilla.github.io/pdf.js/) 6.5 · CMaps · standard fonts · JBIG2 / OpenJPEG WASM decoders |
| **Editing** | [PDFium](https://pdfium.googlesource.com/pdfium/) → WebAssembly ([@embedpdf/pdfium](https://www.npmjs.com/package/@embedpdf/pdfium)) |
| **UI** | Vanilla ES modules · CSS custom properties (light/dark) · [Lucide](https://lucide.dev) icons · no framework, no bundler |
| **Formats** | PDF · DOCX (own OOXML + ZIP writer) · PNG / JPEG · TXT · ZIP |
| **Packaging** | NSIS · universal DMG · AppImage · PWA · signed auto-updates |
| **CI/CD** | GitHub Actions + `tauri-action` (4-target matrix) · GitHub Pages |

<br>

## Install

| Platform | Package | First launch |
|:--|:--|:--|
| **Windows** 10 / 11 | [`Flipleaf-x.y.z-Windows.exe`](https://github.com/vasileiostripolidis/flipleaf/releases/latest) | SmartScreen → *More info* → *Run anyway* |
| **macOS** 11+ <br><sub>Apple silicon & Intel</sub> | [`Flipleaf-x.y.z-macOS.dmg`](https://github.com/vasileiostripolidis/flipleaf/releases/latest) | Right-click → *Open*, or `xattr -cr /Applications/Flipleaf.app` |
| **Linux** x64 | [`Flipleaf-x.y.z-Linux.AppImage`](https://github.com/vasileiostripolidis/flipleaf/releases/latest) | Any distribution: `chmod +x` and run |
| **Browser** | [Open the web app](https://vasileiostripolidis.github.io/flipleaf/) | Chrome, Edge, Firefox, Safari. Installable as a PWA |

> [!NOTE]
> Builds are not code-signed yet, which is why the system asks once. Flipleaf registers as a handler for `.pdf`.

> [!TIP]
> **Updates.** On the first launch of each month Flipleaf checks for a new version and asks before installing. *Help → Check for updates…* checks any time, and the Help menu turns automatic checks off. One click downloads, verifies and installs the signed update, then restarts. Settings and signatures are kept.

<br>

<details>
<summary><b>Keyboard shortcuts</b></summary>
<br>

| Keys | Action | Keys | Action |
|:--|:--|:--|:--|
| <kbd>Ctrl</kbd> <kbd>O</kbd> · <kbd>Ctrl</kbd> <kbd>S</kbd> · <kbd>Ctrl</kbd> <kbd>⇧</kbd> <kbd>S</kbd> | Open · Save · Save as | <kbd>Ctrl</kbd> <kbd>E</kbd> | Edit PDF |
| <kbd>Ctrl</kbd> <kbd>P</kbd> | Print | <kbd>Ctrl</kbd> <kbd>F</kbd> | Find |
| <kbd>Ctrl</kbd> <kbd>W</kbd> | Close | <kbd>Ctrl</kbd> <kbd>D</kbd> | Properties |
| <kbd>Ctrl</kbd> <kbd>+</kbd> · <kbd>Ctrl</kbd> <kbd>−</kbd> | Zoom | <kbd>Ctrl</kbd> <kbd>1</kbd> · <kbd>0</kbd> · <kbd>2</kbd> | Actual · fit page · fit width |
| <kbd>Ctrl</kbd> <kbd>⇧</kbd> <kbd>+</kbd> · <kbd>Ctrl</kbd> <kbd>⇧</kbd> <kbd>−</kbd> | Rotate | <kbd>Ctrl</kbd> <kbd>L</kbd> | Full screen |
| <kbd>←</kbd> <kbd>→</kbd> <kbd>Home</kbd> <kbd>End</kbd> | Navigate | <kbd>V</kbd> · <kbd>H</kbd> | Select · hand |
| <kbd>Ctrl</kbd> <kbd>Z</kbd> · <kbd>Ctrl</kbd> <kbd>Y</kbd> | Undo · redo | <kbd>F4</kbd> | Sidebar |
| <kbd>Ctrl</kbd> <kbd>⇧</kbd> <kbd>Y</kbd> | Read aloud | <kbd>N</kbd> | Night reading |
| <kbd>Alt</kbd> | Menu bar | <kbd>?</kbd> | Shortcut sheet |

<kbd>⌘</kbd> replaces <kbd>Ctrl</kbd> on macOS.

</details>

<br>

## FAQ

<details>
<summary><b>Is it free?</b></summary>
<br>

**Yes**, every feature, including the 25 document tools. Any future paid tier applies only to future versions.

</details>
<details>
<summary><b>Does it phone home or expire?</b></summary>
<br>

**No.** There is no server dependency, no license check, no telemetry and no expiry date. The only network request is the optional update check, which sends nothing about you or your files.

</details>
<details>
<summary><b>Will my edits show up in other PDF readers?</b></summary>
<br>

**Yes.** The output is standard PDF. Annotations, signatures and form data render in any compliant reader.

</details>
<details>
<summary><b>Are the signatures legally binding?</b></summary>
<br>

They are image-based *simple electronic signatures* under eIDAS, not certificate-based or qualified signatures. Their legal weight depends on the document and the law that applies.

</details>

<br>

## Privacy & license

| | |
|:--|:--|
| **Privacy** | No accounts, analytics, crash reporting or ads. Documents, settings and signatures stay on the device. → [PRIVACY.md](legal/PRIVACY.md) |
| **License** | [All rights reserved](LICENSE) · End-user terms: [EULA.md](legal/EULA.md) |
| **Security** | [SECURITY.md](.github/SECURITY.md) |
| **Third parties** | PDF.js (Apache-2.0), PDFium (BSD-3-Clause), EmbedPDF build (MIT), Tauri & Rust crates (MIT/Apache-2.0), Lucide (ISC), fonts (OFL-1.1) · [THIRD-PARTY-NOTICES.txt](legal/THIRD-PARTY-NOTICES.txt) |

<br>

## 🇬🇷 Ελληνικά

**Flipleaf**: ελαφρύ πρόγραμμα ανάγνωσης και επεξεργασίας PDF για Windows, macOS, Linux και web. Λειτουργεί εντελώς offline, χωρίς λογαριασμό και χωρίς τηλεμετρία.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/flow-el-dark.svg">
  <img src="./.github/assets/flow-el-light.svg" width="100%" alt="Κινούμενη εικόνα: ένα PDF περνά από οκτώ βήματα μέσα στο Flipleaf (άνοιγμα, allow-list, ανάλυση, απόδοση, αναζήτηση, επεξεργασία, redaction, αποθήκευση), ενώ ο μετρητής δικτύου μένει στο 0 B">
</picture>

| | |
|:--|:--|
| **Λήψη** | [Releases](https://github.com/vasileiostripolidis/flipleaf/releases/latest) → `…Windows.exe`, `…macOS.dmg` ή `…Linux.AppImage` · ή [έκδοση web](https://vasileiostripolidis.github.io/flipleaf/) |
| **Πρώτη εκκίνηση** | Windows → *Περισσότερες πληροφορίες → Εκτέλεση οπωσδήποτε* · Mac → δεξί κλικ → *Άνοιγμα* |
| **Ανάγνωση** | φωτεινό/σκούρο θέμα, αναζήτηση, σχόλια |
| **Επεξεργασία** | κείμενο και εικόνες μέσα στο PDF |
| **Υπογραφές** | πληκτρολόγηση, σχεδίαση, εισαγωγή φωτογραφίας, αυτόματη δημιουργία |
| **25 εργαλεία** | οργάνωση, συνδυασμός, διαχωρισμός, μετατροπή σε Word, εικόνες ή κείμενο, συμπίεση, φόρμες, κρυπτογράφηση AES-256, redaction, σύγκριση |
| **Τεχνολογία** | Tauri 2 (Rust) · PDF.js · PDFium σε WebAssembly · vanilla JS |
| **Ενημερώσεις** | μία φορά τον μήνα η εφαρμογή ελέγχει για νέα έκδοση και, αν υπάρχει, την εγκαθιστά με ένα κλικ· από *Βοήθεια → Έλεγχος για ενημερώσεις…* οποιαδήποτε στιγμή |
| **Απόρρητο** | τα αρχεία δεν φεύγουν ποτέ από τη συσκευή |
| **Άδεια** | δωρεάν χρήση · με την επιφύλαξη παντός δικαιώματος · όροι χρήσης [EULA.md](legal/EULA.md) |

<br>

<p align="center"><sub>© 2026 Vasileios Tripolidis · The application, its code, name and logo are the property of the author (EULA §2–3).</sub></p>
