# cisa-study-bot

Adaptive study app with **1,007 questions** total:
- **CISA Core (`cisa_question_bank.json`):** 932 original questions across Domains 1–5 (100% preserved for official CISA Smart Study, Weakness Drill, and 150-question Mock Exam).
- **HK & Compliance Extensions (`hk_compliance_bank.json`):** 75 original practitioner-grade scenario questions across:
  - **D6 · HK SFC 2027, PDPO & Cyber Resilience (25Q):** SFC Circular `26EC35` (`SFO/IS/021/2026`) phishing-resistant auth (FIDO2 / WebAuthn), PDPO (Cap. 486) & PCPD Agentic AI guidance, Cap. 653, and cyber-insurance 6 pre-underwriting gates.
  - **D7 · ISO/IEC 42001 & AI Governance (25Q):** AIMS clauses 4–10, Annex A/B controls, AIIA, RAG/LLM data boundaries, Annex SL integration, and ISO/IEC 17021-1 impartiality separation.
  - **D8 · CAMS / AML, Sanctions & Virtual Assets (25Q):** FATF 40 Recommendations & Travel Rule, AMLO (Cap. 615) CDD/EDD/STR, CGSS sanctions screening, TBML, cross-border B2B payment controls, and HK TCSP/SCR verification.

## Modes
- **Smart Study / Weakness Drill / Mock Exam (150Q):** Strictly scoped to CISA Core (D1–D5).
- **HK & AI Sprint (25Q):** Focused mixed sprint across D6–D8 with live timer and review summary.
- **Per-Domain Drill (D1–D8):** Practice any domain independently.
- **Local Progress Persistence:** Saved automatically in browser `localStorage` (`cisa_study_bot_v2`) with in-memory fallback.

## Run Locally

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

*Extension tracks curated via Safe Harbour Academy (`https://safeharbour.hk`) — independent cybersecurity, IT audit, and governance advisory only (not an accredited certification body; holds no insurance intermediary licence).*
