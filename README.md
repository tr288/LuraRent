Lura-Rent: AI-Powered Rental Agreement Auditor

Developed a Python-based desktop application that analyzes legal documents, summarizes key clauses, and highlights potential risks for users.
Built a secure local application that processes documents on the user's system without relying on third-party cloud services, ensuring better data privacy.

Lura Rent is an AI-powered application designed to analyse rental agreements, identify potentially problematic clauses, and provide users with clearer explanations of legal terms and tenant-related risks.

## Problem Statement

Rental agreements often contain complex legal language that tenants may find difficult to understand. Identifying potentially unfavourable clauses can be challenging without legal expertise.

Lura Rent aims to make rental agreement review more accessible by analysing clauses and highlighting potential concerns.

## Key Features

- **Agreement Analysis:** Analyse rental agreement documents.
- **Clause-Level Review:** Examine individual clauses for potential risks.
- **Risk Identification:** Highlight clauses that may require attention.
- **AI-Generated Insights:** Provide simplified explanations and tenant advisories.
- **Interactive AI Assistance:** Allow users to ask questions about their agreement.

## Data Pipeline

The data-generation pipeline was developed to:
- Extract text from PDF rental agreements.
- Segment documents into individual clauses.
- Filter irrelevant content and remove duplicates.
- Generate structured clause-level analyses using the Gemini API.
- Export results into JSON format for downstream model-training workflows.
- Save progress incrementally to support recovery and resuming.

## Technology Stack

- Python
- Gemini API
- PDFPlumber
- JSON
- Streamlit

## Team Contributions

This is a collaborative project.

- **Tanisha — Data Lead:** Developed the data-generation pipeline, including PDF extraction, clause processing, filtering, deduplication and structured dataset generation.
- **Razeen — AI Lead:** Led AI integration and model-related development, including dataset repair work.
- **Gurpreet — Frontend Lead:** Led frontend development and user interface implementation.

## Disclaimer

Lura Rent is an informational agreement-analysis tool and does not replace professional legal advice.

## Application Screenshots

### Homepage
![Lura Rent Homepage](screenshots/homepage.png)

![Lura Rent Homepage](screenshots/homepage2.png)

### Agreement Analysis
![Agreement Analysis](screenshots/agreement_analysis_1.png)

![Agreement Analysis](screenshots/agreement_analysis_2.png)

### Audit Report
![Audit Report](screenshots/bot1.png)
![Audit Report](screenshots/bot2.png)
![Audit Report](screenshots/bot3.png)