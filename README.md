# Invoice Extractor Agent (Simpo.ai Option 3)

**Proficon Labs | Campus Hiring 2026 — Forward Deployed Engineering Assignment**

An end-to-end AI-powered Invoice Extractor Agent built with **Java 21 + Spring Boot 3**, **React + TypeScript + Tailwind CSS**, **PostgreSQL**, **Apache PDFBox**, **Tesseract OCR**, and a configurable **AI Vision Provider** (`OpenAI` / `Gemini` / offline local rule-based fallback).

Every uploaded invoice is processed to extract **exactly four fields** (`vendorName`, `invoiceDate`, `totalAmount`, `taxAmount`), validated against strict accounting guardrails, persisted in PostgreSQL with full audit trails, routed to a Human Review Queue when exceptions occur, and reconciled 100% under Input-to-Outcome Accounting.

---

## Project Structure

```text
invoice-extractor-agent/
├── backend/                  # Java 21, Spring Boot 3, JPA, PDFBox, Tesseract OCR
│   ├── src/main/java/com/simpo/invoice/
│   ├── src/main/resources/
│   ├── src/test/java/com/simpo/invoice/
│   ├── pom.xml
│   └── Dockerfile
├── frontend/                 # React 18, TypeScript, Vite, Tailwind CSS, Lucide React
│   ├── src/
│   ├── package.json
│   ├── nginx.conf
│   └── Dockerfile
├── database/
│   └── init.sql              # PostgreSQL schema + ground-truth seed data
├── sample-invoices/          # 5 realistic sample PDFs + ground-truth JSONs
│   ├── invoice-01-normal.pdf
│   ├── invoice-02-messy.pdf
│   ├── invoice-03-missing-total.pdf
│   ├── invoice-04-future-date.pdf
│   ├── invoice-05-complex.pdf
│   └── ground-truth/
├── docs/
│   ├── ACCOUNTING_USER_GUIDE.md
│   ├── PILOT_PACK.pdf
│   └── DEMO_SCRIPT.md
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

## Quick Start

### Option 1: Docker Compose (Recommended — Full Stack with PostgreSQL & Tesseract)

1. Copy environment variables (optional; defaults work offline with local extraction):
   ```bash
   cp .env.example .env
   ```
   To enable an AI vision model, set `AI_EXTRACTION_PROVIDER=openai` (or `gemini`) and `AI_API_KEY=...` in `.env`.
2. Build and start all services:
   ```bash
   docker compose up --build
   ```
3. Open the dashboard at `http://localhost:5173` (Backend API at `http://localhost:8080/api/health`).

### Option 2: Run Locally Without Docker

**Backend (Java 21 + Maven):**
```bash
cd backend
# Local H2 PostgreSQL-compatible profile (no external Postgres required)
mvn spring-boot:run -Dspring-boot.run.profiles=local
```
Or against an external PostgreSQL 16 instance:
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=postgres
```

**Frontend (Node 20+ / Vite):**
```bash
cd frontend
npm install
npm run dev
```

---

## Running Automated Tests

**Backend (12 JUnit 5 + Spring Boot integration & MockMvc tests):**
```bash
cd backend
mvn test
```

**Frontend (4 Vitest + React Testing Library tests + TypeScript build):**
```bash
cd frontend
npm test
npm run build
```

---

## REST API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/invoices/upload` | Upload & process single PDF/image invoice |
| `POST` | `/api/invoices/upload/bulk` | Upload & process multiple invoices |
| `GET` | `/api/invoices` | List invoices with optional `status` & `search` filters |
| `GET` | `/api/invoices/{id}` | Get invoice detail, originals, corrections, reasons, audit logs |
| `GET` | `/api/invoices/{id}/document` | Stream original PDF/image inline for review preview |
| `GET` | `/api/invoices/review-queue` | List all `NEEDS_HUMAN_REVIEW` invoices |
| `PUT` | `/api/invoices/{id}/review` | Save human corrections (preserves original extracted fields) |
| `POST` | `/api/invoices/{id}/approve` | Approve invoice once all mandatory conditions are resolved |
| `GET` | `/api/dashboard/stats` | Live SQL KPIs and recent activity |
| `GET` | `/api/dashboard/outcomes` | Input-to-Outcome accounting balance & per-file ledger |
| `GET` | `/api/dashboard/pilot-report` | Report A (5 sample test results) & Report B (100-invoice pilot plan) |
| `GET` | `/api/health` | Service health & active processing date |

---

## Input-to-Outcome Accounting & Validation Rules

Every uploaded document receives a unique SQL `id`, preserves `initial_outcome`, and holds **exactly one** current final outcome:

$$\text{Total Inputs} = \text{AUTO\_PROCESSED} + \text{NEEDS\_HUMAN\_REVIEW} + \text{REJECTED}$$

Mandatory rules implemented in `InvoiceValidationService`:
1. **Missing Total Amount (`totalAmount == null`)** → `NEEDS_HUMAN_REVIEW` (`MISSING_TOTAL_AMOUNT`). Missing values are never fabricated from `subtotal + tax`.
2. **Future Invoice Date (`invoiceDate > processingDate`)** → `NEEDS_HUMAN_REVIEW` (`FUTURE_INVOICE_DATE`).
3. **Additional guardrails**: `MISSING_VENDOR_NAME`, `MISSING_INVOICE_DATE`, `INVALID_DATE`, `INVALID_MONETARY_VALUE`, and `UNREADABLE_DOCUMENT` (`REJECTED`).

---

## Documentation & Deliverables

- **Accounting Staff Guide:** [`docs/ACCOUNTING_USER_GUIDE.md`](docs/ACCOUNTING_USER_GUIDE.md)
- **Two-Page Pilot Pack PDF:** [`docs/PILOT_PACK.pdf`](docs/PILOT_PACK.pdf)
- **Three-Minute Demo Script:** [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md)
- **Database Schema:** [`database/init.sql`](database/init.sql)

---

## Engineering & AI Log

### 1. Tools Used
- **AI Coding Assistant:** Google Antigravity Agent (Gemini) for scaffolding boilerplate, service architecture, React components, and test suites.
- **IDE / Runtime:** VS Code / Antigravity Workspace, Eclipse Temurin JDK 21 (`21.0.13.1`), Apache Maven `3.9.9`, Node.js `v24.14.1`, Python `3.11.9`.
- **OCR & PDF Processing:** Apache PDFBox `3.0.3` (`PDFTextStripper` + `PDFRenderer`), Tesseract OCR CLI integration (`OcrService`).
- **Backend Framework:** Spring Boot `3.3.5` (Spring Web, Spring Data JPA, Spring Validation).
- **Frontend Framework:** React `18.3.1`, TypeScript `5.6.3`, Vite `5.4.21`, Tailwind CSS `3.4.15`, Lucide React `0.460.0`.
- **Database:** PostgreSQL 16 (Docker Compose) and H2 in `MODE=PostgreSQL` for automated integration tests and zero-dependency local runs.
- **API & UI Testing Tools:** JUnit 5, Spring MockMvc, AssertJ, Vitest `2.1.9`, React Testing Library `16.0.1`, Python `requests`.

### 2. AI Contributions
- **Boilerplate & Config:** Generated Maven `pom.xml`, Spring Boot `AppProperties`, Dockerfiles, `docker-compose.yml`, and Vite/Tailwind configs.
- **SQL & Persistence:** Generated `database/init.sql` with `invoices`, `invoice_review_reasons`, `invoice_audit_logs`, `invoice_ground_truth`, and corresponding JPA entities/repositories.
- **Extraction & Validation:** Assisted in structuring `InvoiceExtractionProvider` (`OpenAiExtractionProvider`, `GeminiExtractionProvider`, `LocalRuleBasedExtractionProvider`) and `InvoiceValidationService`.
- **Frontend Components:** Generated the 5-page dashboard UI (`DashboardPage`, `UploadPage`, `InvoicesPage`, `ReviewQueuePage`, `InvoiceDetailPage`) and API client.
- **Tests & Sample Data:** Generated the 12 backend integration/MockMvc tests, 4 frontend Vitest tests, 5 sample PDFs, ground-truth JSONs, and documentation.

### 3. Rejected AI-Generated Code

During `OcrService` design, the initial generated PDF extraction code unconditionally rendered page 0 of *every* uploaded PDF to a 150-DPI `BufferedImage` before checking whether digital text had already been extracted:

```java
// REJECTED: Rendered page 0 unconditionally even for digital PDFs
PDFRenderer renderer = new PDFRenderer(document);
byte[] firstPagePng = null;
if (document.getNumberOfPages() > 0) {
    BufferedImage firstImage = renderer.renderImageWithDPI(0, 150, ImageType.RGB);
    firstPagePng = toPngBytes(firstImage);
}
if (digitalText != null && digitalText.replaceAll("\\s+", "").length() >= MIN_DIGITAL_TEXT_LENGTH) {
    return new OcrResult(digitalText.trim(), "APACHE_PDFBOX_TEXT", null, firstPagePng, "image/png", false);
}
```

- **Why it was technically incorrect:** For digital PDFs processed locally via `PDFTextStripper`, rasterizing the page via Java2D/`PDFRenderer` triggered unnecessary AWT/font initialization overhead (which also stalled inside restricted headless sandboxes) and wasted memory/CPU converting clean vector PDFs into PNG byte arrays that `LocalRuleBasedExtractionProvider` never reads.
- **What was implemented instead:** `OcrService.extractFromPdf` now evaluates `digitalText` first and returns immediately if sufficient text is present (`>= 30` non-whitespace characters), deferring `PDFRenderer` + `Tesseract` strictly to the scanned-PDF fallback path.

### 4. Design Decisions
- **Schema Design (Dual Original + Corrected Columns + Audit Log):** Rather than overwriting `vendor_name` / `total_amount` in place during human review, `invoices` stores `original_*` columns alongside `corrected_*` columns and `initial_outcome` alongside `status`, backed by `invoice_audit_logs`. Alternative considered: storing only a single set of mutable columns plus JSON diffs in audit logs. Rejected because SQL reporting queries (`Report A` ground-truth accuracy and audit inspections) need direct typed SQL access to unedited original extractions.
- **OCR Architecture (PDFBox Digital Fast-Path + Tesseract Fallback + Pluggable AI Vision):** Digital PDFs are parsed deterministically with Apache PDFBox, while image uploads and low-text scanned PDFs invoke Tesseract OCR (`OcrService`) and optional OpenAI/Gemini vision providers (`InvoiceExtractionProvider`). Alternative considered: routing every PDF through a paid LLM API. Rejected because the assignment requires offline execution without a paid API key and explicit separation between AI extraction and local OCR.
- **Separation of Extraction from Validation:** `InvoiceExtractionService` returns raw `ExtractedFieldsDto` (preserving `null` for missing fields) while `InvoiceValidationService` applies business rules (`MISSING_TOTAL_AMOUNT`, `FUTURE_INVOICE_DATE`, etc.). Alternative considered: validating inside the parser or defaulting missing totals to `subtotal + tax`. Rejected because coupling validation into extraction risks silently fabricating missing amounts.

### 5. Hardest Bug Encountered

- **The Bug:** On initial test execution (`mvn test`), **3 of 12** backend integration tests failed in `InvoicePipelineIntegrationTest`:
  1. `test05_complexMultiTaxInvoiceExtraction` (and `test11`): extracted vendorName as `"Kaveri Precision Engineering Co. Date of Issue: 05 Dec 2026"` instead of `"Kaveri Precision Engineering Co."`.
  2. `test06_missingVendorNameTriggersHumanReview`: classified an invoice with no vendor name as `AUTO_PROCESSED` instead of `NEEDS_HUMAN_REVIEW`.
- **Failing Inputs & Reproduction:**
  - `sample-invoices/invoice-05-complex.pdf` placed `"Issued By: Kaveri Precision Engineering Co."` at `y=754` and `"Date of Issue: 05 Dec 2026"` at `y=757`. `PDFTextStripper.setSortByPosition(true)` joined both columns with a single space, bypassing the `\\s{3,}` column splitter.
  - `test06` created a PDF containing `"TAX INVOICE / Invoice No: TEST-001 / Invoice Date: 2026-11-10 / Tax Amount: 180.00 / Total Amount: 1180.00"`. `isGenericHeader()` did not include `"invoice date"` in `SKIP_HEADER_TERMS`, causing Pass 4 of `extractVendorName()` to treat `"Invoice Date: 2026-11-10"` as the vendor name.
- **The Fix:** Updated `LocalRuleBasedExtractionProvider.cleanupVendorCandidate()` to split on multi-word date/reference column headers (`date of issue`, `issue date`, `bill date`, `inv. date`, `doc ref`) and expanded `SKIP_HEADER_TERMS` / `isGenericHeader()` to exclude invoice field labels (`invoice date`, `tax amount`, `total amount`, `subtotal`, etc.).
- **Test Result After Fix:** Re-running `mvn test` passed all **12 / 12** backend tests (`0` failures, `0` errors) and achieved **100.0%** field-level and invoice-level match across all 5 benchmark sample invoices (`invoice-01-normal.pdf` through `invoice-05-complex.pdf`).

---

## Known Limitations

- **Local Tesseract OCR Binary:** Digital PDFs are processed natively in pure Java via Apache PDFBox, while scanned PDFs and image files require the `tesseract` binary on `PATH` (automatically installed inside the Docker image via `backend/Dockerfile`, or configurable via `TESSERACT_CMD`) unless an external AI vision API key (`OPENAI_API_KEY` / `GEMINI_API_KEY`) is provided.
- **5-Sample Scope:** The five sample invoices verify functional extraction, layout variability, Indian currency/multi-tax parsing, and mandatory review rules; they do not statistically prove `>95%` accuracy on unseen production documents (which is scoped in Report B's 100-invoice pilot plan).
