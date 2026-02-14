## Functional Requirements - User Stories:

### **User Story 1: Submit Suspicious Content via Multiple Formats**

**Title**: Multi-Modal Data Ingestion Pipeline

**Description**: As a digital citizen, I want to submit suspicious content by uploading an image screenshot, pasting a URL, or dropping in raw text, so that I can easily verify information regardless of its original format.

**Acceptance Criteria**

* The UI provides clear, intuitive input fields for Image Upload, URL insertion, and raw Text paste.
* Image uploads are successfully routed to an OCR/Vision API to extract the raw text.
* The system normalizes any of the three input types into a standardized text payload for backend processing.


### **User Story 2: Generate Veracity Index Score**

**Title**: AI Fact-Checking and Scoring Engine

**Description**: As a user navigating online rumors, I want the system to automatically extract the main claim from my upload and cross-reference it with official public databases, so that I receive a clear "Veracity Index" score (0-100%) indicating if the claim is likely true, unverified, or fake.

**Acceptance Criteria**

* The backend LLM successfully distills the normalized input into a concise 1-2 sentence claim.
* The system queries external search or fact-check APIs using the extracted claim.
* The UI displays a 0-100% Trust Score alongside 2-3 bullet points explaining the AI's reasoning.


### **User Story 3: View Verifiable Evidence Links**

**Title**: Transparent Evidence Presentation

**Description**: As a user seeking the truth, I want to see direct links to the official sources or fact-checking databases that the system used to make its decision, so that I can independently confirm the findings and share reliable sources.

**Acceptance Criteria**

* The results dashboard includes a dedicated "Sources" or "Evidence" section.
* The UI provides clickable hyperlinks routing the user to the reputable news sites, official domains, or fact-check databases referenced by the AI.
* If no reliable sources are found, the UI clearly states that the claim is unsubstantiated.


### **User Story 4: Detect Phishing and Social Engineering Risks**

**Title**: Phishing & Scam Risk Identification

**Description**: As a target of potential scams, I want the platform to analyze the text and embedded links in my submission for urgent manipulation tactics or lookalike domains, so that I am warned before interacting with malicious links or handing over credentials.

**Acceptance Criteria**

* The Protect Engine successfully identifies text phrases indicating artificial urgency (e.g., "Act Now", "Final Notice").
* The system detects and flags mismatched or lookalike URLs (e.g., `chase-bank-login.com` vs `chase.com`).
* The UI prominently displays explicit "Safety Flags" when a phishing or scam risk is detected.


### **User Story 5: Audit URL Privacy and Trackers**

**Title**: URL Privacy and Tracker Auditing

**Description**: As a privacy-conscious user, I want to scan a specific URL to see what hidden trackers and data-harvesting scripts are running, so that I can understand my identity footprint and avoid sites that aggressively profile me.

**Acceptance Criteria**

* Upon URL submission, the Identity Guard simulates a request or checks the domain against a known tracker registry.
* The UI outputs a "Privacy Risk" assessment.
* The dashboard lists the types of data the site is attempting to harvest or the number of active third-party trackers detected.
