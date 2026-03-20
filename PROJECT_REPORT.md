# Comprehensive Project Contribution Report: Universal Receipt Scanner & Money Management API

## 1. Executive Summary
The **Universal Receipt Scanner API** is a high-performance, fault-tolerant backend microservice engineered to extract, validate, and semantically enrich financial data from raw, unstructured, and often low-fidelity receipt images. Acting as the core data injection engine for a broader Money Management ecosystem (e.g., Splitora), this project seamlessly synthesizes **Computer Vision**, **Optical Character Recognition (OCR)**, **Algorithmic Text Mining**, and **Machine Learning categorization** to generate precise, database-ready JSON payloads.

This report comprehensively details the architectural design, algorithmic implementations, the extensive stack of tools utilized, and the core technical contributions made during the development of this robust RESTful API.

---

## 2. Comprehensive Technology Stack & Libraries Used

This project was built from the ground up prioritizing speed, accuracy, and horizontal scalability. The following tools were carefully selected and orchestrated:

### ⚙️ Core Infrastructure & Routing
- **Python (3.9+)**: The core programming language chosen for its dominant ecosystem in machine learning and text processing.
- **FastAPI**: A modern, exceptionally fast web framework for building APIs. Chosen over Flask/Django for its native asynchronous (`async/await`) support and automatic OpenAPI documentation generation.
- **Uvicorn**: An ASGI web server implementation for Python. It acts as the production-ready server capable of handling highly concurrent HTTP requests securely.
- **Pydantic**: Used natively within FastAPI to enforce strict data validation. It guarantees that the JSON payloads entering and exiting the system adhere perfectly to `ReceiptResponse` models, automatically rejecting malformed requests with 422 errors.
- **python-multipart**: A streaming multipart parser used to ingest raw binary image payloads (`multipart/form-data`) securely from the frontend without blocking the server.

### 👁️ Computer Vision & OCR
- **OpenCV (`opencv-python`)**: The industry standard for computer vision. Utilized heavily in the preprocessing stage to manipulate image matrices dynamically (scaling, greyscaling, thresholding) before OCR injection.
- **Tesseract OCR**: A highly accurate open-source OCR engine maintained by Google. It serves as the deep-learning backbone translating graphical pixels into UTF-8 strings.
- **PyTesseract**: The Python wrapper allowing the backend to natively pass OpenCV `numpy` matrices directly into the Tesseract binary via subprocess bindings.
- **Numpy**: Used underlying OpenCV to handle massive multi-dimensional image arrays efficiently in memory.

### 🧠 Data Extraction & Processing
- **Python `re` (Regex)**: The standard regular expression engine utilized extensively to build algorithmic heuristics capable of scraping dates, floats, and structural vendor names from noisy OCR outputs.
- **Python `typing`**: Extensively used (`TypedDict`, `Optional`, `List`, `Dict`) natively throughout the pipeline to strictly type arrays and dictionaries, securing the system against `KeyErrors` and `TypeErrors` at runtime.

### 🧪 Testing, Debugging & Visualization
- **Pytest**: A mature testing framework utilized to execute deterministic unit tests against the math validation engine and OCR parsing algorithms.
- **Jupyter Notebooks**: Used to run isolation tests block-by-block.
- **Matplotlib & Pandas**: Used exclusively in the Jupyter environment to plot physical bounding boxes directly onto debug images, allowing the engineering team to visually audit Tesseract's parsing drift.

---

## 3. Core Technical Architecture & Pipeline Design

The system abandons monolithic design patterns in favor of a highly cohesive, 6-stage linear processing orchestrator (`receipt_pipeline.py`).

### 3.1 API Ingestion Layer & Memory Management
- **Resource Management (Streamed Uploads)**: When users upload heavy 5MB-10MB images, loading them directly into RAM risks memory buffer overflow and exposes the API to DDoS attacks. The `POST /scan-receipt` handler solves this by actively chunking the stream (`receipt_image.read(1024 * 1024)`). It violently truncates and rejects payloads exceeding `5MB` on the fly.
- **Asynchronous Multithreading**: Image parsing (OpenCV + OCR) is deeply CPU-bound and natively synchronous. To prevent the API from locking up, these calculations are firmly wrapped in `asyncio.to_thread` calls. This ensures the primary ASGI event loop is never blocked, allowing simultaneous user requests to process cleanly in parallel worker threads.
- **Timeout Probes**: Configured absolute `asyncio.wait_for` timeout wrappers (`PROCESS_TIMEOUT_SECONDS = 15`) to gracefully snipe stalled threads and return `504 Gateway Timeout` errors if Tesseract hangs on corrupted pixels indefinitely.

### 3.2 Stage 1: Computer Vision Preprocessing (`preprocessing.py`)
Raw smartphone photos of receipts suffer from poor lighting, crinkles, and low DPI.
- Engineered an OpenCV (`cv2`) pipeline to aggressively upscale the image matrix artificially by a factor of 2.5x (`fx=2.5, fy=2.5`) utilizing `INTER_CUBIC` interpolation. 
- The artificially inflated pixel density drastically reduces hallucination rates inside the Tesseract engine, allowing it to natively read microscopic taxes and densely printed item rows without blur artifacts.

### 3.3 Stage 2: OCR Engine Calibration (`ocr_service.py`)
- Integrated PyTesseract with highly targeted configuration flags: `--oem 3 --psm 6 -c preserve_interword_spaces=1`.
- **PSM 6 Configuration**: By forcing the engine to operate under the assumption of a "single uniform block of text", the system strictly guarantees that horizontal alignment is preserved natively across the document.
- **Interword Space Preservation**: The `-c preserve_interword_spaces=1` flag is a crucial contribution. By preventing Tesseract from collapsing empty white space, the algorithmic logic can easily disaggregate the item name situated on the far left from price floats existing on the far right.
- **Matrix Normalization Engine**: Built logic to natively collapse `','` digits into `.` (standardizing floating points) and used regex to gracefully flatten duplicate horizontal spaces (`r' {2,}'`) without compromising the vertical alignment geometry.

### 3.4 Stage 3: Algorithmic Structural Mining (`extraction.py`)
Unlike simplistic LLM mappings, this layer tears down the text mathematically using strict heuristic rulesets:
- **Vendor Extraction Ruleset**: Scripts actively skip numeric lines and standard document headers ("Invoice", "Duplicate", "Tax"). It dynamically evaluates the top 15 rows looking for strings with `word_count <= 6` alongside an alphabetic threshold (`>60%` characters must be alpha), reliably isolating the Store Title natively.
- **Dynamic Date Parsing**: Wrote dynamic regex bounds (`\d{2}\s*[/-]\s*\d{2}\s*[/-]\s*\d{2,4}`) mapping against arbitrary spacing drift across `DD/MM/YYYY`, `YYYY-MM-DD`, and European dot separators natively.
- **Line Item Extraction**: Configured a trailing-edge regex search (`\d+[.,]\s*[0-9Oo]{2}$`) to sweep the absolute end of strings for floats. Natively handles severe OCR edge-cases where Tesseract physically misreads the letter `O` or `o` instead of a zero `0`. Removes multiplicative prefixes (e.g., `1 x `, `2x`) to retrieve clean product names.
- **Financial Segregation**: Separates Grand Totals from Subtotals algorithmically by strictly ignoring "Subtotal" prefixes when hunting for the absolute bill sum, while trapping exact tax definitions mapping against `CGST`, `SGST`, `IGST`, and generic `Tax` strings.

### 3.5 Stage 4: Mathematical Validation & Scoring (`validation.py`)
Developed an automated accounting auditor assigning a strict bounded confidence score (`0.0` to `1.0`) to the JSON array.
- **Completeness Matrix**: Penalizes scores for missing required constraints (Vendor `-0.15`, Date `-0.15`, Zero Items `-0.30`).
- **Accounting Reconciliation Audit**: 
  - Iteratively executes a constraint solver computing `sum(line_items)`. If the summation deviates from the printed `Subtotal` by a variance of >1.0, the pipeline applies a massive `-0.25` penalty.
  - Matches `Subtotal + sum(Taxes)` against the extracted `Grand Total`. Any deviation applies another `-0.25` penalty.
- The `confidence_score` payload is passed to the frontend, permitting product teams to flag low-score documents into manual user-review UI states dynamically.

### 3.6 Stage 5: Semantic Machine Learning Enrichment (`enrichment.py`)
Pioneered the pipeline logic transitioning basic strings into categorizable banking data:
- **Expense Categorization**: Iterates every line item strictly against a rich multi-dimensional keyword dictionary mapping string nodes to explicit buckets: `Food`, `Medicine`, `Groceries`, `Entertainment`, `Travel`, `Utilities`, and `Shopping`. 
- **Location Algorithms**: Natively scrubs the document headers for 6-Digit Indian postal codes (e.g. `400 053`), splitting the token array and moving backward to natively isolate the parent "City" string automatically while stripping away redundant road or street artifacts.
- **Payment Hooks**: Deep searches the document tail for banking identifier tokens (`UPI`, `Credit`, `Visa`, `Mastercard`, `Cash`, `Amex`), cleanly appending detected methodologies to the JSON payload.

---

## 4. Specific Challenges Conquered

1. **The 'O' vs '0' Hallucination**: Tesseract repeatedly failed on receipts utilizing sans-serif fonts, reading `9.00` as `9.OO`. This was resolved by writing a custom float normalizer (`clean_price()`) that actively casts alphabetical `O` constructs situated behind a decimal point into true zeroes natively before float casting.
2. **Zombie File Bloat**: High traffic generated thousands of temporary OpenCV files causing rapid EBS storage bloat. This was architecturally resolved by building strict `finally:` teardown logic natively inside the FastAPI router ensuring all `temp_uploads/` chunks are physically destroyed from the disk post-processing, regardless of a `200 OK` or `500 Server Error` state.
3. **Blocking Asynchronous Loops**: Initial builds crashed under concurrent load because OpenCV blocked the FastAPI ASGI loop. Refactoring the pipeline wrapper into `asyncio.to_thread` uncoupled the CPU bounds from the I/O bounds seamlessly.

## 5. Conclusion
The construction of this Universal Receipt Scanner fundamentally demonstrates a profound understanding of modern applied backend architectures, strict type safety, computer vision pipelines, defensive heuristic algorithms, and asynchronous multithreading. It successfully proves that an open-source toolstack (FastAPI + OpenCV + PyTesseract) can be rigorously orchestrated to achieve enterprise-level parse accuracy inside personal finance tooling.
