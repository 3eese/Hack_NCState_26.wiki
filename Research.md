This will contains research
1. Use gemini API to detect the user request and analyze with its database to score it
* Things to check:
  * *  A) AI-generated likelihood (style patterns, generic phrasing, repetition, unnatural consistency)
  * *  B) Fraud/misinformation risk (money asks, urgency, impersonation, suspicious links, unverifiable claims)
2. Output could be score from different analyzing angles, and some "official" websites or news to give some evidence
* Ask Gemini to output only JSON like:
  * * ai_generated_likelihood: 0–100
  * * fraud_likelihood: 0–100
  * * red_flags: list
  * * claims_to_verify: list
  * * recommended_checks: list (e.g., reverse image search, check official domain, etc.)
3. browser extension and web app would be reasonable to build
