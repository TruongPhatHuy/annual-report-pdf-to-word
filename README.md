# Annual Report PDF to Word (Client-Side AI)

An AI-powered web application that converts complex Annual Report PDFs into structured Markdown and native Microsoft Word (.docx) documents, running **entirely in your browser**.

🚀 **Live Demo:** [Try the application here!](https://annual-report-pdf-word-converter.ai.studio/)

<img width="908" height="477" alt="Screenshot 2026-11-18 222655" src="https://github.com/user-attachments/assets/e484486e-c8a1-4d5d-8ab0-5f8ae4144149" />

## Overview

Annual reports are notoriously difficult to process automatically due to multi-column layouts, nested financial tables, and complex hierarchies. Traditional PDF extractors often produce broken text blobs.

This project leverages the **Google Gemini API** (Gemini 3.1 Flash Lite, 3.8 Flash, 4 Hydrogen, and 4 Argon Pro) to deeply understand document semantics. It reconstructs layouts, stitches broken tables across pages, and generates clean, editable Markdown and DOCX files.

**Privacy First:** Your PDF splitting, Markdown merging, and Word generation run entirely in your browser, while a lightweight Express proxy (`/api/gemini/extract`) forwards each chunk using your in-memory personal Gemini API Key directly to Google's API without storing files or keys on disk.

---

## Features

✅ **Browser-First Processing:** PDF chunking, review, and `.docx` generation run locally in the browser; no database or file storage on the server.

✅ **Smart Chunking & Auto-Splitting:** Bypasses API context and payload limits by splitting PDFs into batches and automatically halving oversized or truncated chunks.

✅ **Rate-Limit Handling:** Built-in sliding-window `GlobalRateLimiter`, 429 error classification (`daily` / `per_minute` / `unclear`), auto-retry, and exponential backoff.

✅ **Advanced Table Reconstruction:** Accurately converts complex PDF tables into Markdown/Word tables and stitches tables across page/chunk boundaries.

✅ **Native Word Export:** Generates real `.docx` files (Times New Roman, Justified, 10pt, A4) using `docx`.

✅ **Interactive Review & Validation:** Compare original PDF pages side-by-side with generated Markdown, jump directly to flagged tables, and export `.docx`, `.md`, or JSON validation reports.

---

## How It Works (The Pipeline)

```text
            Annual Report PDF (Browser)
                    │
                    ▼
        ┌────────────────────────────┐
        │ pdf-lib: Chunking          │ (Splits PDF into manageable batches)
        └────────────────────────────┘
                    │
                    ▼
        ┌────────────────────────────┐
        │ Rate Limiter & Task Queue  │ (Manages concurrent API calls)
        └────────────────────────────┘
                    │
                    ▼
        ┌────────────────────────────┐
        │ Google Gemini API          │ (Extracts layouts, tables, headings)
        └────────────────────────────┘
                    │
                    ▼
        ┌────────────────────────────┐
        │ Markdown Merger & AST      │ (Stitches tables & validates output)
        └────────────────────────────┘
                    │
                    ▼
        ┌────────────────────────────┐
        │ docx.js: Native Export     │ (Builds Word document programmatically)
        └────────────────────────────┘
                    │
                    ▼
             Word Document (.docx)
```

---

## Tech Stack

- **Frontend Framework:** React 19 + TypeScript + Vite
- **Local / Proxy Server:** Express + `tsx` (serves Vite middleware in dev and `/api/gemini/extract`)
- **Styling:** Tailwind CSS + Lucide React (Icons)
- **AI Integration:** Official `@google/genai` SDK (`gemini-3.8-flash`, `gemini-4-hydrogen`, `gemini-4-argon`, `gemini-3.1-flash-lite`)
- **PDF Manipulation:** `pdf-lib` (Splitting) & `pdfjs-dist` (Rendering)
- **Markdown Parsing:** `marked` (AST Lexer)
- **Word Generation:** `docx` & `file-saver`

---

## Installation & Local Development

### Prerequisites
- **Node.js** 20+ (tested with Node 24) and **npm** (or **Bun**)
- A personal **Google AI Studio Gemini API Key**

### 1. Clone the Repository
```bash
git clone https://github.com/TruongPhatHuy/annual-report-pdf-to-word.git
cd annual-report-pdf-to-word
```

### 2. Install Dependencies
```bash
npm install
# or
bun install
```

### 3. Run the Development Server
```bash
npm run dev
```
Open `http://localhost:3000` in your browser (configured via `PORT` env var, defaults to `3000`).

### 4. Production Build & Start
```bash
npm run build
NODE_ENV=production npm start
```

---

## Usage

You can use the **[Live Web Version](https://annual-report-pdf-word-converter.ai.studio/)** directly without any installation, or run it locally using the steps above.

1. **Enter API Key:** Click the API Key button in the top bar and paste your Google AI Studio API Key (kept in browser memory only; the server never uses a shared environment key for end users).
2. **Upload PDF:** Drag and drop an Annual Report PDF (supports 100–300+ pages) or click **Dùng file mẫu** to load a sample report.
3. **Configure Pipeline:** Adjust API tier/rate limits, page range, chunk size, concurrency, and select your Gemini model (`Gemini 3.8 Flash`, `Gemini 4 Hydrogen`, `Gemini 4 Argon (Pro)`, or `Gemini 3.1 Flash Lite`).
4. **Extract:** Watch the real-time chunk grid and progress bar. You can pause/resume, preview completed chunks, or download partial `.md`/`.docx` files anytime.
5. **Review & Edit:** Use the side-by-side PDF & Markdown editor and Validation Report (with one-click page jump for inconsistent tables) before exporting.
6. **Export:** Download the `.docx`, `.md`, or the JSON Validation Report.

---

## Challenges Conquered

### 1. The Token Limit Wall
Large reports (300+ pages) crash standard API calls. 
*Solution:* A custom chunking algorithm that splits PDFs into 8-page batches, runs them concurrently, and merges the Markdown outputs seamlessly.

### 2. Table Pagination
Tables broken across two PDF pages usually become two separate entities.
*Solution:* The Markdown merger detects tables ending at the bottom of a chunk and automatically stitches them with tables starting at the top of the next chunk.

### 3. Strict API Rate Limits (429 Errors)
Free tier APIs have strict RPM (Requests Per Minute) limits.
*Solution:* A custom `GlobalRateLimiter` class pauses the queue, calculates wait times, and retries failed chunks using exponential backoff without crashing the app.

---

## Roadmap

- [ ] Add support for detecting and extracting Charts/Graphs into data tables.
- [ ] Multi-language translation during extraction.
- [ ] Connect directly to vector databases (FAISS/Pinecone) for instant RAG readiness.
- [ ] Build a lightweight Python FastAPI backend for enterprise batch processing.

---

## Contributing

Contributions are welcome! If you want to improve table extraction or add new export formats:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m "Add amazing feature"`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License. See the LICENSE file for details.

---

## Author

**Trương Phát Huy**  
GitHub: [https://github.com/TruongPhatHuy](https://github.com/TruongPhatHuy)  

If you find this project useful for your Data Engineering or RAG workflows, consider giving it a ⭐!
