# Is This Real? (Faker) — AI Screenshot Verifier

**Is This Real?** is a hackathon MVP that helps people verify screenshots of announcements (emails, social posts, Discord messages, texts).  
Users upload a screenshot and get a **verdict**, **confidence score**, and **evidence links** based on official/trusted sources and fact-check databases.

> ⚠️ Disclaimer: This tool provides probabilistic verification based on publicly available evidence. It cannot prove authenticity of a screenshot.

---

## Table of Contents
- [Problem](#problem)
- [Solution](#solution)
- [MVP Scope](#mvp-scope)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [API Keys](#api-keys)
- [Project Structure](#project-structure)
- [Verification Logic](#verification-logic)
- [Demo Script](#demo-script)
- [Roadmap](#roadmap)
- [Team](#team)

---

## Problem
Fake announcements spread fast—especially via screenshots. Screenshots remove context (source URL, timestamp, account verification, thread history) and are easy to fabricate or misattribute.

Common examples:
- “Official” emails requesting urgent payment/password reset
- Fake campus/company announcements
- Edited IG/Discord posts claiming policy changes
- “Breaking news” screenshots without a reputable source

---

## Solution
Upload a screenshot → get:
- **Verdict:** Likely Real / Unverified / Likely Fake
- **Confidence Score:** 0–100
- **Reasoning:** short bullet explanations (what matched, what didn’t)
- **Evidence Links:** official sources, reputable coverage, and fact-check results (when available)

---

## MVP Scope
✅ Included (MVP)
- Screenshot upload
- Text extraction (OCR / vision)
- Claim + entity detection (who/what/when, URLs, call-to-action)
- Web evidence search (official domains + reputable sources)
- Fact-check lookup (optional)
- Scoring + explanation

🚫 Not Included in our plan yet (We can add later)
- Robust image forensics (detecting AI/photoshop with high reliability)

---

## How It Works
1. **Extract text** from screenshot (OCR/vision)
2. **Parse the claim** into structured fields:
   - Organization/person
   - Main claim summary
   - Date/time references
   - URLs, emails, phone numbers
   - Urgency / payment / credential cues
3. **Search for evidence**
   - Official domains/newsrooms (when known)
   - Reputable sources (multiple independent matches)
   - Fact-check databases (if enabled)
4. **Score + Explain**
   - Higher score = higher risk of being fake
   - Output reasons + evidence links used

---

## Tech Stack
- **Frontend:** Next.js (upload UI + results page)
- **Backend:** Next.js API routes (or FastAPI)
- **OCR/Vision:** OpenAI vision OR Tesseract fallback
- **Search API:** Google Custom Search
- **Fact-check:** Google Fact Check Tools API (optional)

---

