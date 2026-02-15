# Zeda

### Verify Misinformation. Protect Your Identity.

*An AI-driven cognitive firewall mitigating the risks of synthetic media, phishing, and identity compromise.*

> ⚠️ **Disclaimer:** Zeda provides probabilistic risk signals based on publicly available intelligence and heuristics. It is designed as an analytical aid and does not guarantee absolute authenticity or total fraud prevention.

---

## **The Problem Statement**

Currently, we are facing a dual crisis of **Synthetic Reality** and **Invisible Surveillance**. Users are caught between two fires:

1. **Inbound Misinformation:** Sophisticated "campus alerts," fake news screenshots, and AI-generated social posts spread panic and manipulate public opinion before they can be verified.
2. **Outbound Data Leaks:** Personal identities are being harvested by aggressive trackers and "shadow cookies" without consent, making individuals vulnerable to identity theft, targeted scams, and data misuse.

Current tools are fragmented—you either have a privacy blocker or a fact-checker, but never a unified defense for the **modern digital citizen.**

---

## **The Solution: A Dual-Engine Defense Platform**

Our platform serves as a "Security Command Center" that protects both what you **see** and what you **share**.

#### **1. The Veracity Engine (Inbound Protection)**

* **Snapshot Verification:** Users upload screenshots of suspicious emails, texts, or posts.
* **AI Fact-Checking:** The system uses OCR to extract claims and cross-references them against verified official sources and real-time news APIs.
* **Trust Score:** It assigns a "Veracity Index" (0–100%) and highlights logical fallacies or AI-generated markers in the content.

#### **2. The Identity Guard (Outbound Protection)**

* **Privacy Auditor:** A real-time scan of how platforms handle your data, identifying hidden trackers and the long-term "identity footprint" created by your browser cookies.
* **Risk Mitigation:** It alerts users to "High-Risk" apps and sites that are aggressively profiling them, preventing identity theft before it starts.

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

---

## Proposed Next Feature

- [Manifest V3 Extension: Sliding Sidebar Design & Implementation](MV3-Extension-Sliding-Sidebar)
