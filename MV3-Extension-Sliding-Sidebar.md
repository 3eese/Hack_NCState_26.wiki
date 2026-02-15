# Zeda Browser Extension (Manifest V3)

## Feature Goal

Build a Chrome-compatible **Manifest V3 extension** that injects a **Sider.ai-style sliding sidebar** into the active page so users can run Zeda checks without leaving their browsing context.

The sidebar should support:

1. Scan selected text
2. Scan current page URL
3. Scan pasted text
4. Render Verify + Protect results using existing backend APIs

---

## Why In-Page Sidebar (instead of native side panel)

An injected in-page sidebar provides:

1. Consistent UX across Chromium browsers
2. Better control over motion/width/interaction
3. Faster user workflow (scan exactly what user highlighted on page)

---

## High-Level Architecture

```mermaid
flowchart LR
    U["User on Website"] --> A["Extension Action / Shortcut"]
    A --> SW["MV3 Service Worker"]
    SW --> INJ["Inject Content Script"]
    INJ --> SB["Sidebar UI (Shadow DOM)"]
    SB --> MSG["chrome.runtime.sendMessage"]
    MSG --> SW
    SW --> API["Zeda Backend API\n/api/ingest\n/api/verify\n/api/protect"]
    API --> SW
    SW --> SB
    SB --> U
```

### Components

1. **`service_worker`**
   1. Receives actions/messages from content script
   2. Calls backend APIs
   3. Returns normalized response payload
2. **`content_script`**
   1. Injects floating right sidebar container
   2. Mounts sidebar in `Shadow DOM` to avoid host page CSS collisions
   3. Handles user actions and result rendering
3. **`manifest.json`**
   1. Defines permissions, host permissions, and entry points
4. **Zeda backend**
   1. Reuses existing endpoints with no frontend coupling

---

## Interaction Sequence

```mermaid
sequenceDiagram
    participant User
    participant Page as Active Web Page
    participant CS as Content Script (Sidebar)
    participant SW as Service Worker
    participant API as Zeda Backend

    User->>Page: Highlight suspicious text
    User->>CS: Click "Analyze Selection"
    CS->>SW: message { action: "scan", mode, payload }
    SW->>API: POST /api/ingest
    API-->>SW: normalized payload
    SW->>API: POST /api/verify
    SW->>API: POST /api/protect
    API-->>SW: reports
    SW-->>CS: merged result + timings
    CS-->>User: Show score, verdict, reasons, evidence links
```

---

## Suggested File Structure

```text
extension/
  manifest.json
  src/
    background/
      service-worker.ts
    content/
      content-script.ts
      sidebar.ts
      sidebar.css
    shared/
      message-types.ts
      api-types.ts
  dist/
```

---

## Implementation Plan

### Phase 1: Extension Shell

1. Create MV3 manifest and service worker
2. Add toolbar action and keyboard shortcut
3. Inject content script on demand into active tab

### Phase 2: Sidebar UI Injection

1. Create fixed right sidebar container
2. Add open/close slide animation
3. Render in `Shadow DOM` for style isolation
4. Add actions:
   1. Analyze selection
   2. Analyze URL
   3. Analyze pasted text

### Phase 3: Message + API Integration

1. Define typed message contract between content script and service worker
2. Service worker calls:
   1. `/api/ingest`
   2. `/api/verify`
   3. `/api/protect`
3. Merge and return normalized extension response

### Phase 4: Performance + Reliability

1. Add request timeout + retry policy in worker
2. Add dedupe cache for repeated scans (short TTL)
3. Add progress states: `Extracting -> Verifying -> Protecting -> Report`
4. Handle backend/API errors with recoverable UI states

### Phase 5: Security + Privacy Hardening

1. Least-privilege permissions
2. No remote code or inline script injection
3. Scan only user-triggered content (selection/current URL/pasted text)
4. Mask sensitive values before logging

---

## Manifest Baseline (MV3)

Required (initial):

1. `manifest_version: 3`
2. `permissions: ["activeTab", "scripting", "storage"]`
3. `host_permissions: ["http://localhost:8000/*"]` (and production API origin)
4. `background.service_worker`
5. `action.default_title`
6. `commands` (optional keyboard shortcut)

---

## Backend Contract Expectations

Extension service worker should receive and normalize:

1. `verdict` and `veracityIndex`
2. `keyFindings`, `fakeParts`, `recommendedActions`
3. `evidenceSources`
4. Optional timing metadata (for UX progress and diagnostics)

---

## Risks and Mitigations

1. **Host page CSS conflicts**
   1. Use Shadow DOM and scoped styles
2. **Slow model/network response**
   1. Use service-worker timeout, fallback message, and cached last result
3. **Permission review friction**
   1. Keep permissions minimal and explain user-triggered scans clearly
4. **Cross-origin/API failures**
   1. Route all backend requests via service worker and explicit host permissions

---

## Definition of Done

1. User can open/close sidebar on any standard page
2. User can run text/url analysis from sidebar
3. Sidebar displays Verify + Protect report from backend
4. Errors/timeouts are handled without page reload
5. Extension package loads in Chromium via "Load unpacked"
