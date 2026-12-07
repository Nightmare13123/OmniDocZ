[README.md](https://github.com/user-attachments/files/35962908/README.md)

<div align="center">

<img src="app_logo.png" alt="OmniDocZ logo" width="72" height="72">

# OmniDocZ

**Edit PDFs, convert documents, work with spreadsheets, clean up scans, and protect files on your PC.**

Combine PDFs, Word and OpenDocument files, spreadsheets, and images in one offline workspace. Edit native or scanned text in place, sign and fill PDFs directly in the editor, convert between PDF, DOCX, ODT, XLSX, and ODS with high fidelity, extract or merge files visually, protect documents and images in one pass, and process dual batches locally.

<p>
  <a href="https://github.com/Nightmare13123/OmniDocZ/releases/latest">
    <img src="https://img.shields.io/badge/Download_for_Windows-Latest_Release_%28.exe%29-2563EB?style=for-the-badge&amp;labelColor=1D4ED8&amp;logo=windows&amp;logoColor=white" alt="Download OmniDocZ for Windows from GitHub Releases" width="481" height="36">
  </a>
</p>

**Windows 10 / 11 (64-bit) · Free and ad-free · Local processing · 6 languages**

[Download](#download-and-install) · [Documents & PDFs](#documents-and-pdfs) · [Spreadsheets](#spreadsheets-excel-mode) · [OCR & Text](#ocr-and-text-extraction) · [Images](#image-tools) · [Security & Forms](#security-and-forms) · [Batch & Settings](#batch-processing-and-preferences)

<p>
  <img src="docs/screenshots/editor.png" alt="OmniDocZ Editor with in-place PDF text editing, signatures, and annotation tools" width="880">
</p>

</div>

## Download and install

1. Open the [latest release](https://github.com/Nightmare13123/OmniDocZ/releases/latest).
2. Under **Assets**, download **`OmniDocZ-Setup-<version>.exe`**.
3. Run the installer and open **OmniDocZ**. Drag files into any tab or click **Browse File** to begin; the interactive guide walks through all 7 tabs on first launch (and can be skipped anytime with `Esc`).

Document processing runs locally on 64-bit Windows 10 or 11 with no account or subscription. An internet connection is used only for downloads, optional SHA-256-verified add-on bundles, and update checks. Available in **English, Spanish, French, Portuguese, German, and Italian** (auto-detected from Windows, defaulting to English if another system language is set).

| Release asset | What it gives you |
| --- | --- |
| `OmniDocZ-Setup-<version>.exe` | The Windows desktop application (pre-warms private `.ttc` font collections during setup for fast startup). When updating, choosing the light install or unchecking AI preserves your existing AI engine with zero re-download. |
| `ai_bundle.zip` *(via `ai-bundle` tag)* | Optional offline AI for OCR on scanned pages, automatic background removal, and AI line-art outlines & silhouettes. Downloaded automatically when selected during setup, or install, update, and repair it anytime from the bottom-bar AI indicator (or **AI component…** in the version menu). |
| `fonts_bundle_essential.zip` and `fonts_bundle_full.zip` | Optional typeface collections (**20** core families or **63** full families) for document editing. Install during setup or via **Get more** in the editor’s font menu. You can also import your own `.ttf`/`.otf` fonts. |

## Documents and PDFs

### Edit and compose

- **Edit text in place:** Turn on **Edit Text** to modify native or scanned PDF text directly on the page. OmniDocZ matches the original font, size, color, and ink intensity, applies formatting to selected words within a line, runs in-place OCR extraction in the background without freezing the UI, and preserves selectable text, bookmarks, native hyperlinks, and form fields on PDF export.
- **Compose from scratch or build on existing files:** Add formatted text with paragraph alignment, movable floating text boxes (with direct text selection, styling, and configurable wrap width), floating resizable images, clickable hyperlinks, and editable tables (with XLSX/ODS/CSV export). Typing or pasting past the bottom margin automatically creates a continuation page and flows overflow text, formatting, and hyperlinks onto it (reversible with `Ctrl+Z` / `Ctrl+Y`).
- **Sign and fill directly on the page:** Open **Sign PDF** right from the Editor toolbar to draw a signature (3 ink colors, stroke undo, and **Save PNG**), import a scanned signature (with automatic white-background cleanup), or stamp a transparent/paper-matched text seal—movable and resizable on the page, with optional incremental **PAdES** cryptographic sealing (`.pfx`/`.p12`) on PDF save. Use **Fill Form** on the same toolbar to complete interactive PDF forms.
- **Draw, highlight, and adjust pages:** Annotate smoothly with pen, highlighter, and stroke eraser tools (with full undo/redo), zoom fluidly from the bottom bar, rotate pages, and change page dimensions (Letter, A4, Legal, Square, or custom—keeping vector text and editable tables when exporting to `.docx`). The toolbar adapts automatically to compact windows down to `900 × 650`.
- **Ready-to-use typography:** Choose from 100+ fonts in the editor (including 25 bundled open-source families and a recent-fonts shortcut), expand with optional packs, or add your own `.ttf`/`.otf` fonts—cached locally as private `.ttc` collections for fast launches without system-wide installation.

### Convert, extract, and merge

- **High-fidelity offline conversion:** Convert directly between **PDF**, **Word (`.docx`)**, and **OpenDocument (`.odt`)** with no Microsoft Office or LibreOffice required—preserving layout, styles, headings, multilevel lists, editable tables (column widths, borders, shading, merged cells), clickable hyperlinks, headers/footers, and embedded media (including scan, vector, and OCR rescue in `PDF → ODT`). Saving an unmodified `.docx`, `.odt`, `.xlsx`, or `.ods` to the same format performs a SHA-256 verified byte-for-byte atomic copy.
- **Extract & Merge workspace:** Switch between dedicated **Extract** and **Merge** modes at the top right, each with its own file queue, live counters, and marquee drag-selection (drag box, `Shift+Click`, or `Ctrl+Click`).
  - **Extract:** Browse thumbnails across one or more documents, open full-page previews, select pages visually or with presets and ranges, reorder the output sequence directly, and apply size limits, watermarks, or page numbering.
  - **Merge:** Combine mixed PDFs, Word/ODT docs, spreadsheets, and images using high-capacity streaming-queue hardware limits. Double-click any queued file to open **Pages to include**—omit pages, type custom or descending ranges (such as `3-1`), or adjust per-file page order with **Order…** before merging.
- **Visual editing & table consolidation:** Load mixed formats into the **Editor** whenever you want full visual editing—reorder source files, rearrange, rotate, delete, and insert blank pages via thumbnails, or use **Consolidate tables** to review worksheets and document tables before saving them to a workbook.

<p align="center">
  <img src="docs/screenshots/extractor.png" alt="OmniDocZ Extract and Merge workspace with Extract and Merge modes, page thumbnails, and output ordering" width="880">
</p>

<p align="center">
  <img src="docs/screenshots/merge_pages.png" alt="OmniDocZ Merge per-file Pages to include dialog showing custom page ranges and visual page reordering" width="760">
</p>

### Preview, optimize, and export

- **Limit maximum size (MB):** Set an exact `≤` maximum size in MB and pick **Keep original quality**, **Balanced**, **High**, or **Ultra** quality across **Settings & Preferences** (Docs & Excel), **Batch Processing**, **Extract & Merge**, and **Advanced Security**—including on documents and spreadsheets created from scratch. Content-aware compression works across **PDF**, **DOCX**, **ODT**, **XLSX**, **ODS**, **PNG**, **JPEG**, and **WebP**, optimizing embedded media natively inside Office/ODF packages without routing through PDF or losing formatting and formulas; clicking any quality tier syncs the MB target to that tier’s minimum.
- **Native branding and pagination:** Add text or logo watermarks (adjustable opacity) and headers, footers, and page numbers (custom placement, format, font, starting number, and cover-page skipping). Watermarks and pagination apply **natively via XML** inside **DOCX**, **XLSX**, **ODT**, and **ODS**—and watermarks apply directly to images—preserving editability without a PDF round-trip.
- **Live Preview & quick return:** **Live Preview** is enabled by default (and remembered across sessions) so you see color inversion, watermarks, and page numbering applied in real time before saving. Reopen your last 3 documents anytime from **Recent files** on **Settings & Preferences**.

| Task | Supported formats and options |
| --- | --- |
| Open, convert, or merge documents | PDF, Word `.docx`, Writer `.odt`, Excel `.xlsx` / `.xls`, Calc `.ods`, `.csv`, PNG, JPEG, and WebP |
| Export documents or extracted pages | PDF, DOCX, ODT, PNG, and JPEG (`XLSX`, `ODS`, and single-sheet `CSV` unlock automatically—highlighted in green—when working with spreadsheets, detected document tables, editable editor tables, or reviewed table extractions) |
| Extract tabular data | Review detected PDF tables in **Extract & Merge** or native Word and ODT tables from **Settings & Preferences → Extract tables** before opening them as sheets or exporting to XLSX/ODS (or a single selected table to CSV). |

*Output options follow the active source content so text-only PDFs, plain documents, and images stay in document/OCR flows rather than creating empty spreadsheets.*

<p align="center">
  <img src="docs/screenshots/workspace.png" alt="OmniDocZ Settings and Preferences with live preview, maximum file size target, export options, and recent files" width="880">
</p>

## Spreadsheets (Excel Mode)

Open or create workbooks, convert accurately between Excel and Calc, clean up extracted tables, reuse any selected range as an editable table inside a document, save atomically, or export a paginated PDF ready to combine with other files.

| Area | What you can do |
| --- | --- |
| **Compact editor & quick panel** | Work from a streamlined, keyboard-accessible top bar (**Back to document**, **Save workbook**, **Undo**, plus **File**, **Format**, **Data**, and **More** menus; toggle the full advanced ribbon anytime with `Ctrl+F1`). In the Excel view of **Settings & Preferences**, monitor workbook status and unsaved changes, switch the **Active sheet**, launch **Open in Editor**, reopen up to 3 **Recent workbooks**, run cleanup toggles, configure `≤` MB size limits & **PDF options…**, open **PDF Preview**, or **Save copy**. |
| **Fast virtualized grid** | Virtualized rendering across all sheet sizes keeps opening workbooks, switching between Docs and Excel (preserving active sheet, focus, selection, scroll position, edits, and undo history), and jumping between sheet tabs fast and flicker-free. Large files load in the background with a cancellable notice. Add, rename, duplicate, reorder, and color-code tabs; insert, delete, hide, and resize rows/columns; freeze panes, zoom, and fit cleanly down to `900 × 650`. |
| **Formulas & data cleanup** | Use common formulas (`SUM`, `SUMIFS`, `IF`, `COUNTIF`, `VLOOKUP`, `XLOOKUP`, and more), AutoSum, auditing, and automatic or manual recalculation (including recalculating uncached `.xlsx` formulas on open). Clean sheets from the **Data** menu or **Settings & Preferences** quick-cleanup toggles with live counters (**Text to number**, **Delete empty rows**, **Remove duplicates**, **Auto-fit columns**, and **Format selection**)—apply immediately with Undo or automatically on save. |
| **Recover & reuse tables** | Review detected PDF tables (**Extract & Merge**), native `.docx`/`.odt` tables (**Settings & Preferences → Extract tables**), or mixed batches (**Consolidate tables**) with source provenance and preview before opening as sheets or exporting. Insert any selected spreadsheet range into the active document as an editable table (preserving empty cells, with confirmation, 50-row editor cap, and document Undo), or export editable document tables directly to XLSX/ODS/CSV. |
| **PDF Preview & sharing** | Preview exact page breaks before exporting the **Active sheet only** or **Whole workbook** to PDF, with paper size, orientation, margins, print area, fit columns to 1 page wide, hidden rows/columns respected, optional watermarks, color inversion, and `≤` MB size/quality controls—then combine the resulting PDF with other documents in OmniDocZ. |

<p align="center">
  <img src="docs/screenshots/excel.png" alt="OmniDocZ Spreadsheets in Excel Mode with virtualized grid, compact toolbar, formula bar, and sheet tabs" width="880">
</p>

### Spreadsheet format differences & saving complex workbooks

| Format | What is saved / supported |
| --- | --- |
| **XLSX** | Multi-sheet workbook preserving supported formulas, cell types and formatting, borders, column widths/row heights, merged cells, hidden rows/columns, hyperlinks, comments, and leading-zero text codes (e.g. `00123`), with native XML stamping and direct package `≤` MB optimization. Unmodified files use a byte-for-byte SHA-256 atomic copy; `Ctrl+S` always saves atomically. |
| **ODS** | High-fidelity multi-sheet OpenDocument spreadsheet with bidirectional **Excel ↔ OpenFormula** (`of:=...`) formulas, cell types, formatting, borders, merged cells, widths/heights, hidden rows/columns, hyperlinks, comments, print setup, native XML stamping, and direct package `≤` MB optimization. |
| **CSV** | Single active sheet (evaluated values, no styles), preserving the detected delimiter (`,`, `;`, tab, `|`) and text codes. Exporting a CSV copy leaves the open multi-sheet workbook untouched. |
| **XLS** | Read-only import of cell values; saving prompts to write a new `.xlsx` copy without overwriting the original `.xls` file. |
| **PDF** | Paginated output matching **PDF Preview** (active sheet or whole workbook, page setup, print area, hidden rows/columns, watermark, inversion, and size target). |

> **Tip for complex third-party workbooks:** Macros (`.xlsm`), pivot tables, and unsupported Excel-specific functions are outside the spreadsheet editor’s native scope (unsupported formula text is preserved, while Excel recalculates cached values when reopened). Use **Save copy** to keep the original third-party workbook intact.

## OCR and text extraction

- **Auto-crop and deskew scans:** Trim dark borders, center the page, and straighten tilted scans in one step (**Auto-Crop & Deskew**), adjust the four corners manually for perspective correction, or straighten content on its own.
- **Guided scan preparation & responsive OCR:** Before running in-place OCR editing, OmniDocZ detects tilted or uncropped scans and suggests adjusting them first for cleaner text alignment. In-place OCR extraction runs in a cancellable background worker so the interface stays responsive while scanning.
- **Create searchable PDFs:** Use **Make PDF Searchable** to overlay a selectable, searchable text layer onto scanned PDFs or images without altering their look, with language profiles (European/Spanish or English), selectable resolution (150–450 DPI), and optional image enhancement.
- **Formatted Text Extractor:** Open **PDF**, **DOCX**, **ODT**, **plain text (`.txt`)**, or scanned images in **Text Extractor** (with a live inline progress bar and **Cancel** button) to recover, clean up, and export editable content—or use **Extract Text** in the editor to copy text from any region. Imports preserve **Heading 1**, **Heading 2**, **bold**, *italic*, underline, and structured tab-delimited tables (including on RapidOCR scans, multi-column digital PDFs, and borderless tables), paired with a minimalist toolbar (`Normal` / `Heading 1` / `Heading 2`, `B` / `I` / `U`, Undo/Redo, and undoable **Clear**) and export to **PDF**, **DOCX**, **ODT**, **Markdown (`.md`)**, **Plain Text (`.txt`)**, or **Clipboard**.

*OCR on scanned pages and images requires the optional local AI component.*

<p align="center">
  <img src="docs/screenshots/text_extractor.png" alt="OmniDocZ Text Extractor with formatted headings and tables, minimalist toolbar, and Markdown, plain text, and document export" width="880">
</p>

## Image tools

| Tool | What you can do |
| --- | --- |
| **AI background removal** | Remove backgrounds locally in batch and save transparent PNGs. Choose between **Balanced** (ISNet), **Maximum detail** (BEN2 FP16), and **Ultra Fast** (Silueta) modes, with background pre-warming, hardware guidance, automatic model fallback, and optional edge cleanup. Dropped images are automatically checked for batch processing, with click-and-drag multi-toggle and empty-area deselection. |
| **Manual cleanup** | Fine-tune transparency and edges by hand with brush, eraser, selection, and crop tools with undo support. |
| **Outlines & silhouettes** | Generate continuous, closed coloring-page line art with the local AI **Contour FP16** model, or trace outer perimeter silhouettes for stickers, logos, and stencils with AI subject isolation (ISNet / Silueta). Includes an instant offline classic engine when AI isn’t installed—saving as JPEG (white background) or transparent PNG. |
| **A4 layouts & image viewer** | Lay out images or PDF pages into printable albums or contact sheets (1, 2, 3, 4, 6, or 8 per page, or automatic layout preserving proportions), and inspect files in the built-in viewer with fit-to-window, actual size, dimensions, and file size. |

*AI background removal, AI Contour line art, and automatic silhouettes use the optional local AI component; manual cleanup, classic outlines, A4 layouts, and the viewer work without it.*

<p align="center">
  <img src="docs/screenshots/images.png" alt="OmniDocZ Image Processor with AI background removal, Contour line-art outlines, batch checkmarks, and A4 PDF layouts" width="880">
</p>

## Security and forms

Protect PDFs, Office and OpenDocument files, and images in a single atomic workflow—or sign and fill PDFs directly inside the Editor.

| Tool | What you can do |
| --- | --- |
| **Multi-format protection & unlock** | In **Advanced Security**, load **PDF**, **Word (`.docx`)**, **Excel (`.xlsx`)**, **OpenDocument (`.odt`, `.ods`)**, or **images (`.png`, `.jpg`, `.jpeg`, `.webp`)**—controls adapt dynamically and switch automatically between **Protect & Encrypt** and **Unlock** (including restriction-only files without an open password). Apply **AES-256** open encryption, PDF permissions (print, copy, modify), **DOCX/ODT** read-only locks, **XLSX/ODS** sheet & workbook structure protection, native watermarks, color inversion, and `≤` MB limits—or wrap images into an AES-256 encrypted PDF—chaining optional redaction and metadata cleanup into one atomic save. |
| **Permanent redaction & image censoring** | Mark areas visually or find all matches of a phrase (deduplicated) to permanently strip underlying PDF text and images, or censor sensitive image regions with solid blackout or irreversible pixelation—standalone or chained inside **Advanced Security**. |
| **Metadata, XMP & EXIF/GPS cleanup** | Inspect, edit, or strip document properties and hidden **XMP XML** on PDFs, Office properties on **DOCX/XLSX**, `meta.xml` on **ODT/ODS**, and **EXIF/GPS** metadata on images (with automatic GPS detection)—standalone, in **Advanced Security**, or across files in **Batch Processing**. |
| **Visual & PAdES signatures (Editor)** | Accessible directly from the **Editor** toolbar (**Sign PDF**): draw on an interactive pad (3 ink colors, stroke undo, **Save PNG**), upload a scanned signature (auto transparent background cleanup), or stamp a transparent/paper-matched text seal—movable and resizable on the page—plus optional incremental `.pfx`/`.p12` **PAdES** cryptographic sealing on PDF save. |
| **Interactive forms (Editor)** | Fill PDF form fields directly from **Fill Form** on the **Editor** toolbar (text boxes, checkboxes, radio groups, dropdowns, and multi-select lists, including on rotated pages) and save an editable or flattened copy. |

<p align="center">
  <img src="docs/screenshots/security.png" alt="OmniDocZ Multi-Format Advanced Security workspace for PDF, Office, OpenDocument, and image protection" width="880">
</p>

## Batch processing and preferences

- **Dual-Batch Processing & live preview:** Configure and run **2 independent batches** (**Batch 1** and **Batch 2**) in a single execution—each with its own file queue, target format, optional separate subfolder, marquee drag-selection for multi-file removal or one-click transfer between slots, and atomic file writes. Double-click (or press `Enter` on) any queued file for **on-demand preview** of images, PDFs, Word/ODT documents, and spreadsheets with dual page and queue navigation.
- **Format-aware option cards:** Manage settings cleanly through 3 modals—**Quality & Size** (quality levels, `≤` MB limit with mixed-format budgeting, and mutually exclusive **Lossless Compression** for PDF, DOCX, ODT, XLSX, and ODS), **Visuals & Content** (rotation, color inversion, native XML/PIL watermarks and page numbering), and **File Security** (**Strip Metadata (XMP / EXIF / Properties)**, format-aware AES-256 encryption, and permissions/edit locks). When keeping the **Original** format on mixed queues, live compatibility counters (`k/n`) and alert banners clearly highlight which options apply to each file group.
- **Hardware-aware performance:** Automatically profiles RAM (5 tiers), CPU, and dedicated GPU/VRAM (via DXGI and Windows registry) to pick CPU vs. GPU safely and set separate limits for the visual **Editor** vs. high-throughput streaming queues (**Batch**, **Extract & Merge**, and **Images**), with manual overrides and re-analysis in **Settings**.
- **Built for daily use:** Switch among 6 interface languages, drag and drop files onto any tab, jump back into **Recent files** or **Recent workbooks**, replay the interactive guide (**17 essential steps** across all 7 tabs plus an optional **14-step advanced tour**), manage app and SHA-256-verified AI/font bundle updates from the bottom bar (with a non-blocking banner whenever an AI bundle update is needed), and send feedback directly from the app.

<p align="center">
  <img src="docs/screenshots/batch.png" alt="OmniDocZ Dual-Batch Processing workspace with two independent batch slots, format-aware cards, and File Security" width="880">
</p>

---

OmniDocZ is developed by **NightmareZDev** and is part of **NightmareZProtocol**. If the app helps with your work, you can [support its development on Ko-fi](https://ko-fi.com/nightmarezdev).
