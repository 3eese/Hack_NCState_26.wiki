# Zeda — Verify Misinformation + Protect Your Identity

**Is This Real?** is a hackathon MVP that helps users verify suspicious content and reduce risk from scams and identity theft.

It supports **3 inputs**:
- **Image** (screenshot of email/post/text)
- **URL** (link to a post/article/page)
- **Text** (copy-pasted message or claim)

It provides **2 modes**:
1) **Verify Mode (Misinformation / Fake Announcements)**  
2) **Protect Mode (Personal Info Tracking + Scam / Identity Theft Prevention)**

> ⚠️ Disclaimer: This tool provides probabilistic signals based on publicly available evidence and heuristics. It cannot guarantee authenticity or prevent all fraud.

---

## Table of Contents
- [Problem](#problem)
- [Solution](#solution)
- [Inputs](#inputs)
- [Modes](#modes)
  - [Verify Mode](#verify-mode-misinformation--fake-announcements)
  - [Protect Mode](#protect-mode-personal-info--identity-protection)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [API Keys](#api-keys)
- [Project Structure](#project-structure)
- [Scoring](#scoring)
- [Privacy & Data Handling](#privacy--data-handling)
- [Demo Script](#demo-script)
- [Roadmap](#roadmap)

---

## Problem
Misinformation and scams spread fast—especially through screenshots and forwarded messages.
Screenshots remove context (source URL, timestamps, account verification, thread history) and are easy to fabricate.

Separately, people are increasingly at risk of **identity theft**, **phishing**, and **data misuse** as personal info is exposed across sites, leaks, and social engineering attempts.

---

## Solution
Users submit a **screenshot / URL / text** and receive:
- **Verdict:** Likely Real / Unverified / Likely Fake (or High/Medium/Low Risk)
- **Confidence Score:** 0–100
- **Why:** short bullet explanations (what matched, what didn’t)
- **Evidence Links:** official sources, reputable coverage, fact-check results (optional)
- **Safety Flags:** phishing cues, suspicious domains, requests for payment/credentials, etc.

---

## Inputs

### 1) Image
Upload screenshots of:
- Emails, DMs, Discord messages
- Instagram/Twitter posts
- Text messages
- “Official-looking” announcements

### 2) URL
Paste a link to:
- A news article / blog post
- A social post (public)
- A landing page that looks like an official login/payment page

### 3) Text
Paste:
- The message contents
- The “claim” or announcement
- A suspicious email body

---

## Modes

## Verify Mode (Misinformation / Fake Announcements)
Goal: determine whether a claim is backed by public evidence.

**Signals**
- Official-source match (official domain/newsroom or known official handle)
- Cross-source consistency (2+ reputable sources)
- Fact-check database hits (optional)
- Red flags (urgent money request, credential reset, sketchy links)

**Output**
- Verdict + confidence
- Evidence links
- “What to check next” guidance (e.g., “go to official website directly, don’t click links”)

---

## Protect Mode (Personal Info + Identity Protection)
Goal: help users understand where their personal info might be exposed and reduce risk of scams, identity theft, and misuse of data.

### What Protect Mode does
1) **PII Detection (local or server-side)**
   - Detects and highlights personal information found in submitted text/images/URLs, such as:
     - Emails, phone numbers, addresses
     - Names, usernames
     - Payment-related terms (NOT full card scanning in MVP)
   - Warns users before they share or repost content containing sensitive info.

2) **Phishing & Scam Risk Checks**
   - Flags lookalike domains and suspicious URLs
   - Detects common scam patterns:
     - Urgency (“act now”, “final notice”)
     - Credential reset prompts
     - Payment/crypto/wire transfer instructions
     - Shortened links and unusual domains

3) **Exposure Monitoring (Optional / Stretch)**
   - User can add **their own** identifiers to monitor:
     - email
     - phone
     - username/handle
   - The system runs periodic checks (using search APIs / breach APIs, if integrated) and reports:
     - “Found your email/username on these public pages”
     - “Found potential leak mentions” (with links)

> ⚠️ Responsible Use: Protect Mode is designed for users to monitor **their own** information. Do not use it to search for or track other people.

---

## How It Works

### Shared Pipeline (Image/URL/Text → Structured Claim)
1. **Normalize input**
   - Image → OCR/vision text extraction
   - URL → fetch page title/snippet + extract key text (where allowed)
   - Text → direct ingestion
2. **Extract**
   - Claim summary (1–2 sentences)
   - Entities (org/person), dates, locations
   - URLs, emails, phone numbers
3. **Route to mode**
   - Verify Mode → evidence search + consistency checks
   - Protect Mode → PII detection + phishing/scam checks + optional monitoring

---

## Tech Stack (fastest MVP)
- **Frontend:** Next.js (upload + paste URL + paste text)
- **Backend:** Next.js API routes (or FastAPI)
- **OCR/Vision:** OpenAI Vision OR Tesseract fallback
- **Search API:** Google Custom Search OR Brave Search (choose one)
- **Fact-check:** Google Fact Check Tools API (optional)
- **Storage (optional):** SQLite/Postgres (only if you implement monitoring/accounts)

---
