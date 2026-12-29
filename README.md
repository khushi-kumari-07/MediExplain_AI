# MediExplain AI - Medical Language Translator

AI-powered web application to help people understand medical reports, handwritten prescriptions and medical terminology in simple Hindi and English.

**BCA Final-Year Project, 2026**
**Status:** Proposed / planning stage. The features below describe the planned system.

> **Disclaimer:** This is an educational tool. It does not diagnose, prescribe, recommend dosage changes or handle emergencies. Always consult a qualified doctor or pharmacist.

## Table of Contents

- [Team](#team)
- [Problem Statement](#problem-statement)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Data Flow Diagrams](#data-flow-diagrams)
- [ER Diagram](#er-diagram)
- [Development Roadmap](#development-roadmap)
- [Privacy and Safety](#privacy-and-safety)
- [Limitations](#limitations)
- [Future Scope](#future-scope)
- [References](#references)

## Team

- Khushi Kumari
- Ritika Kumari
- Shweta Kumari

## Problem Statement

Medical reports and prescriptions contain technical terms, abbreviations, laboratory values and handwriting that patients and families often find hard to understand. MediExplain AI aims to explain them in plain language without changing the original information or making clinical decisions.

## Features

| Module | Description |
|---|---|
| Medical Report Analyzer | Extracts parameters from PDF or image reports, keeping original values, units and reference ranges |
| Handwritten Prescription Reader | Experimental; marks unclear text and requires user verification |
| Medical Language Translator | Explains terms and abbreviations in Hindi and English |
| AI Medical Assistant | Answers questions using document context and trusted references |
| Report Comparison | Compares matching parameters across two reports |
| Medicine Information | Educational information on generic medicines and warnings |
| PDF Summary Generator | Downloadable explanation summary |
| Dashboard and History | Upload, history, settings and deletion controls |

## Technology Stack

These are proposed candidates and may change after prototyping.

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Document processing | PyMuPDF, Tesseract OCR, handwriting recognition |
| AI and knowledge | NLP, LLM, RAG |
| Database | MySQL |
| Vector store | ChromaDB |

## System Architecture

```mermaid
flowchart TD
    UI["Web UI"] --> API["FastAPI Backend"]
    API --> DP["Document Processing: PDF, OCR, Handwriting"]
    DP --> AI["AI Layer: NLP, LLM, RAG"]
    AI --> APP["Services: Explain, Q and A, Compare, Summary"]
    API --> DB[("MySQL and File Storage")]
    AI --> VS[("Vector Store")]
```

## Data Flow Diagrams

Rectangles are external entities, rounded shapes are processes and cylinders are data stores.

### Level 0 (Context Diagram)

```mermaid
flowchart LR
    U["User"] -->|"Documents, questions, account details"| S(["0. MediExplain AI System"])
    S -->|"Explanations, answers, comparisons, PDF summary"| U
    K["Trusted Medical Sources"] -->|"Reference information"| S
```

### Level 1

```mermaid
flowchart TD
    U["User"]
    K["Trusted Medical Sources"]

    P1(["1. Manage Account"])
    P2(["2. Upload and Validate"])
    P3(["3. Extract Text"])
    P4(["4. Explain Terms"])
    P5(["5. Answer Questions"])
    P6(["6. Compare Reports"])
    P7(["7. Generate Summary"])

    D1[("D1 Users")]
    D2[("D2 Documents")]
    D3[("D3 Extracted Data")]
    D4[("D4 Explanations")]
    D5[("D5 Knowledge Base")]
    D6[("D6 Comparisons")]

    U -->|"Login details"| P1
    P1 -->|"Account status"| U
    P1 <--> D1
    U -->|"Report or prescription"| P2
    P2 --> D2
    D2 --> P3
    P3 --> D3
    P3 -->|"Text for verification"| U
    U -->|"Verified or corrected text"| P3
    K --> D5
    D3 --> P4
    D5 --> P4
    P4 --> D4
    P4 -->|"Explanation"| U
    U -->|"Question"| P5
    D3 --> P5
    D5 --> P5
    P5 -->|"Answer"| U
    U -->|"Select two reports"| P6
    D3 --> P6
    P6 --> D6
    P6 -->|"Differences"| U
    U -->|"Summary request"| P7
    D3 --> P7
    D4 --> P7
    P7 -->|"PDF summary"| U
```

## ER Diagram

This is an initial logical design.

```mermaid
erDiagram
    USER ||--o{ DOCUMENT : uploads
    DOCUMENT ||--o{ EXTRACTED_TEXT : contains
    DOCUMENT ||--o{ EXPLANATION : has
    DOCUMENT ||--o{ REPORT_PARAMETER : includes
    DOCUMENT ||--o{ COMPARISON : "is first in"
    DOCUMENT ||--o{ COMPARISON : "is second in"

    USER {
        int user_id PK
        string name
        string email UK
        string password_hash
        datetime created_at
    }
    DOCUMENT {
        int document_id PK
        int user_id FK
        string file_type
        datetime upload_time
        string processing_status
    }
    EXTRACTED_TEXT {
        int text_id PK
        int document_id FK
        text extracted_text
        float confidence
    }
    EXPLANATION {
        int explanation_id PK
        int document_id FK
        string language
        text explanation_text
        text source_refs
    }
    REPORT_PARAMETER {
        int parameter_id PK
        int document_id FK
        string parameter_name
        string value
        string unit
        string reference_range
    }
    COMPARISON {
        int comparison_id PK
        int document_a FK
        int document_b FK
        datetime created_at
    }
```

## Development Roadmap

- [ ] Foundation: web interface, upload flow, basic backend
- [ ] Printed report text extraction and parameter display
- [ ] Hindi and English terminology explanation
- [ ] AI assistant with trusted reference retrieval
- [ ] Report comparison
- [ ] Prescription recognition prototype (experimental)
- [ ] PDF summary, dashboard and history
- [ ] Testing and deployment

## Privacy and Safety

- Consent is required before processing or saving documents.
- Only synthetic or de-identified data is used for development and demos.
- Passwords are stored as secure hashes.
- Users can delete their documents and associated data.
- Unclear text is marked for verification and never guessed.

## Limitations

- Handwriting and poor image quality can reduce extraction accuracy.
- AI-generated explanations can be incorrect and need verification.
- Reference ranges vary by laboratory, method and age.
- No clinical accuracy is claimed without formal testing.

## Future Scope

- More Indian languages and voice explanations
- Improved handwriting recognition
- Progressive Web App and secure public deployment
- Licensed pharmacy directory integration

## References

- [WHO Digital Health](https://www.who.int/health-topics/digital-health)
- [MedlinePlus](https://medlineplus.gov/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [PyMuPDF](https://pymupdf.readthedocs.io/)
- [Tesseract OCR](https://tesseract-ocr.github.io/)
- [Chroma](https://docs.trychroma.com/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
