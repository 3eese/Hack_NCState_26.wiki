
Task | Owner | Duration (hrs) | Deadline | Status | Files to work on
-- | -- | -- | -- | -- | --
Research (similar tools + scoring signals + domain allowlist targets) | @Everyone | 2.0 | Feb 14 02:30 PM | Not Started | README.md (notes/links), backend/src/lib/tracker-list.json (confirm sources), (optional) backend/docs/research.md
Backend setup (env validation, error handling, CORS, body limits, /health) | @Backend-A | 1.0 | Feb 14 03:30 PM | Not Started | backend/src/server.ts, backend/src/lib/env.ts (new), backend/src/lib/errors.ts (new)
Ingest endpoint + normalization (POST /ingest validate input → normalized payload) | @Backend-A | 1.25 | Feb 14 04:45 PM | Not Started | backend/src/controllers/ingest.ts, backend/src/lib/types.ts (new), (optional) backend/src/lib/entities.ts (new)
Image ingestion (OpenAI Vision OCR/extraction + base64 guards) | @Backend-B | 1.5 | Feb 14 06:15 PM | Not Started | backend/src/lib/openai.ts, backend/src/controllers/ingest.ts
URL ingestion (fetch w/ timeout + parse title/meta + visible text) | @Backend-B | 1.25 | Feb 14 07:30 PM | Not Started | backend/src/lib/search.ts (or create backend/src/lib/scrape.ts), backend/src/controllers/ingest.ts
Verify engine (claim extraction + web search integration + evidence shaping) | @Backend-B | 2.0 | Feb 14 09:30 PM | Not Started | backend/src/controllers/verify.ts, backend/src/lib/openai.ts, backend/src/lib/search.ts
Veracity scoring (0–100 score + rationale bullets + “official-looking/AI marker” heuristics) | @Backend-B | 1.25 | Feb 14 10:45 PM | Not Started | backend/src/controllers/verify.ts, backend/src/lib/types.ts (new)
Protect engine (phishing flags + lookalike domain checks + PII detect/mask) | @Backend-C | 2.5 | Feb 15 01:15 AM | Not Started | backend/src/controllers/protect.ts, backend/src/lib/types.ts (new), (optional) backend/src/lib/domains.ts (new)
Tracker audit + privacy risk (extract third-party resources + match tracker-list + risk score/reasons) | @Backend-C | 1.5 | Feb 15 02:45 AM | Not Started | backend/src/controllers/protect.ts, backend/src/lib/tracker-list.json, (optional) backend/src/lib/domains.ts (new)
Hardening + demo proof (logging/timings, caching, rate limit, fixtures + smoke tests, response formatting for FE) | @Everyone | 2.0 | Feb 15 04:45 AM | Not Started | backend/src/server.ts, backend/src/controllers/ingest.ts, backend/src/lib/cache.ts (new), backend/src/lib/rateLimit.ts (new), backend/src/lib/fixtures/* (new), backend/src/tests/* (new)
