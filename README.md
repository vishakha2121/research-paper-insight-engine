# Research Paper Insight Engine

An AI-powered research paper analysis platform that helps researchers, students, and academic professionals upload, explore, analyze, and understand research papers using Machine Learning, Natural Language Processing (NLP), and Generative AI.

The platform combines traditional machine learning techniques with Google's Gemini AI to provide intelligent research insights, automated paper analysis, predictions, conversational assistance, and interactive analytics through a modern web interface.

---

## Table of Contents

1. [Project Overview](#-project-overview)
2. [Key Features](#-key-features)
3. [Project Objectives](#-project-objectives)
4. [Technology Stack](#-technology-stack)
5. [System Architecture](#-system-architecture)
6. [Project Structure](#-project-structure)
7. [Machine Learning Pipeline](#-machine-learning-pipeline)
8. [Installation and Setup](#-installation-and-setup)
9. [Environment Configuration](#-environment-configuration)
10. [Running the Application](#-running-the-application)
11. [API Documentation](#-api-documentation)
12. [Database and Migrations](#-database-and-migrations)
13. [Testing](#-testing)
14. [Docker Support](#-docker-support)
15. [Security Considerations](#-security-considerations)
16. [Future Enhancements](#-future-enhancements)
17. [Contributing](#-contributing)
18. [License](#-license)

---

## 1. Project Overview

Research Paper Insight Engine is a full-stack AI/ML application designed to simplify the research paper analysis process.

Reading and understanding large volumes of academic research papers can be time-consuming. Researchers often need to manually extract important information, understand technical concepts, identify research patterns, and compare findings across multiple papers.

This project aims to simplify that process by integrating:

- Machine Learning for intelligent predictions.
- Natural Language Processing for text preprocessing and feature extraction.
- TF-IDF vectorization for converting textual information into numerical representations.
- Generative AI using Google Gemini for conversational research assistance.
- PDF processing for extracting content from research documents.
- Interactive analytics for understanding research insights.
- A modern React-based dashboard for managing research papers.

The application provides a centralized environment where users can upload research documents, manage papers, explore analytical insights, interact with an AI assistant, and access ML-based predictions.

## 2. Key Features

### 2.1 Research Paper Management

- Upload research papers.
- Support PDF-based document processing.
- Extract text from uploaded documents.
- Manage research paper information.
- View individual paper details.
- Maintain research paper history.

### 2.2 AI-Powered Research Assistant

The application integrates Google's Gemini API to provide an AI-powered conversational experience.

Capabilities include:

- Ask questions about research topics.
- Understand complex research concepts.
- Generate research-related explanations.
- Assist with understanding academic content.
- Provide contextual conversational responses.

### 2.3 Machine Learning-Based Prediction

The application includes a machine learning pipeline for text-based prediction.

Implemented components include:

- Text preprocessing.
- Feature extraction.
- TF-IDF vectorization.
- Classification model training.
- Model evaluation.
- Prediction generation.
- Confidence-related prediction information.

Pretrained model artifacts are stored in the backend ML models directory.

### 2.4 Interactive Analytics Dashboard

The analytics module provides visual representations of application data.

Features include:

- Statistical summary cards.
- Bar charts.
- Line charts.
- Pie charts.
- Prediction-related metrics.
- Research activity insights.

### 2.5 User-Friendly Interface

The frontend provides:

- Modern dashboard.
- Responsive layouts.
- Navigation sidebar.
- Research paper upload interface.
- Chat interface.
- Analytics dashboard.
- Prediction result cards.
- Application settings.
- Reusable UI components.
- Toast notifications and loading indicators.

### 2.6 Experiment Tracking

The backend includes ML experiment management components for organizing and evaluating machine learning experiments.

---

## 3. Project Objectives

The primary objectives are:

1. Automate important parts of research paper analysis.
2. Reduce the time required to understand academic documents.
3. Integrate traditional ML models with Generative AI.
4. Provide an intelligent conversational research assistant.
5. Generate useful insights from research-related textual data.
6. Present analytical information through interactive visualizations.
7. Build a scalable and modular full-stack AI application.

---

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| Frontend | React.js, Vite |
| Styling | CSS, Tailwind CSS |
| Backend | FastAPI |
| API Communication | REST API, Axios |
| Machine Learning | Scikit-learn |
| NLP | TF-IDF, Text Preprocessing |
| Generative AI | Google Gemini API |
| Document Processing | PDF Text Extraction |
| Database | SQLite / SQL-based database |
| ORM | SQLAlchemy (where configured) |
| Database Migration | Alembic |
| Data Processing | Pandas, NumPy |
| Data Visualization | Chart Components |
| Testing | Pytest |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |

---

## 5. System Architecture

The application follows a modular full-stack architecture.

```text
                 USER
                   |
                   v
       +------------------------+
       |     React Frontend     |
       |                        |
       | Dashboard              |
       | Paper Upload           |
       | AI Chat Assistant      |
       | Analytics              |
       | Predictions            |
       +------------------------+
                   |
                   v
       +------------------------+
       |     REST API Layer     |
       |       FastAPI          |
       +------------------------+
                   |
          +--------+--------+
          |        |        |
          v        v        v
      Paper     Gemini     ML
     Service   Service   Service
          |        |        |
          v        v        v
       Document  Gemini   Prediction
      Processing   API     Pipeline
          |                 |
          +--------+--------+
                   |
                   v
          +------------------+
          | Database Layer   |
          |                  |
          | Papers           |
          | Users            |
          | Predictions      |
          | Chat Messages    |
          +------------------+
```

### Architecture Components

**Frontend Layer**

Responsible for user interaction, document uploads, dashboard rendering, chat functionality, and analytics visualization.

**Backend Layer**

Handles API requests, business logic, document processing, ML operations, AI integration, and database communication.

**Machine Learning Layer**

Responsible for text preprocessing, feature extraction, model loading, training, evaluation, and prediction.

**Generative AI Layer**

Connects to Google's Gemini API to provide AI-generated responses.

**Database Layer**

Manages application data, including research papers, predictions, users, and chat messages.

---

## 6. Project Structure

```text
research-paper-insight-engine/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── backend/
│   │
│   ├── app/
│   │   ├── api/
│   │   │   ├── routes/
│   │   │   │   ├── analytics.py
│   │   │   │   ├── gemini.py
│   │   │   │   ├── health.py
│   │   │   │   ├── papers.py
│   │   │   │   └── predictions.py
│   │   │   │
│   │   │   ├── deps.py
│   │   │   └── v1_router.py
│   │   │
│   │   ├── core/
│   │   │   ├── constants.py
│   │   │   ├── exceptions.py
│   │   │   ├── logger.py
│   │   │   └── security.py
│   │   │
│   │   ├── ml/
│   │   │   ├── models/
│   │   │   ├── evaluate.py
│   │   │   ├── experiment_logger.py
│   │   │   ├── feature_extractor.py
│   │   │   ├── metrics.py
│   │   │   ├── model_loader.py
│   │   │   ├── predict.py
│   │   │   ├── preprocess.py
│   │   │   └── train.py
│   │   │
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── utils/
│   │   │
│   │   ├── config.py
│   │   ├── database.py
│   │   └── main.py
│   │
│   ├── alembic/
│   │   └── versions/
│   │
│   ├── data/
│   │   ├── raw/
│   │   └── processed/
│   │
│   ├── database/
│   ├── notebooks/
│   ├── scripts/
│   ├── tests/
│   ├── requirements.txt
│   └── pyproject.toml
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── styles/
│   │   └── utils/
│   │
│   ├── package.json
│   └── vite.config.js
│
├── docs/
│   ├── api_reference.md
│   ├── architecture.md
│   ├── ml_experiments.md
│   └── screenshots/
│
├── scripts/
│   ├── setup.sh
│   ├── start_backend.sh
│   ├── start_frontend.sh
│   └── start_both.sh
│
├── .env.example
├── .gitignore
├── docker-compose.yml
├── LICENSE
└── README.md
```

---

## 7. Machine Learning Pipeline

The machine learning module follows a structured workflow.

### Step 1: Data Collection

Research-related textual data is collected and stored in the backend data directory.

### Step 2: Data Preprocessing

Raw text undergoes preprocessing to prepare it for machine learning.

Typical operations include:

- Text cleaning.
- Removing unnecessary characters.
- Normalizing text.
- Handling missing values.
- Preparing textual features.

### Step 3: Feature Extraction

TF-IDF (Term Frequency-Inverse Document Frequency) is used to transform textual information into numerical feature vectors.

### Step 4: Model Training

The processed dataset is used to train the classification model.

### Step 5: Model Evaluation

The trained model is evaluated using the implemented evaluation and metrics modules.

### Step 6: Model Persistence

The trained model and TF-IDF vectorizer are stored as serialized model artifacts.

### Step 7: Prediction

The prediction module loads the trained artifacts and generates predictions for incoming textual inputs.

### ML Module Structure

```text
backend/app/ml/
│
├── models/
│   ├── classifier_v1.pkl
│   ├── tfidf_vectorizer_v1.pkl
│   └── model_metadata.json
│
├── preprocess.py
├── feature_extractor.py
├── train.py
├── evaluate.py
├── predict.py
├── model_loader.py
├── metrics.py
└── experiment_logger.py
```

---

 # Navigate to backend
cd backend

# Create virtual environment
python -m venv venv
venv\Scripts\activate  # On Windows

# Install dependencies
pip install -r requirements.txt

# Setup environment variables
# Create a .env file and add: GEMINI_API_KEY=your_key_here

# Run the FastAPI server
uvicorn app.main:app --reload


# Navigate to frontend (open a new terminal)
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev