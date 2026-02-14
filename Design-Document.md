
### 1. Context Design

```mermaid
flowchart TD
    %% Client Layer (UI / Inputs & Outputs)
    subgraph Client_Tier ["Client Layer (Next.js UI)"]
        direction TB
        Input_Img["<b>Image Upload</b><br/>US 1: Screenshot"]:::up
        Input_URL["<b>URL Paste</b><br/>US 1: Web Link"]:::up
        Input_Text["<b>Raw Text</b><br/>US 1: Paste Text"]:::up

        Res_Score["<b>Veracity Score</b><br/>US 2: 0-100%"]:::up
        Res_Evidence["<b>Evidence Links</b><br/>US 3: Sources"]:::up
        Res_Phish["<b>Safety Flags</b><br/>US 4: Phishing/Scam"]:::up
        Res_Privacy["<b>Privacy Risk</b><br/>US 5: Tracker Audit"]:::up
    end

    %% Ingestion Layer (Gateway & Normalization)
    subgraph Ingestion_Layer ["Ingestion & Normalization Service"]
        Router(("<b>API Gateway</b><br/>Route Handler")):::main
        Norm_Engine["<b>Normalization</b><br/>Standardize Payload"]:::main
        Scraper["<b>HTML Scraper</b><br/>Extract Metadata"]:::main
    end

    %% External Vision API
    VisionAPI[("<b>Vision / OCR API</b><br/>OpenAI/Tesseract")]:::db

    %% Core Engines
    subgraph Core_Engines ["Zeda Core Analysis"]
        Orchestrator(("<b>Orchestrator</b><br/>Task Router")):::main

        subgraph Verify_Engine ["Verify Engine (Integrity)"]
            LLM_Claim["<b>LLM Extractor</b><br/>1-2 Sentence Claim"]:::main
            ComputeScore["<b>Scoring Engine</b><br/>Compute Trust"]:::main
        end

        subgraph Protect_Engine ["Protect Engine (Identity)"]
            Phishing["<b>Scam Logic</b><br/>Urgency & Lookalikes"]:::main
            Auditor["<b>Tracker Auditor</b><br/>Scan Scripts"]:::main
        end
        
        Aggregator["<b>Response Aggregator</b><br/>Format Dashboard"]:::main
    end

    %% External Data / APIs
    SearchAPIs[("<b>Search / Fact APIs</b><br/>Google/Brave Search")]:::db
    TrackerLists[("<b>Tracker Lists</b><br/>Open Source Registries")]:::db

    %% --- Connections & Flow ---
    
    %% Inputs to Gateway
    Input_Img --> Router
    Input_URL --> Router
    Input_Text --> Router

    %% Normalization Routing
    Router --> Norm_Engine
    Norm_Engine -->|If Image| VisionAPI
    VisionAPI -->|Extracted Text| Orchestrator
    Norm_Engine -->|If URL| Scraper
    Scraper -->|Parsed HTML/Text| Orchestrator
    Norm_Engine -->|If Raw Text| Orchestrator

    %% Orchestrator to Engines
    Orchestrator --> LLM_Claim
    Orchestrator --> Phishing
    Orchestrator --> Auditor

    %% Verify Engine Flow
    LLM_Claim --> ComputeScore
    ComputeScore <-->|Cross-Reference| SearchAPIs
    
    %% Protect Engine Flow
    Auditor <-->|Check Domains| TrackerLists

    %% Aggregation to Outputs
    ComputeScore --> Aggregator
    Phishing --> Aggregator
    Auditor --> Aggregator

    Aggregator --> Res_Score
    Aggregator --> Res_Evidence
    Aggregator --> Res_Phish
    Aggregator --> Res_Privacy

    %% --- Styles ---
    classDef main fill:#BBDEFB,stroke:#0D47A1,stroke-width:4px,color:#000;
    classDef up fill:#C8E6C9,stroke:#1B5E20,stroke-width:2px,color:#000;
    classDef db fill:#FFCCBC,stroke:#D84315,stroke-width:2px,stroke-dasharray: 5 5,color:#000;

```

---

### 2. Architecture

```mermaid
flowchart TB
    %% ==========================================
    %% NEXT.JS FRONTEND (Port 3000)
    %% ==========================================
    subgraph Frontend ["Next.js Frontend (localhost:3000)"]
        direction TB
        UI["<b>React UI Components</b><br/>(page.tsx)"]:::front
        State["<b>Client State</b><br/>(Loading, Result Data)"]:::front
        Fetch["<b>HTTP Client</b><br/>(fetch / axios)"]:::front
        
        UI -->|Triggers| State
        State -->|Sends Payload| Fetch
    end

    %% ==========================================
    %% THE API BOUNDARY (Network Layer)
    %% ==========================================
    JSON_Payload["<b>JSON API Contract</b><br/>POST /api/ingest<br/>{ inputType, content }"]:::contract

    Fetch --> JSON_Payload

    %% ==========================================
    %% EXPRESS BACKEND (Port 8000) - Your Domain
    %% ==========================================
    subgraph Backend ["Express.js Backend (localhost:8000)"]
        direction TB
        Server["<b>Express Server</b><br/>(server.ts / CORS)"]:::back
        Router["<b>API Router</b><br/>(/api/...)"]:::back
        
        subgraph Controllers ["Controllers (Business Logic)"]
            Ctrl_Ingest["<b>Ingest Controller</b><br/>(ingest.ts)"]:::back
            Ctrl_Verify["<b>Verify Controller</b><br/>(verify.ts)"]:::back
            Ctrl_Protect["<b>Protect Controller</b><br/>(protect.ts)"]:::back
        end

        Server --> Router
        Router -->|/api/ingest| Ctrl_Ingest
        Router -->|/api/verify| Ctrl_Verify
        Router -->|/api/protect| Ctrl_Protect
    end

    JSON_Payload --> Server

    %% ==========================================
    %% EXTERNAL APIS (Data & AI Layer)
    %% ==========================================
    subgraph External ["External Services"]
        OpenAI[("<b>OpenAI Vision</b><br/>OCR & LLM")]:::ext
        Google[("<b>Google Search API</b><br/>Fact Checking")]:::ext
        Lists[("<b>Tracker DB</b><br/>Privacy Checks")]:::ext
    end

    Ctrl_Ingest <--> OpenAI
    Ctrl_Verify <--> Google
    Ctrl_Protect <--> Lists

    %% ==========================================
    %% THE RETURN TRIP
    %% ==========================================
    JSON_Response["<b>JSON Response</b><br/>{ verdict, score, flags }"]:::contract
    
    Controllers --> JSON_Response
    JSON_Response --> Fetch

    %% ==========================================
    %% STYLING
    %% ==========================================
    classDef front fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#000
    classDef back fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#000
    classDef contract fill:#FFF3E0,stroke:#E65100,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    classDef ext fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#000

```