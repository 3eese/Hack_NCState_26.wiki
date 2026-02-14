
Task | Owner | Duration (hrs) | Deadline | Status | Files to work on
-- | -- | -- | -- | -- | --
Research (similar tools + scoring signals + domain allowlist targets) | @Everyone | 2.0 | Feb 14 02:30 PM | 🔄 In Progress | README.md, tracker-list.json
Backend setup (env validation, error handling, CORS, body limits, /health) | @Backend-A | 1.0 | Feb 14 03:30 PM | ✅ Done | server.ts
Ingest endpoint + normalization (validate input → normalized payload) | @Backend-A | 1.25 | Feb 14 04:45 PM | ✅ Done | controllers/ingest.ts
Image ingestion (OpenAI Vision OCR/extraction + base64 guards) | Ayub | 1.5 | Feb 14 06:15 PM | ✅ Done | lib/openai.ts, controllers/ingest.ts, tsconfig.json
URL ingestion (fetch w/ timeout + parse title/meta + visible text) | Ayub | 1.25 | Feb 14 07:30 PM | 🚀 Up Next | lib/scrape.ts (new), controllers/ingest.ts
Verify engine (claim extraction + web search integration + evidence shaping) | Ayub | 2.0 | Feb 14 09:30 PM | ⏳ Not Started | controllers/verify.ts, lib/openai.ts, lib/search.ts
Veracity scoring (0–100 score + rationale bullets + heuristics) | Ayub | 1.25 | Feb 14 10:45 PM | ⏳ Not Started | controllers/verify.ts
Protect engine (phishing flags + lookalike domain checks + PII detect/mask) | @Backend-C | 2.5 | Feb 15 01:15 AM | ⏳ Not Started | controllers/protect.ts
Tracker audit + privacy risk (extract 3rd-party resources + match tracker-list) | @Backend-C | 1.5 | Feb 15 02:45 AM | ⏳ Not Started | controllers/protect.ts, tracker-list.json
Hardening + demo proof (logging, caching, rate limit, fixtures + tests) | @Everyone | 2.0 | Feb 15 04:45 AM | ⏳ Not Started | server.ts, controllers/ingest.ts, etc.
