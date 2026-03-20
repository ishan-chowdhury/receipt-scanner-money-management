<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Tesseract_OCR-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Tesseract OCR" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
</p>

# 🧾 Universal Receipt Scanner & Money Management API

The **Universal Receipt Scanner API** is a highly robust, production-ready backend service designed to ingest raw receipt images and transform them into deeply structured, actionable financial data. Built cleanly on FastAPI, the pipeline integrates computer vision, Optical Character Recognition, algorithmic text extraction, mathematical validation, and Machine Learning categorization to reliably extract line items, taxes, totals, and metadata.

This repository serves as the core data engine for automated personal finance and Money Management ecosystems (e.g., Splitora).

---

## 🏗️ Deep Dive: The 6-Stage Processing Pipeline

Every single receipt uploaded traverses a rigorous 6-stage linear pipeline orchestrated by `app/services/receipt_pipeline.py`. Below is an immensely detailed breakdown of how the system parses unorganized pixels into intelligent insights.

```mermaid
graph TD;
    A[Image Uploaded via API] -->|Streamed to Temp file| B[1. Preprocessing OpenCV];
    B -->|Upscaled 2.5x| C[2. OCR Tesseract];
    C -->|Normalized Text Matrix| D[3. Structural Text Extraction];
    D -->|Raw Parsed Dictionaries| E[4. Validation & Math Checks];
    E -->|Confidence Scored <br/> Validated Data| F[5. ML Semantic Enrichment];
    F -->|Categorized & Tagged| G[6. Custom JSON Formatting];
    G --> H[Final Structured Response];
```

### 1. Computer Vision Preprocessing (`preprocessing.py`)
To ensure high fidelity in the OCR engine, the image is first intercepted by OpenCV:
- **Cubic Upscaling**: The image is aggressively upscaled by a factor of 2.5x (`fx=2.5, fy=2.5`) utilizing `cv2.INTER_CUBIC` interpolation. This explicitly tackles the problem of tiny, low-DPI receipt prints by stretching the pixel density of characters, drastically reducing the hallucination rate of PyTesseract on blurry digits.

### 2. OCR Engine Calibration (`ocr_service.py`)
The heavy lifting of converting pixels to recognizable strings is handled by `pytesseract`.
- **Custom Configuration Tracking**: We use a highly customized configuration (`--oem 3 --psm 6 -c preserve_interword_spaces=1`). 
  - `psm 6`: Instructs the engine to assume the document is a single uniform block of text. Since receipts strictly adhere to horizontal alignment (Item Name........Price), this preserves row integrity.
  - `preserve_interword_spaces=1`: Prevents Tesseract from collapsing the wide visual gaps between a product name on the left and the price on the far right.
- **Normalization Matrices**: The engine intercepts typical OCR hallucination errors, manually swapping `,` for `.` in floats, and carefully collapsing redundant spaces natively per line using regex (`r' {2,}'`) while preserving alignment.

### 3. Structural Regex Data Extraction (`extraction.py`)
This is the brain of the engine. It utilizes heavy Heuristic Intelligence to tear down the OCR string into structural features. 
- **Vendor Heuristics**: The engine intelligently ignores lines heavily saturated with digits, phone numbers, or typical header words ("Invoice", "Tax", "Road", "Floor"). It scans the top 15 lines of the receipt for a string containing `≤ 6` words where `> 60%` of the characters are alphabetic. This natively zeroes in on the Store Name.
- **Date Scraping**: Handles OCR spacing drift with heavy regex (`\d{2}\s*[/-]\s*\d{2}\s*[/-]\s*\d{2,4}`). It supports DD/MM/YYYY, YYYY-MM-DD, and DD.MM.YYYY formats natively.
- **Line Item Mining**: Scans every row for a trailing price payload using a very forgiving regex boundary (`\d+[.,]\s*[0-9Oo]{2}$`). Notice how it natively catches the letter "O" hallucinated by OCR instead of the number "0". It heavily strips mathematical quantities (e.g., `1 x `, `2x`) from strings before returning the pure item name and cleaned float.
- **Totals & Taxes Segregation**: Specifically sweeps for `Subtotal`, `Total`, `CGST`, `SGST`, and `IGST`. It intelligently ignores "Subtotal" strings when hunting for the Grand Total and provides fallbacks for "Amt" or "Amount". Subtotals are strictly segregated from the final Bill total.

### 4. Mathematical Validation & Scoring (`validation.py`)
Extracting text isn't enough; the system must know if it's correct. The validation engine acts as a strict auditor and assigns a dynamic **Confidence Score (0.0 to 1.0)**.
- **Base Score Deductions**: Starts at `1.0`. Penalizes `-0.15` if the vendor or date is utterly missing, and `-0.30` if no line items were detected.
- **Accounting Reconciliation Audit**: 
  - **Item Verification**: Iteratively sums every extracted item `price`. If `sum(Items) ≠ Subtotal` (by a variance > 1.0 threshold), it slashes the confidence score by `-0.25`.
  - **Tax Verification**: If `Subtotal + sum(Taxes) ≠ Grand Total`, it applies another severe `-0.25` penalty.
- Applications downstream can utilize this Confidence Score to decide if human-in-the-loop review is required.

### 5. Semantic ML Enrichment (`enrichment.py`)
Raw items (`"Milk": 2.50`) are intelligently profiled with meta-categorization.
- **Category Classification Engine**: A keyword-based classifier loops across dictionaries to assign items into exact financial taxonomy categories: `Food`, `Medicine`, `Groceries`, `Entertainment`, `Travel`, `Utilities`, or `Shopping`. (e.g., finding "pizza" tags it as "Food", finding "flight" tags it as "Travel").
- **Payment Method Detection**: Recursively searches the document for bounded identifiers like `upi`, `credit`, `visa`, or `cash` to log transaction methodologies.
- **Location & City Mapping**: Uses regional regex rules to target 6-digit postal codes (e.g. `400 053`) situated primarily on the top header, stepping backward sequentially to natively extract the true city string (e.g., "Mumbai") while stripping away unneeded address artifacts.

### 6. JSON Schema Formatter (`json_formatter.py`)
All parsed, scored, and enriched nodes are collated back tightly into a strict dictionary mapping directly corresponding to the frontend applications models, guaranteeing that the API's shape never drifts.

---

## ⚡ High-Performance Architecture Features

- **Asynchronous Task Offloading**: Built on FastAPI, the `POST /scan-receipt` handler manages network I/O asynchronously. The heavy, CPU-bound OpenCV/Tesseract routines are strictly wrapped in `asyncio.to_thread` calls so they never block the primary event loop.
- **Buffered Streaming**: The endpoint utilizes `receipt_image.read(1024 * 1024)` in memory chunks. If an attacker uploads a massive 5GB file, the server violently errors out at `5MB` on the stream iteration itself, entirely neutralizing RAM overflow attacks.
- **Timeout Probes**: Receipt parsing operates under an absolute constraint (`PROCESS_TIMEOUT_SECONDS = 15`). If a highly dense or corrupt image stalls the OCR engine, `asyncio.wait_for` safely snipes the orphan thread, returning a graceful `504 Timeout` and returning container stability. 
- **Automated Garbage Collection**: Uploaded buffers live sequentially in `temp_uploads/`. The router enforces strict `finally:` teardown logic to purge temp files physically off the disk regardless of script execution success or failure.

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- **Python 3.9+**
- **Tesseract OCR**: Needs to be installed system-wide.
  - *Ubuntu*: `sudo apt-get install tesseract-ocr`
  - *Mac*: `brew install tesseract`
  - *Windows*: Download the executable and ensure it's added to your system `PATH` (`C:\Program Files\Tesseract-OCR\tesseract.exe`).
- **OpenCV Dependencies**: `opencv-python` natively requires system graphic libraries. Linux environments may require `libgl1-mesa-glx` or `ffmpeg`.

### Installation

1. Clone the repository and navigate into the project:
   ```bash
   git clone <your-repo> receipt-scanner-money-managment
   cd receipt-scanner-money-managment
   ```

2. Create a virtual environment and load the dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

### Running the Production Server

Start the Uvicorn ASGI server natively:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```
Monitor the startup logs. The API actively listens on `http://localhost:8000`.

---

## 🔌 API Reference Endpoints

### 1. Process Receipt (`POST /api/scan-receipt`)

Ingests an image, drives it through the deep extraction pipeline, audits the math, tags the items, and returns the structural data.

- **Method**: `POST`
- **Content-Type**: `multipart/form-data`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `receipt_image` | File | Yes | Image of the receipt up to 5MB. `.png`, `.jpg`, `.jpeg`, `.webp` |
| `paid_by_user_id` | str | Yes | String associating the transaction to a user. |

**Example Request:**
```bash
curl -X POST "http://localhost:8000/api/scan-receipt" \
  -F "receipt_image=@sample_receipt.jpg" \
  -F "paid_by_user_id=usr_98a76d11"
```

**Example JSON Response:**
```json
{
  "vendor": "McDonalds",
  "location": "New York",
  "date": "2023-10-05",
  "paid_by": "usr_98a76d11",
  "payment_method": "Credit",
  "items": [
    {
      "name": "Big Mac Combo",
      "price": 8.99,
      "category": "Food"
    }
  ],
  "subtotal": 8.99,
  "taxes": [
    {
      "name": "CGST",
      "amount": 0.40
    },
    {
       "name": "SGST",
       "amount": 0.40
    }
  ],
  "total": 9.79,
  "confidence_score": 1.0,
  "processing_time_ms": 1342,
  "request_id": "8f395b28-1b22-44ed-9257-2342ab3cdea"
}
```

### 2. Live Probes (`GET /health`)

Lightweight polling endpoint to verify container readiness in Dockerized environments.

```bash
curl http://localhost:8000/health
```
```json
{
  "status": "running"
}
```

---

## 🧪 Testing and Visualization

### Unit Testing
This repository houses strict test suites tailored via Pytest validating math constraints and OCR parsing bounds. Run them safely against local branches:
```bash
pytest tests/
```

### Jupyter Visualization Notebooks
We heavily iterate on OpenCV preprocessing matrices and OCR engine flags natively using Jupyter. Run `jupyter notebook` and navigate the `notebooks/` directory to visibly peel back step-by-step structural parses per bill instance.

---
*Built intricately for precise personal finance automation.*
