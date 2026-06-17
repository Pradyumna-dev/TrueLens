# 🔎 TrueLens – Multi-Agent AI Fact-Checking System

TrueLens is an AI-powered fake news detection and verification platform that uses multiple specialized AI agents to investigate the credibility of online news articles. By combining claim extraction, fact verification, image forensics, and language analysis, TrueLens generates an evidence-based credibility score and verdict.

---

## 🚀 Features

- 🕵️ Multi-Agent Investigation Pipeline
- 🌐 Web-Based Fact Verification
- 🖼️ Image Metadata & Forensics Analysis
- 📝 Language Manipulation Detection
- 📊 Credibility Scoring System
- ⚡ FastAPI Backend
- 🤖 LangGraph Agent Workflow
- 🔍 Real-Time Search Verification using Serper API

---

## 🏗️ How It Works

```text
Input Article / URL
        │
        ▼
Detective 1
(Claim Extraction)
        │
        ▼
Detective 2
(Fact Verification)
        │
        ▼
Detective 3
(Image Analysis)
        │
        ▼
Detective 4
(Language Analysis)
        │
        ▼
Detective 5
(Final Verdict)
        │
        ▼
Credibility Score + Verdict
```

## 🕵️ AI Detectives

### Detective 1 – Claim Extractor

- Extracts factual claims from articles
- Identifies statements that can be verified

### Detective 2 – Fact Verifier

- Searches the web for supporting evidence
- Validates extracted claims against trusted sources

### Detective 3 – Image Forensics Expert

- Scrapes article images
- Extracts EXIF metadata
- Detects suspicious image characteristics

### Detective 4 – Language Manipulation Analyst

- Detects emotional and misleading language
- Evaluates source credibility
- Identifies propaganda techniques

### Detective 5 – Verdict Generator

- Aggregates findings from all detectives
- Produces final credibility assessment
- Generates confidence score and explanation

---

## 🛠️ Tech Stack

### Backend

- Python
- FastAPI
- LangGraph
- LangChain
- Groq API

### Verification Tools

- Serper API
- Web Search
- Fact Validation

### Image Analysis

- EXIF Metadata Extraction
- Image Scraping
- Forensics Analysis

### Frontend

- React.js
- JavaScript
- Modern UI Components

---

## 📂 Project Structure

```text
TrueLens/
│
├── backend/
│   ├── main.py
│   ├── pipeline/
│   │   ├── graph.py
│   │   ├── state.py
│   │   └── agents/
│   │       ├── detective1.py
│   │       ├── detective2.py
│   │       ├── detective3.py
│   │       ├── detective4.py
│   │       └── detective5.py
│   │
│   └── tools/
│       ├── image_scraper.py
│       ├── exif_reader.py
│       └── serper_search.py
│
├── frontend/
│
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Pradyumna-dev/TrueLens.git
cd TrueLens
```

### Backend Setup

```bash
cd backend

python -m venv venv

venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create `.env`

```env
GROQ_API_KEY=your_groq_api_key
SERPER_API_KEY=your_serper_api_key
```

Run Backend

```bash
uvicorn main:app --reload
```

---

### Frontend Setup

```bash
cd frontend

npm install

npm start
```

---

## 📊 Scoring Criteria

| Category | Weight |
|-----------|----------|
| Fact Verification | 40% |
| Image Analysis | 30% |
| Language Analysis | 30% |

### Verdict Scale

| Score | Verdict |
|---------|----------|
| 70 - 100 | ✅ Real News |
| 50 - 69 | ⚠️ Misleading |
| 0 - 49 | ❌ Fake News |

---

## 🔮 Future Enhancements

- Reverse Image Search
- Social Media Fact Checking
- Browser Extension
- PDF Verification
- Source Trust Database
- Real-Time News Monitoring

---
## 📬 Contact

<p align="left">
  <a href="https://github.com/Pradyumna-dev">
    <img src="https://img.shields.io/badge/GitHub-Pradyumna--dev-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://leetcode.com/u/Pradyumna_95/">
    <img src="https://img.shields.io/badge/LeetCode-Pradyumna__95-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" />
  </a>
  <a href="mailto:saipradyumna730@gmail.com">
    <img src="https://img.shields.io/badge/Email-saipradyumna730%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

---

⭐ If you like this project, consider giving it a star!
