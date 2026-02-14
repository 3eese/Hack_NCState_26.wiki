# Zeda

### Verify Misinformation. Protect Your Identity.

*An AI-driven cognitive firewall mitigating the risks of synthetic media, phishing, and identity compromise.*

> ⚠️ **Disclaimer:** Zeda provides probabilistic risk signals based on publicly available intelligence and heuristics. It is designed as an analytical aid and does not guarantee absolute authenticity or total fraud prevention.

---

## Problem Statement

The rapid proliferation of misinformation and sophisticated social engineering campaigns presents a critical security vulnerability. Malicious actors frequently utilize screenshots and forwarded messages, which strip away verifiable metadata (source URLs, timestamps, account verification), making fabrication trivial and detection difficult. Concurrently, the mass exposure of Personally Identifiable Information (PII) exacerbates the risk of targeted phishing, data misuse, and identity theft. Current consumer solutions lack a unified approach to verifying both the integrity of the information and the safety of the user.

---

## Solution Overview

Zeda provides a dual-layered security architecture. Users submit suspicious digital content—via image uploads, URLs, or raw text snippets—and the system evaluates the input through two specialized engines:

* **Verify Mode (Information Integrity):** Evaluates claims for authenticity. The system cross-references the extracted claim against authoritative public sources and fact-checking databases. It returns a definitive Verdict (Likely Real / Unverified / Likely Fake), a Confidence Score (0–100), and direct links to public evidence.
* **Protect Mode (Threat & Identity Intelligence):** Scans inputs for exposed Personally Identifiable Information (PII) to prevent inadvertent data sharing. It actively flags phishing vectors, lookalike domains, urgency-based social engineering tactics, and high-risk requests for financial or credential transfers.

---

## System Architecture & Workflow

Zeda utilizes a streamlined, three-phase processing pipeline to deliver near real-time analysis:

1. **Data Ingestion & Normalization:** The system standardizes the multi-modal input. Images are processed via optical character recognition (OCR) and vision models to extract text; URLs are scraped for metadata and page content; raw text is ingested directly.
2. **Entity & Claim Extraction:** Natural language processing isolates the core assertion into a concise 1-2 sentence summary. The system simultaneously extracts critical entities, including organizations, dates, locations, embedded URLs, and contact information.
3. **Routing & Heuristic Scoring:** The structured payload is routed to the Verify Engine (for external evidence search and cross-source validation) and the Protect Engine (for PII detection and phishing risk assessment). The combined outputs generate a comprehensive safety report.

---

## Technology Stack

| Component | Technology | Primary Function |
| --- | --- | --- |
| **Frontend Architecture** | Next.js (React) | Client interface, upload handling, and result visualization. |
| **Backend API** | Next.js API Routes | Serverless endpoint routing and data orchestration. |
| **Vision & Extraction** | OpenAI Vision API | Multimodal text extraction and initial claim structuring (with Tesseract fallback). |
| **Search & Validation** | Google Custom Search API | Cross-referencing claims against indexed, authoritative domains. |
| **Fact-Checking (Bonus)** | Google Fact Check Tools API | Querying established fact-checking databases. |
| **Data Persistence** | PostgreSQL / SQLite | Storage layer for user session monitoring and historic query logs (Optional). |
