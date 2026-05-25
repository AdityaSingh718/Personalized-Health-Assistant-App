# Personal Health Assistant & Wellbeing Coach

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688)
![Android](https://img.shields.io/badge/Android-Kotlin-3DDC84)

A Gen AI-driven wellbeing coach and health management platform that unifies scattered medical records, wearable integrations, and environmental conditions to provide actionable, personalized health guidance. 

People struggle to understand their overall health because their fitness data (apps/smartwatches) and medical records (PDFs/paper reports) are scattered across different platforms. This project bridges that gap by ingesting raw clinical data and real-time biometrics into an intelligent **Retrieval-Augmented Generation (RAG)** pipeline, enabling proactive health coaching for patients and structured, data-rich overviews for their doctors.

## ✨ Features

- **Intelligent Medical Record Ingestion:** Uses Tesseract OCR and OpenCV to digitize physical and PDF lab reports. A custom ingestion pipeline normalizes clinical data and maps variants of biomarkers.
- **RAG-Powered AI Health Coach:** Chat naturally with your health data. Uses **Google Gemini 2.5 Flash** combined with `BAAI/bge-base-en-v1.5` embeddings to retrieve historical context and answer complex health queries.
- **Unified Biometrics Integration:** Syncs with **Google Health Connect** to ingest discrete, real-time wearable data (heart rate, activity, sleep).
- **Environmental Context:** Factors in real-time localized environmental data via OpenWeatherMap APIs (e.g., Air Pollution, Weather) to modify insights safely.
- **Clinical Doctor Dashboard:** Enables physicians to monitor a patient roster efficiently, track critical alerts, view longitudinal lab trends, and generate AI-assisted clinical summaries rather than sifting through raw data.
- **Voice Interactions:** End-to-end voice pipeline allowing patients to speak with their wellbeing coach directly from the Android application.

## 🛠️ Tech Stack

**Backend & Data Processing:**
- **Framework:** Python / FastAPI
- **Database:** Supabase (PostgreSQL with `pgvector`), Supabase Storage
- **OCR Pipeline:** Tesseract OCR, openCV, `pdf2image`

**AI & ML Pipeline:**
- **LLM:** Google Gemini 2.5 Flash
- **Embeddings & Vector Search:** `sentence-transformers`, FAISS (development), pgvector (production)
- **Chunking:** Langchain Text Splitters

**Frontend & Mobile:**
- **Mobile Client:** Android / Kotlin (Gradle build system)
- **Web Dashboards:** HTML/JS/CSS (React ecosystems compatible via external tools)

## 🏗️ Project Structure

```text
.
├── src/
│   ├── android/           # Patient-facing Android application (Kotlin)
│   ├── backend/           # Core FastAPI application, RAG pipeline, and OCR extraction
│   │   ├── controllers/   # API logic
│   │   ├── extraction/    # OCR & Gemini integration pipeline
│   │   ├── models/        # Data schema definitions
│   │   └── routes/        # FastAPI endpoint configurations
│   ├── db/                # Supabase schema definitions and SQL migrations
│   ├── frontend/          # Doctor dashboard and administrative UI
│   ├── mock-data/         # Tooling and scripts for generating mock test profiles
│   ├── sample_reports/    # Test-suite clinical PDFs & lab reports
│   └── types/             # Shared typescript definitions for API contracts
├── docs/                  # System architecture, planning, and technical documentation
└── tests/                 # Comprehensive test cases and security checks
```

## 🚀 Getting Started

### Prerequisites
- **Python 3.10+**
- **Tesseract OCR** installed on your system (`apt-get install tesseract-ocr` or via Homebrew/Windows installer).
- A **Supabase** Project (URL and Anon/Service-Role Keys).
- **Gemini API Key** from Google AI Studio.

### Backend Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AdityaSingh718/Personalized-Health-Assistant-App
   cd health-wellbeing-coach/src/backend
   ```

2. **Set up a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables:**
   Create a `.env` file at the root of the project with your API keys:
   ```env
   SUPABASE_URL="your-supabase-project-url"
   SUPABASE_KEY="your-supabase-anon-key"
   GEMINI_API_KEY="your-google-gemini-key"
   OPENWEATHER_API_KEY="your-weather-api-key"
   ```

4. **Run the FastAPI server:**
   ```bash
   uvicorn main:app --reload --port 8000
   ```
   *The API documentation will be available at `http://localhost:8000/docs`.*

### Android Mobile App Setup

1. Open the `src/android` directory in **Android Studio**.
2. Sync Project with Gradle Files.
3. Update the `local.properties` file with backend API base URLs if necessary.
4. Build and run on an Emulator or physical Android device.

## 🧠 Technical Highlights & Challenges Overcome

- **Messy OCR Data:** Clinical reports come in radically different formats depending on the lab. We engineered a normalization pipeline that takes raw unstructured Tesseract strings and uses rigorous prompt engineering combined with Gemini's context window to extract highly structured JSON.
- **RAG on Time-Series Data:** Standard similarity search doesn't always work well for evolving health records. We designed a context builder that intelligently injects both top-K vector matches and longitudinal chronological facts to ensure the LLM has the full patient history.
- **Hybrid Vitals & Labs:** Built generic middleware that harmonizes sporadic events (yearly lab reports) with high-frequency telemetry (daily wearable data/Google Health Connect), allowing the inference engine to factor in how short-term exercise influences long-term cholesterol trends, entirely on-the-fly.

## 🔮 Future Improvements

- **Full Apple HealthKit Integration:** Expanding wearable compatibility beyond Google Health Connect.
- **Multi-modal Chat:** Allowing users to directly snap photos of a skin condition or plate of food to interface with the RAG pipeline.
- **Predictive Health Workflows:** Triggering preemptive push notifications using time-series anomaly detection before an acute medical event occurs.

---
