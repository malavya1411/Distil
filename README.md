# Distil — Document Intelligence & Grounded RAG Platform

<div align="center">

<img src="frontend/public/distil-brand-logo.svg" alt="Distil Brand Logo" width="420" />

<p align="center">
  <strong>Read Less. Understand More.</strong><br />
  Upload complex legal agreements, Terms &amp; Conditions, privacy policies, or academic research papers.<br />
  Ask natural-language questions and receive strictly grounded answers backed by verbatim source passage citations.
</p>

</div>

---

## Table of Contents

- [Key Working](#key-working)
- [Tech Stack](#tech-stack)
- [System Architecture & End-to-End Pipeline](#system-architecture--end-to-end-pipeline)
- [Architecture Trade-offs](#architecture-trade-offs)
- [In-Depth Architectural Components](#in-depth-architectural-components)
- [Grounding Prompt Contract](#grounding-prompt-contract)
- [Configuration Reference](#configuration-reference)
- [Workspace Features & In-Page Collections](#workspace-features--in-page-collections)
- [Design System & UX Architecture](#design-system--ux-architecture)
- [API Specification](#api-specification)
- [Project Structure](#project-structure)
- [Local Development & Setup](#local-development--setup)
- [Deployment](#deployment)
- [Privacy & Security Model](#privacy--security-model)
- [Troubleshooting](#troubleshooting)
- [Known Limitations & Edge Cases](#known-limitations--edge-cases)
- [Roadmap](#roadmap)
- [License](#license)

---

## Key Working

1. **Upload & Domain-Aware Chunking**: Upload a PDF or paste text. Distil splits documents along legal section boundaries (e.g., `Section 8.2`) or academic paper headings instead of arbitrary character cuts.
2. **Vector Embedding**: Text chunks are embedded into dense vectors using the Gemini API (`gemini-embedding-001`) and stored in a private, session-scoped in-memory vector index.
3. **Similarity Search & Retrieval**: When a question is asked, Distil performs cosine similarity search to retrieve the top 4 most relevant passage chunks clearing a strict `0.55` similarity threshold.
4. **Grounded Generation**: Retrieved chunks are passed to Gemini (`gemini-2.5-flash` by default) with a strict document-only grounding prompt.

---

## Tech Stack

| Layer                 | Technology                                       | Role                                                                                |
| :-------------------- | :----------------------------------------------- | :---------------------------------------------------------------------------------- |
| **Frontend**          | React 19, Vite 8                                 | Single-page application with `/api` dev proxy (`localhost:5173` → `localhost:3001`) |
| **Motion & UI**       | Framer Motion, Custom CSS Design Tokens          | Animated hero brand lockup, Warm Parchment theme, editorial serif typography        |
| **Backend**           | Node.js (v18+), Express 5                        | REST API for ingestion, retrieval, generation, and health checks                    |
| **File Upload & PDF** | Multer (memory storage), `pdf-parse` v2          | Buffers uploaded PDFs in RAM and extracts text (with raw PDF stream fallback)       |
| **Embeddings**        | `@google/generative-ai` (`gemini-embedding-001`) | Converts document chunks and user queries into dense semantic vectors               |
| **Answer Generation** | `@google/generative-ai` (`gemini-2.5-flash`)     | Configurable via `GEMINI_GENERATION_MODEL`; strict document-only grounding          |
| **Vector Store**      | In-memory JavaScript `Map`                       | Ephemeral session-scoped vector storage keyed by UUID v4                            |
| **Hosting**           | Vercel (frontend) + Render (backend)             | Static CDN frontend + Node web service configured via `vercel.json` & `render.yaml` |

> **Note:** `backend/package.json` still lists `groq-sdk` from an earlier iteration, though the active generation pipeline in `backend/services/generator.js` and `backend/server.js` runs exclusively on Gemini.

---

## System Architecture & End-to-End Pipeline

```text
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                 DISTIL SYSTEM ARCHITECTURE                                  │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

  [ PDF Upload (≤ 20 MB) ]     [ Raw Text Paste (≤ 10 MB) ]
             │                              │
             ▼                              ▼
   POST /api/upload                POST /api/ingest-text
   (Multer memoryStorage +         (Express JSON parser)
    pdf-parse + stream fallback)            │
             │                              │
             └──────────────┬───────────────┘
                            ▼
             ┌──────────────────────────────┐
             │  Document Type Detection     │  legal | academic | auto
             │  (keyword-density heuristic) │  (first 3,000 chars)
             └──────────────┬───────────────┘
                            ▼
             ┌──────────────────────────────┐
             │  Domain-Aware Chunker        │  • Legal: ARTICLE/SECTION/CLAUSE/caps + 2-sentence overlap
             │  (services/chunker.js)       │  • Academic: Abstract/Methods/Results + isolate References
             └──────────────┬───────────────┘
                            ▼
             ┌──────────────────────────────┐
             │  Throttled Vector Embedder   │  • gemini-embedding-001 (batches of 5, 800 ms delay)
             │  (services/embedder.js)      │  • 429 exponential backoff + 768-dim trigram fallback
             └──────────────┬───────────────┘
                            ▼
             ┌──────────────────────────────┐
             │  In-Memory Vector Store      │  Map<sessionId (UUID v4), VectorEntry[]>
             │  (store/vectorStore.js)      │  Zero disk or database persistence
             └──────────────┬───────────────┘
                            │
  ══════════════════════════╪══════════════════════════════════════════════════════════════════
                            │  POST /api/query { sessionId, question, k, history, vectors? }
                            ▼
             ┌──────────────────────────────┐
             │  Session Check & Recovery    │  If session missing in RAM, rehydrates from
             │  (routes/query.js)           │  client-supplied `vectors` (if provided)
             └──────────────┬───────────────┘
                            ▼
             ┌──────────────────────────────┐
             │  Cosine Similarity Retriever │  • Embeds user question with gemini-embedding-001
             │  (services/retriever.js)     │  • Skips chunks with metadata.isReferences === true
             │                              │  • Filters score >= 0.55, takes top-k (default 4)
             └──────────────┬───────────────┘
                            │
                  ┌─────────┴─────────┐
         [0 chunks ≥ 0.55]     [Matches found]
                  │                   │
                  ▼                   ▼
       ┌──────────────────┐  ┌──────────────────────────────┐
       │ Explicit Refusal │  │ Gemini Grounded Generator    │
       │ noMatch: true    │  │ (services/generator.js)      │
       │ (no LLM call)    │  │ • gemini-2.5-flash           │
       └──────────────────┘  │ • temp: 0.15, topP: 0.85     │
                             │ • Strict document-only rules │
                             └──────────────┬───────────────┘
                                            ▼
                             ┌──────────────────────────────┐
                             │ React 19 SPA Workspace       │
                             │ • Grounded Q&A Chat          │
                             │ • Key Extracted Clauses      │
                             │ • Risk & Compliance Matrix   │
                             │ • Evidence Citations Drawer  │
                             └──────────────────────────────┘
```

---

## Architecture Trade-offs

Every major architectural choice in Distil optimizes for simplicity, zero database setup, and trustworthy citations:

| Decision | Trade-off Chosen | Why |
| :--- | :--- | :--- |
| **In-memory `Map` vector store** | Ephemeral per-process RAM instead of Pinecone/pgvector | Removes database provisioning, migrations, and connection pooling. A 40-page document (~80–150 chunks) scans in a few milliseconds via brute-force cosine similarity. |
| **Client-supplied `vectors` recovery** | Larger `/api/upload` & `/api/query` JSON payloads | Lets sessions survive free-tier host sleeps/restarts (e.g., Render) without forcing users to re-upload their PDF. |
| **Domain-aware regex chunking** | Two specialized splitters (`legal`, `academic`) | Preserves whole clauses and isolates academic `References` far better than blind fixed-length character cuts. |
| **Single Gemini API provider** | One `GEMINI_API_KEY` for both embeddings and generation | Cuts setup friction and credential management in half; generation model remains overridable via `GEMINI_GENERATION_MODEL`. |
| **Hard threshold (`0.55`) before generation** | Possible false negatives on heavily paraphrased questions | Prevents the LLM from seeing unrelated chunks and reduces hallucination risk and unnecessary generation calls. |

---

## In-Depth Architectural Components

### 1. Domain-Aware Boundary Chunking (`backend/services/chunker.js`)

Standard fixed-length character chunking frequently chops sentences across clause boundaries, breaking the semantic context of legal and academic documents. Distil uses domain-aware regex parsing:

- **Auto-Detection (`detectDocType`)**: Scans the first 3,000 characters for legal vs. academic keyword density when `docType` is `'auto'`, defaulting to `legal` on a tie.
- **Legal Mode (`chunkLegalDoc`)**: Splits on `Article`, `Section`, and `Clause` markers (case-insensitive), numbered clauses (e.g., `1.`, `1.2`, `1.2.3`, `2)`), and ALL-CAPS headers (5+ chars). Falls back to paragraph splitting if fewer than 3 boundaries are found, and hard-splits clauses longer than `1500` characters on sentence boundaries.
- **Academic Mode (`chunkAcademicDoc`)**: Splits on standard headings (`Abstract`, `Introduction`, `Background`, `Related Work`, `Literature Review`, `Methodology` / `Methods`, `Materials and Methods`, `Results`, `Discussion`, `Conclusion(s)`, `Acknowledgements`, `References`, `Bibliography`, `Appendix`). Flags `References` / `Bibliography` chunks with `isReferences: true` so the retriever excludes them from search results.
- **Sliding Overlap**: Prepends the last **2 sentences** of the previous chunk onto the next chunk in legal mode to preserve continuity across clause boundaries.

### 2. Throttled Vector Embedding Engine (`backend/services/embedder.js`)

- **Embedding Model**: Google AI `gemini-embedding-001` via `@google/generative-ai`.
- **Concurrency & Throttling**: Processes chunks in concurrent batches of `BATCH_SIZE = 5` using `Promise.all`, with a `BATCH_DELAY_MS = 800` ms pause between batches to respect API rate limits.
- **Exponential Backoff**: Retries HTTP `429` / `RESOURCE_EXHAUSTED` errors within a loop of `MAX_RETRIES = 2` total attempts (1 initial request + 1 retry after `RETRY_BASE_DELAY_MS = 1500` ms).
- **Trigram Fallback**: If a chunk still fails to embed remotely, falls back to a deterministic 768-dimensional L2-normalized character-trigram hash vector (`createFallbackEmbedding`) so ingestion does not crash.

### 3. Session-Scoped Vector Index & Retrieval (`backend/services/retriever.js` & `backend/store/vectorStore.js`)

- **In-Memory Security**: Embeddings and raw text live strictly in volatile memory (`Map<sessionId, VectorEntry[]>`). No database persistence or disk storage; sessions are cleared on server restart.
- **Cosine Similarity Search**: Computes normalized dot-product cosine similarity:

  $$\text{Cosine Similarity} = \frac{\mathbf{A} \cdot \mathbf{B}}{\|\mathbf{A}\| \|\mathbf{B}\|}$$

- **Threshold Guard (`SIMILARITY_THRESHOLD = 0.55`)**: Chunks below `0.55` similarity are discarded, and academic `isReferences` chunks are skipped. If zero chunks clear the threshold, the backend skips generation and returns `noMatch: true`.

### 4. Gemini Answer Generation (`backend/services/generator.js`)

- **Provider**: Google Gemini API, configured with `GEMINI_API_KEY`.
- **Default Model**: `gemini-2.5-flash`; override with `GEMINI_GENERATION_MODEL`.
- **Sampling Settings**: `temperature: 0.15`, `topP: 0.85`, `maxOutputTokens: 1024` for faithful, concise extraction.
- **Strict Grounding Rules**: The system prompt forces the model to answer *exclusively* from retrieved excerpts and reply `"This question is not addressed in the uploaded document."` when the excerpts do not cover the question.

---

## Grounding Prompt Contract

To keep answers faithful to the source text, `backend/services/generator.js` sends a `systemInstruction` with seven strict rules alongside formatted excerpt blocks:

```text
You are a precise document assistant. Your only job is to answer questions about the document excerpts provided by the user.

Rules you must follow without exception:
1. Answer exclusively from the provided document excerpts. Do not draw on outside knowledge.
2. If the excerpts do not contain enough information to answer, respond with exactly: "This question is not addressed in the uploaded document."
3. If the answer is partially covered, answer what you can and clearly note what is missing from the document.
4. Quote directly from the document when it adds clarity — keep quotes short and relevant.
5. Be direct. Do not open with "Based on the document…" or similar filler — just give the answer.
6. Do not guess, extrapolate, or hallucinate beyond what is explicitly stated in the excerpts.
7. Format your answer clearly. Use short paragraphs. If listing multiple points, use a simple list.
```

Each retrieved chunk is injected into the user message in this format:

```text
[Excerpt 1: Section 8.2 Termination for Convenience — relevance 94.1%]
<verbatim chunk text>
```

If the model responds with `"not addressed in the uploaded document"` (or returns an empty string), `backend/routes/query.js` flags `noMatch: true` so `SourcesPanel` displays the dedicated no-match notice.

---

## Configuration Reference

### Environment Variables

| Variable | Location | Default | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | Backend | `3001` | Port the Express server listens on |
| `GEMINI_API_KEY` | Backend | *(required)* | Google Gemini API key used for both embeddings and generation |
| `GEMINI_GENERATION_MODEL` | Backend | `gemini-2.5-flash` | Overrides the Gemini model used for answer generation |
| `FRONTEND_URL` | Backend (`render.yaml`) | *(unused)* | Declared in `render.yaml`; `server.js` currently uses `cors({ origin: true })` |
| `VITE_API_BASE_URL` | Frontend | `''` | Base URL for API requests (empty uses Vite's `/api` dev proxy) |

### Backend Pipeline Constants

| Constant | File | Value | Effect |
| :--- | :--- | :--- | :--- |
| `minChunkLength` (legal) | `backend/services/chunker.js` | `100` chars | Discards overly short legal fragments |
| `maxChunkLength` (legal) | `backend/services/chunker.js` | `1500` chars | Hard-splits long clauses on sentence boundaries |
| `overlapSentences` (legal) | `backend/services/chunker.js` | `2` sentences | Prefixes each legal chunk with the end of the previous one |
| `minChunkLength` (academic) | `backend/services/chunker.js` | `150` chars | Discards overly short academic fragments |
| `BATCH_SIZE` | `backend/services/embedder.js` | `5` chunks | Concurrent embedding requests per batch |
| `BATCH_DELAY_MS` | `backend/services/embedder.js` | `800` ms | Pause between batches to avoid rate limits |
| `MAX_RETRIES` | `backend/services/embedder.js` | `2` attempts | 1 initial request + 1 retry on HTTP `429` |
| `RETRY_BASE_DELAY_MS` | `backend/services/embedder.js` | `1500` ms | Wait before retrying a rate-limited embedding request |
| `DEFAULT_K` | `backend/services/retriever.js` | `4` chunks | Default top-`k` chunks retrieved (`6` in Clauses & Risk views) |
| `SIMILARITY_THRESHOLD` | `backend/services/retriever.js` | `0.55` | Minimum cosine similarity required to pass a chunk to generation |

---

## Workspace Features & In-Page Collections

Distil provides three integrated workspace view modes available from the sidebar collections menu:

1. **RAG Document Chat**:
   - Multi-turn grounded Q&A interface (sends the last 6 messages as conversation history).
   - Perplexity-style Evidence Citations cards showing exact source passages, section headers, and similarity scores (e.g., `94% match`).
   - Integrated single-row answer toolbar with copy button and evidence pill toggle.
   - Export Summary button to download the full conversation as Markdown (`.md`).
2. **Key Extracted Clauses**:
   - In-page structured view running a `k = 6` query for key legal clauses or academic points.
   - Renders color-coded clause cards with clause number badges and plain-English summaries.
3. **Risk & Compliance Matrix**:
   - In-page risk analysis view (`k = 6`) extracting risk factors across Data Privacy, Liability, Termination, Payments, Intellectual Property, and Dispute Resolution (or limitations/reproducibility issues for academic papers).
   - Includes a severity summary bar (`HIGH`, `MEDIUM`, `LOW`) and a structured matrix linking risks directly to document clauses.

---

## Design System & UX Architecture

Distil features a warm parchment design language built for long-form reading, readability, and legal trust:

- **Warm Parchment Color Palette** (`index.css`):
  - **Background (`--bg-base`)**: `#f5f1e6` (Warm Parchment)
  - **Surface (`--bg-surface`)**: `#fffcf5` (Cream Card Surface)
  - **Border (`--border`)**: `#dbd0ba` (Soft Tan Borders)
  - **Text Primary (`--text-primary`)**: `#4a3f35` (Deep Espresso Brown)
  - **Text Secondary (`--text-secondary`)**: `#7d6b56` (Warm Taupe)
  - **Accent (`--accent-flat`)**: `#a67c52` (Terracotta Wood)
  - **Success (`--success`)**: `#4a7c59`
  - **Error (`--error`)**: `#b54a35`
- **Typography System**:
  - **Headings**: `Libre Baskerville` (Classic Serif)
  - **Body**: `Lora` (Book Serif)
  - **Monospace / Code / Scores**: `IBM Plex Mono`
- **In-Page SPA View Switching**: Selecting collections switches views smoothly within the main workspace canvas (the only modal is `TermsModal` for viewing Terms of Service / Privacy Policy from the landing, upload, and ingestion footers).

---

## API Specification

### `POST /api/upload`

Uploads a PDF file, extracts its text, chunks and embeds it, and creates an in-memory session.

- **Content-Type:** `multipart/form-data`
- **Fields:**
  - `file` _(required)_ — PDF file binary (max **20 MB**; non-PDF files are rejected)
  - `docType` _(optional)_ — `'legal'`, `'academic'`, or `'auto'` (default: `'auto'`)
- **Success Response (`200 OK`):**

```json
{
  "success": true,
  "sessionId": "b6a8362d-94bb-4e48-bd73-a62c5bbf1829",
  "chunkCount": 38,
  "docType": "legal",
  "sourceDoc": "Enterprise_SLA.pdf",
  "vectors": [
    {
      "chunkId": "f7d24a91-23c5-4d11-82de-42001c905b63",
      "embedding": [0.0123, -0.0456, "..."],
      "text": "Section 1. Acceptance of Terms...",
      "metadata": {
        "sourceDoc": "Enterprise_SLA.pdf",
        "chunkIndex": 0,
        "sectionLabel": "Section 1. Acceptance of Terms",
        "pageNumber": null,
        "isReferences": false
      }
    }
  ]
}
```

- **Error Responses:** `400` (no file), `422` (no readable text / scanned PDF), `500` (non-PDF rejected by Multer `fileFilter` or processing error).

---

### `POST /api/ingest-text`

Ingests raw pasted text directly, skipping PDF parsing.

- **Content-Type:** `application/json` (max body **10 MB**)
- **Request Body:**

```json
{
  "text": "TERMS OF SERVICE\n\nSection 1. Acceptance of Terms...",
  "docType": "auto",
  "sourceDoc": "pasted-text"
}
```

- **Validation:** `text` must be at least 50 characters after trimming (`400` otherwise).
- **Success Response (`200 OK`):** Same schema as `POST /api/upload`.

---

### `POST /api/query`

Retrieves the top-`k` relevant chunks for a question and generates a grounded answer via Gemini.

- **Content-Type:** `application/json`
- **Request Body:**

```json
{
  "sessionId": "b6a8362d-94bb-4e48-bd73-a62c5bbf1829",
  "question": "What is the notice period for contract termination?",
  "k": 4,
  "history": [
    { "role": "user", "text": "Who is the service provider?" },
    { "role": "assistant", "text": "The provider is Acme Cloud Services Inc." }
  ],
  "vectors": []
}
```

- `k` _(optional, default `4`)_ — Maximum chunks to return before threshold filtering.
- `history` _(optional)_ — Prior conversation turns for multi-turn context.
- `vectors` _(optional)_ — Client-cached session vectors used to rehydrate the session if it is no longer in server RAM.
- **Success Response (`200 OK`):**

```json
{
  "answer": "Either party may terminate this Agreement by providing at least thirty (30) days prior written notice.",
  "sources": [
    {
      "chunkId": "f7d24a91-23c5-4d11-82de-42001c905b63",
      "text": "Section 8.2 Termination for Convenience. Either party may terminate this Agreement with 30 days written notice...",
      "score": 0.9412,
      "metadata": {
        "sourceDoc": "Enterprise_SLA.pdf",
        "chunkIndex": 14,
        "sectionLabel": "Section 8.2 Termination for Convenience",
        "pageNumber": null,
        "isReferences": false
      }
    }
  ],
  "noMatch": false,
  "threshold": 0.55,
  "model": "gemini-2.5-flash"
}
```

- **No-Match Response (`200 OK`):** When zero chunks clear `0.55`, returns `sources: []`, `noMatch: true`, `model: null`, and a refusal message.
- **Error Responses:** `400` (missing/invalid `sessionId` or `question`), `404` (session not found and no `vectors` provided), `500` (embedding/generation error).

---

### `GET /api/health`

Reports server status, whether `GEMINI_API_KEY` is configured, and active model names.

- **Response (`200 OK`):**

```json
{
  "status": "ok",
  "timestamp": "2026-12-28T13:40:00.000Z",
  "env": {
    "geminiKeySet": true
  },
  "models": {
    "embeddings": "gemini-embedding-001",
    "generation": "gemini-2.5-flash"
  }
}
```

---

## Project Structure

```text
Distil/
├── README.md                        # Project documentation
├── render.yaml                      # Render deployment config (backend)
├── vercel.json                      # Vercel deployment config (root)
├── docs/
│   ├── prd-document-qa-rag.md       # Original PRD and product scope
│   ├── rag-implementation-plan.md   # Implementation phases and trade-offs
│   ├── LOGO.svg
│   └── LOGO DISTIL.svg
├── backend/                         # Node.js + Express 5 API (port 3001)
│   ├── package.json
│   ├── server.js                    # Express entry point, CORS, error handler, /api/health
│   ├── routes/
│   │   ├── upload.js                # POST /api/upload & POST /api/ingest-text
│   │   └── query.js                 # POST /api/query with session recovery & refusal guard
│   ├── services/
│   │   ├── chunker.js               # Legal & academic boundary chunkers + auto-detection
│   │   ├── embedder.js              # Throttled Gemini embeddings + retry + trigram fallback
│   │   ├── retriever.js             # Cosine similarity ranking & 0.55 threshold filter
│   │   └── generator.js             # Grounded Gemini answer generation (gemini-2.5-flash)
│   └── store/
│       └── vectorStore.js           # In-memory Map store keyed by sessionId
└── frontend/                        # React 19 + Vite 8 client (port 5173)
    ├── index.html
    ├── package.json
    ├── vite.config.js               # Proxies /api to http://localhost:3001 in dev
    ├── vercel.json                  # Vercel static build config
    ├── public/
    │   ├── distil-brand-logo.svg
    │   ├── distil-logo-mark.svg
    │   └── favicon.svg
    └── src/
        ├── main.jsx
        ├── config.js                # Reads VITE_API_BASE_URL (defaults to '' for Vite proxy)
        ├── App.jsx                  # View state machine: landing | upload | ingesting | chat
        ├── App.css
        ├── index.css                # Global Warm Parchment design tokens
        ├── data/
        │   └── sampleTerms.js       # Pre-loaded sample SaaS Terms & Conditions
        └── components/
            ├── UploadPanel.jsx / .css
            ├── IngestionStatus.jsx / .css
            ├── ChatInterface.jsx / .css
            ├── SourcesPanel.jsx / .css
            ├── ClausesPanel.jsx / .css
            ├── RiskMatrix.jsx / .css
            ├── TermsModal.jsx / .css
            └── DistilLogoAnimated.jsx / .css
```

---

## Local Development & Setup

### Prerequisites

- **Node.js** `v18+` and **npm**
- A **Gemini API Key** from [Google AI Studio](https://aistudio.google.com)

### 1. Configure & Start the Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
PORT=3001
GEMINI_API_KEY=your_gemini_api_key_here
# Optional — defaults to gemini-2.5-flash
GEMINI_GENERATION_MODEL=gemini-2.5-flash
```

Start the server:

```bash
npm start
# Or watch mode during development:
npm run dev
```

Verify it is healthy:

```bash
curl http://localhost:3001/api/health
```

### 2. Start the Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies all `/api/*` requests directly to `http://localhost:3001`.

---

## Deployment

Distil is structured for a split static-frontend + Node-backend deployment:

- **Frontend (Vercel)** — configured in `vercel.json` and `frontend/vercel.json`:
  - Build command: `npm run build`
  - Output directory: `dist`
  - Set `VITE_API_BASE_URL` to your deployed backend URL (e.g., `https://distil-backend.onrender.com`).
- **Backend (Render)** — configured in `render.yaml`:
  - Root directory: `backend`
  - Build command: `npm install`
  - Start command: `npm start`
  - Environment variables: `GEMINI_API_KEY` (required), `FRONTEND_URL` (declared in `render.yaml`, currently unused because `server.js` sets `cors({ origin: true })`), and `GEMINI_GENERATION_MODEL` (optional override).

---

## Privacy & Security Model

- **Session-Scoped RAM Storage**: Uploaded PDFs are processed via Multer `memoryStorage()`. Raw text and vector embeddings live only inside a JavaScript `Map` keyed by UUID v4—no database or disk cache is used.
- **Cleared on Restart**: Restarting the backend wipes every stored session.
- **Upload Limits & MIME Filtering**: PDF uploads are capped at **20 MB** and reject non-PDF files; JSON text-paste bodies are capped at **10 MB**.
- **Third-Party API Notice**: While Distil itself persists nothing, text chunks and queries are sent to Google's Gemini API for embedding and generation. Avoid sending highly confidential or regulated documents through free-tier API keys.

---

## Troubleshooting

| Symptom / Error | Likely Cause | Fix |
| :--- | :--- | :--- |
| `GEMINI_API_KEY is not set` | Missing `backend/.env` or unset key on host | Add `GEMINI_API_KEY` to `backend/.env` (or Render env vars) and restart. Check `GET /api/health`. |
| `422 No readable text found in this PDF` | Scanned / image-only PDF without selectable text | Upload a text-based PDF or copy-paste the text into the **Paste Text** tab. |
| `404 Session not found or has expired` | Server restarted and caller did not include `vectors` | Re-upload the document in the UI, or pass the session's `vectors` array on `POST /api/query`. |
| `500 Only PDF files are accepted` | Non-PDF file sent to `POST /api/upload` | Upload a valid `.pdf` file, or use `POST /api/ingest-text` for raw text. |
| `Vectors must have the same dimension` | Ingestion fell back to 768-dim trigram vectors while query used `gemini-embedding-001` | Wait for Gemini rate limits to clear and re-upload the document so all chunks use the same embedding model. |

---

## Known Limitations & Edge Cases

- **Scanned / Image-Only PDFs**: Distil does not include OCR. Image-only PDFs return HTTP `422` and prompt the user to upload a text-based PDF or paste text manually.
- **Single Document per Session**: Cross-document comparison is out of scope for the current architecture.
- **Embedding Dimension Mismatch on Fallback**: If Gemini embeddings fail during ingestion and fall back to the 768-dim trigram vector, later queries embedded with `gemini-embedding-001` (3072-dim) will throw a dimension mismatch in `cosineSimilarity()`.
- **Sidebar Search Box**: The sidebar search input in `ChatInterface.jsx` currently holds local state and is not yet wired to filter messages or chunks.
- **Large Vector Payloads**: Returning full `vectors` arrays in `/api/upload` and echoing them on `/api/query` enables cold-start recovery, though it increases payload size on very large documents.
- **Page Numbers**: `metadata.pageNumber` is currently `null`; citations identify passages using `sectionLabel` and `chunkIndex`.
- **Permissive CORS**: `backend/server.js` currently uses `cors({ origin: true })` and does not restrict origins to `FRONTEND_URL`.

---

## Roadmap

- [ ] **OCR Support** for scanned, image-only PDFs.
- [ ] **Page-Number Attribution** during PDF parsing so citations link to exact page numbers.
- [ ] **Multi-Document Comparison** across two or more uploaded agreements.
- [ ] **In-Workspace Keyword Search** wired to the sidebar search box.
- [ ] **Consistent Fallback Embeddings** when remote embedding calls fail so query and document dimensions always match.
- [ ] **Optional Local LLM / Air-Gapped Mode** for sensitive documents.

---

## License

MIT License — free for open-source exploration, hackathons, and research.
