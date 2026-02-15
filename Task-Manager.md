
Task | Owner | Duration (hrs) | Deadline | Status | Files to work on
-- | -- | -- | -- | -- | --
Research (similar tools + scoring signals + domain allowlist targets) | @Everyone | 2.0 | Feb 14 02:30 PM | 🔄 In Progress | README.md, tracker-list.json
Backend setup (env validation, error handling, CORS, body limits, /health) | @Backend-A | 1.0 | Feb 14 03:30 PM | ✅ Done | server.ts
Ingest endpoint + normalization (validate input → normalized payload) | @Backend-A | 1.25 | Feb 14 04:45 PM | ✅ Done | controllers/ingest.ts
Image ingestion (OpenAI Vision OCR/extraction + base64 guards) | Ayub | 1.5 | Feb 14 06:15 PM | ✅ Done | lib/openai.ts, controllers/ingest.ts, tsconfig.json
URL ingestion (fetch w/ timeout + parse title/meta + visible text) | Ayub | 1.25 | Feb 14 07:30 PM | ✅ Done | lib/scrape.ts (new), controllers/ingest.ts
Verify engine (claim extraction + web search integration + evidence shaping) | Ayub | 2.0 | Feb 14 09:30 PM | ✅ Done | controllers/verify.ts, lib/openai.ts, lib/search.ts
Veracity scoring (0–100 score + rationale bullets + heuristics) | Ayub | 1.25 | Feb 14 10:45 PM | ✅ Done | controllers/verify.ts
Protect engine (phishing flags + lookalike domain checks + PII detect/mask) | Ayub | 2.5 | Feb 15 01:15 AM | ✅ Done | controllers/protect.ts
Tracker audit + privacy risk (extract 3rd-party resources + match tracker-list) | @Backend-C | 1.5 | Feb 15 02:45 AM | ⏳ Not Started | controllers/protect.ts, tracker-list.json
Hardening + demo proof (logging, caching, rate limit, fixtures + tests) | @Everyone | 2.0 | Feb 15 04:45 AM | ⏳ Not Started | server.ts, controllers/ingest.ts, etc.

## Extra Functionalities

| # | Task | Owner | Duration (hrs) | Depends on | Status | Files to work on |
| - | ---- | ----- | -------------- | ---------- | ------ | ---------------- |
| 1 | **Extension foundation** (MV3 manifest + build to `dist/` + load-unpacked works) | @Ext-A | 2.0 | - | Not Started | `extension/manifest.json`, `extension/package.json` *(new)*, `extension/tsconfig.json` *(new)*, build config *(new)*, `extension/dist/` |
| 2 | **Service worker core** (message listener + injection trigger via action/shortcut) | @Ext-A | 2.0 | 1 | Not Started | `extension/src/background/service-worker.ts`, `extension/src/content/content-script.ts`, `extension/src/shared/message-types.ts` |
| 3 | **Sidebar injection + UI shell** (Shadow DOM container + slide open/close + basic layout) | @Ext-B | 2.5 | 1,2 | Not Started | `extension/src/content/content-script.ts`, `extension/src/content/sidebar.ts`, `extension/src/content/sidebar.css` |
| 4 | **User actions + messaging** (analyze selection / URL / pasted text -> send typed requests -> render progress + errors) | @Ext-C | 3.0 | 3 | Not Started | `extension/src/content/sidebar.ts`, `extension/src/shared/message-types.ts`, `extension/src/shared/api-types.ts` |
| 5 | **Backend API integration + hardening** (SW calls `/api/ingest` `/api/verify` `/api/protect`, merges response, adds timeout/retry + TTL cache + minimal-permissions/privacy) | @Ext-A + @Everyone | 3.5 | 2,4 | Not Started | `extension/src/background/service-worker.ts`, `extension/src/shared/api-types.ts`, `extension/manifest.json`, *(optional)* helper in `extension/src/shared/*` |
