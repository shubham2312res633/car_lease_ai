# Car Lease AI Assistant

An AI-powered FinTech application that helps users understand car lease and loan agreements, identify potentially unfavourable terms, and prepare more informed questions or negotiation points before signing a contract.

The application combines document extraction, machine-learning-based clause classification, LLM-assisted explanations, and a rule-based contract fairness assessment in one workflow.

> **Important:** The application is an informational decision-support tool, not a substitute for legal, financial, or professional advice. A fairness score is an estimate based on the information and rules available to the application; it is not a guarantee that a contract is fair or unfair.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [How It Works](#how-it-works)
- [Machine Learning Approach](#machine-learning-approach)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Deployment](#deployment)
- [Security and Privacy](#security-and-privacy)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Disclaimer](#disclaimer)

---

## Overview

Car lease and auto-loan agreements can contain complex financial terms, fees, penalties, and conditions that are difficult for a customer to interpret. Car Lease AI Assistant is designed to make these documents easier to understand.

A user can upload a contract, extract its text, identify important clauses, and receive explanations of terms that may deserve closer attention. The system also calculates a **Market Fairness Score (0–100)** using its fairness-analysis logic and can provide AI-assisted suggestions for follow-up questions or negotiation.

### Main Goals

1. Reduce the effort required to review long car lease and loan documents.
2. Organize contract clauses into understandable categories.
3. Highlight potentially risky or costly terms.
4. Explain complex contract language in simpler wording.
5. Help users prepare more informed questions before accepting an agreement.

---

## Key Features

### 1. Contract PDF Processing

- Upload car lease or loan agreement PDFs.
- Extract text from digitally generated PDFs.
- Apply OCR to scanned or image-based pages using Tesseract and PDF-to-image processing.
- Prepare extracted text for downstream analysis.

### 2. Machine-Learning Clause Classification

The clause-classification pipeline uses **TF-IDF** for text feature extraction and a **Logistic Regression** classifier to categorize contract sentences into six classes:

| Category | What it represents |
|---|---|
| `INTEREST` | Interest rate, finance charge, or related borrowing-cost language |
| `PAYMENT` | Monthly instalments, due dates, payment conditions, and amounts |
| `PENALTY` | Late fees, breach charges, early termination charges, and other penalties |
| `TERM` | Contract duration, start/end conditions, and term-related provisions |
| `MILEAGE` | Mileage allowance, excess-mileage charges, and usage limits |
| `OTHER` | Clauses that do not fit the other defined categories |

### 3. Contract Analysis and Explanations

- Organizes extracted information into relevant contract topics.
- Uses an LLM-assisted service to explain clauses and summarize important points.
- Helps surface terms that may warrant a closer review.

### 4. Market Fairness Score

- Produces a score on a **0–100** scale.
- Uses the application's fairness-analysis rules and extracted contract information.
- Supports a more structured review of the agreement.

The score should be interpreted alongside the underlying findings. It is not an independently verified market valuation or a legally binding assessment.

### 5. AI Negotiation Assistant

- Helps users understand which terms they may want to question.
- Generates possible negotiation points and suggested wording.
- Can help users prepare for a discussion with a dealer or finance provider.

### 6. VIN Lookup

- Supports vehicle identification using a Vehicle Identification Number (VIN).
- Integrates with the NHTSA vehicle API for available vehicle information.

### 7. Vehicle Price Estimation

The project includes a vehicle price-estimation module intended to provide additional context when reviewing a vehicle and its financing or lease terms. Any estimate depends on the availability, quality, and freshness of the underlying market data.

---

## How It Works

```mermaid
flowchart TD
    A[User uploads lease or loan PDF] --> B[PDF text extraction]
    B --> C{Is the PDF scanned?}
    C -- Yes --> D[OCR with Tesseract]
    C -- No --> E[Use extracted PDF text]
    D --> F[Text cleaning and sentence preparation]
    E --> F
    F --> G[TF-IDF feature extraction]
    G --> H[Logistic Regression clause classifier]
    H --> I[Classified contract clauses]
    I --> J[LLM-assisted explanation and summary]
    I --> K[Rule-based fairness analysis]
    J --> L[Analysis response]
    K --> L
    L --> M[Frontend displays findings and score]
```

### Typical User Flow

1. The user uploads a contract PDF through the Flutter interface.
2. The FastAPI backend receives the file and extracts its text.
3. OCR is used when the document contains scanned pages or images.
4. The extracted text is cleaned and divided into sentences or clauses.
5. The ML model classifies clauses into the six supported categories.
6. The analysis services prepare explanations and fairness-related findings.
7. The frontend presents the results to the user.

---

## Machine Learning Approach

The clause-classification component follows a traditional supervised-learning pipeline:

1. **Training data:** Labelled contract sentences grouped into the six clause categories.
2. **Text preprocessing:** Prepare and normalize text for feature extraction.
3. **Feature extraction:** Convert text into numerical features using TF-IDF.
4. **Classification:** Train a Logistic Regression model to predict the clause category.
5. **Inference:** Apply the trained pipeline to newly extracted contract sentences.

The model's predictions are intended to organize clauses for review. They should not be treated as definitive legal interpretations. Performance should be evaluated on a held-out test set that is separate from the training data.

---

## Technology Stack

| Layer | Tools / Technologies |
|---|---|
| Frontend | Flutter, Dart |
| Backend API | Python, FastAPI |
| PDF and OCR processing | PyTesseract, pdf2image, Poppler |
| Machine Learning | Scikit-learn, TF-IDF, Logistic Regression |
| LLM integration | Groq API with a supported Llama model |
| Database | SQLite, SQLAlchemy |
| Authentication | JWT, bcrypt / Passlib |
| Vehicle information | NHTSA VIN API |
| Frontend hosting | Firebase Hosting |
| Backend hosting | Render, Docker, Gunicorn |

> Model names and provider APIs can change over time. Configure a currently supported Groq model in the environment rather than relying on a retired model identifier.

---

## System Architecture

```mermaid
flowchart LR
    U[User] --> FE[Flutter Web Frontend]
    FE --> API[FastAPI Backend]
    API --> DOC[PDF and OCR Service]
    DOC --> ML[ML Clause Classifier]
    API --> LLM[LLM Service]
    API --> FAIR[Fairness Analysis Service]
    API --> VIN[VIN Lookup Service]
    API --> PRICE[Price Estimation Service]
    API --> DB[(SQLite Database)]
    ML --> API
    LLM --> API
    FAIR --> API
    VIN --> API
    PRICE --> API
    API --> FE
```

The frontend communicates with the backend through HTTP APIs. The backend coordinates document processing, model inference, contract analysis, and supporting services.

---

## Project Structure

The following is a **representative structure** based on the project's known modules. Adjust filenames and directories to match the current repository before treating this tree as an exact inventory.

```text
car-lease-ai-assistant/
│
├── backend/
│   ├── main.py                  # FastAPI application and routes
│   ├── llm_service.py           # LLM integration and explanations
│   ├── fairness.py              # Contract fairness analysis
│   ├── vin_service.py           # VIN lookup integration
│   ├── price_estimation.py      # Vehicle price estimation
│   ├── models.py                # Database models (if separated)
│   ├── database.py              # Database configuration (if separated)
│   └── ...
│
├── frontend/                    # Flutter application
│   ├── lib/
│   ├── web/
│   └── pubspec.yaml
│
├── models/                      # Saved ML model artifacts (if stored here)
├── data/                        # Training/evaluation data (do not commit private data)
├── .env.example                 # Example environment configuration
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites

Install the following before running the project:

- A Python version supported by the project's installed dependencies (use the version specified by the repository, if one is provided).
- Flutter SDK and Dart.
- Git.
- Tesseract OCR.
- Poppler utilities for `pdf2image`.
- A Groq API key for LLM-assisted features.

Check installations:

```bash
python --version
flutter --version
git --version
tesseract --version
```

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

### 2. Set Up the Backend

Create and activate a virtual environment from the repository root:

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the backend dependencies using the dependency file present in your repository. For example, when `backend/requirements.txt` exists:

```bash
pip install -r backend/requirements.txt
```

If the repository keeps `requirements.txt` at its root, use:

```bash
pip install -r requirements.txt
```

### 3. Configure OCR Dependencies

Install Tesseract OCR and Poppler for your operating system. Make sure the executables are available on your system `PATH`, or configure their locations in the application settings if the code expects explicit paths.

For Windows, verify that these commands work in a new terminal:

```powershell
tesseract --version
pdftoppm -v
```

### 4. Set Up the Flutter Frontend

```bash
cd frontend
flutter pub get
```

If your Flutter project is stored in a different directory, run the commands from the directory containing `pubspec.yaml`.

---

## Configuration

Create a local `.env` file for backend secrets and configuration. Do not commit this file to Git.

Example configuration:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_supported_model_name
JWT_SECRET_KEY=replace_with_a_long_random_secret
DATABASE_URL=sqlite:///./carlease.db
```

**Important:** These are suggested example variable names. Match them to the names actually read by the current backend code. Never put private API keys or production secrets in Flutter client code, screenshots, logs, or a public repository.

If the frontend calls a locally running backend, configure its API base URL using the mechanism already present in the Flutter project. For web builds, remember that `localhost` refers to the end user's machine, not your deployed backend.

---

## Running the Application

### Start the Backend

From the repository root, if the FastAPI application is exposed as `app` in `backend/main.py`, run:

```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

If your package layout or ASGI variable name differs, adjust the import path accordingly.

### Start the Flutter Frontend

Open another terminal:

```bash
cd frontend
flutter run -d chrome
```

The frontend must be configured to call the backend URL where FastAPI is running.

---

## API Documentation

FastAPI provides interactive API documentation when the backend is running, provided the documentation routes have not been disabled:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

Use the live Swagger page to confirm the actual endpoint paths, request fields, authentication requirements, and response schemas. Endpoint names are intentionally not hard-coded here because they should match the current backend implementation.

---

## Deployment

The project has been configured around the following deployment approach:

| Component | Deployment platform |
|---|---|
| Flutter Web frontend | Firebase Hosting |
| FastAPI backend | Render |
| Backend packaging | Docker |
| Production process | Gunicorn with an ASGI worker |
| Database | SQLite in the application setup |

### Build Flutter Web

From the Flutter project directory:

```bash
flutter build web --release
```

Deploy the generated `build/web` directory using the Firebase Hosting configuration in the repository.

### Backend Deployment Notes

Before deploying the backend:

- Configure all secrets in the hosting provider's environment settings.
- Confirm the production start command matches the actual ASGI application path.
- Ensure Tesseract and Poppler are installed in the container if OCR is required.
- Check file-upload limits, request timeouts, and memory usage for large PDFs.
- Confirm that the deployed frontend uses the public backend URL and that CORS allows the frontend origin.
- Review SQLite persistence requirements before relying on it for production data.

---

## Security and Privacy

Contract files can contain sensitive personal and financial information. A production deployment should:

- Use HTTPS for all client-server communication.
- Keep API keys and signing secrets on the backend.
- Validate file type, file size, and uploaded content before processing.
- Avoid logging full contract text, personal information, tokens, or secrets.
- Restrict access to uploaded files and delete temporary files when they are no longer needed.
- Apply authentication and authorization checks to protected endpoints.
- Define a clear retention and deletion policy for uploaded documents and extracted data.

---

## Limitations and Future Improvements

Potential areas for further development include:

- Expand and improve the labelled contract dataset across providers and contract formats.
- Evaluate clause classification with precision, recall, F1-score, and per-class confusion matrices.
- Add confidence scores and a manual-review path for uncertain predictions.
- Improve OCR quality for low-resolution, rotated, or complex-layout PDFs.
- Preserve page references and source snippets so users can trace each finding to the original contract.
- Make fairness-score factors and calculation logic transparent to users.
- Add stronger validation against current market data and regional differences.
- Add automated tests, model versioning, monitoring, and structured error reporting.
- Improve file retention, privacy controls, and production database persistence.

---

## Disclaimer

Car Lease AI Assistant is an educational and informational software project. Its output may be incomplete or inaccurate, and it does not constitute legal, tax, credit, or financial advice. Users should verify important findings against the original agreement and consult a qualified professional before making financial or legal decisions.

---

## License

No license is specified in this README. Add a `LICENSE` file before distributing or accepting external contributions, and ensure that the license matches the project's dependencies and data-use permissions.
