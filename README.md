# ProcureSure – AI-Powered GeM Bid Compliance Verification

ProcureSure is an AI-powered prototype designed to assist government procurement officers in reviewing bidder submissions on the Government e-Marketplace (GeM).

The platform explores an evidence-first approach to procurement compliance by combining document processing, structured verification results, cross-document contradiction detection, and human review within a unified workbench.

## Problem Statement

Manual verification of procurement documents is time-consuming and prone to inconsistencies. Reviewing multiple documents to identify missing information, compliance failures, and conflicting details can create significant challenges for procurement officers.

ProcureSure aims to simplify this process through an integrated document verification and review workflow.

## Current Prototype Features

- **Verification Dashboard:** Centralized view of bid verification cases and items requiring attention.
- **Document Intake:** Interface for submitting bidder documents and initiating the verification workflow.
- **Compliance Workbench:** Structured presentation of tender requirements and verification outcomes.
- **Evidence Grounding:** Links findings to document references, pages, source snippets, and evidence locations.
- **Contradiction Detection:** Highlights conflicting information across different submitted documents.
- **Human Review Queue:** Allows officers to confirm discrepancies, dismiss findings, or request clarification.
- **Backend Verification Pipeline:** Includes document extraction, evidence grounding, compliance evaluation, and result orchestration.

### Demonstration Scenarios

The current frontend prototype includes seeded demonstration cases:

| Case | Demonstration |
|---|---|
| BluePeak Solutions | Successful compliance verification |
| Pragati Technologies | Compliance failures |
| Suryodaya Infra | Ambiguous findings requiring human review |
| Bharat Devices | Cross-document contradiction and evidence inspection |

These are demonstration cases, not live procurement records.

## System Workflow

1. Upload tender and bidder documents.
2. Extract relevant information from the submitted documents.
3. Associate extracted information with supporting document evidence.
4. Evaluate compliance against applicable requirements.
5. Identify missing information, failures, and contradictions.
6. Present findings for procurement officer review and adjudication.

## Technology Stack

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- TanStack Table
- Framer Motion

### Backend
- Python
- FastAPI
- Uvicorn
- Pydantic
- PyMuPDF
- Tesseract OCR
- Pillow
- NumPy
- Google Gemini API integration

## Repository Structure

```text
hackathon/
├── backend/
│   ├── api/
│   ├── core/
│   ├── extraction/
│   ├── ingestion/
│   ├── integrations/
│   ├── orchestration/
│   └── verification/
├── contracts/
├── data/
├── docs/
├── frontend/
│   └── src/
├── scripts/
├── tests/
├── .env.example
├── requirements.txt
└── Procfile
```

## Getting Started

### Prerequisites

- Git
- Node.js and npm
- Python
- Tesseract OCR (if using OCR functionality)

### Clone the Repository

```bash
git clone https://github.com/garvmahajan20/hackathon.git
cd hackathon
```

### Run the Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the local URL provided by Vite in your terminal.

To build the frontend:

```bash
npm run build
```

### Run the Backend

From the repository root, create and activate a Python virtual environment.

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux/macOS:**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables using `.env.example`. Add API credentials where necessary and never commit secrets.

Start the backend:

```bash
uvicorn backend.api.app:app --reload
```

The API documentation is generally available at:

`http://127.0.0.1:8000/docs`

## Prototype Scope and Limitations

- The frontend demonstration currently uses seeded cases and simulated processing states.
- Evidence navigation in the local frontend demo uses seeded document evidence.
- Backend execution and frontend integration require separate configuration.
- External verification services depend on valid credentials and enabled integrations.
- The platform assists procurement officers; final adjudication remains a human responsibility.

## Future Scope

Potential enhancements include:
- Advanced detection of forged stamps and signatures.
- Forensic identification of altered or manipulated certificates.
- Expanded document authenticity verification.

## Project

Developed as part of **Smart India Hackathon 2026**, addressing challenges in government procurement document verification and compliance review.

---

*ProcureSure is an evolving prototype. Features and integration status may change as development progresses.*
