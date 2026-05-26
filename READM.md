# AI Resume Screening System

An AI-powered Resume Screening & Candidate Ranking System built using **FastAPI**, **React.js**, **SQLite**, and **Machine Learning (TF-IDF + Cosine Similarity)**.

The system allows recruiters to:
- Create jobs
- Upload resumes
- Automatically rank candidates
- View candidate scores
- Manage hiring workflow through a modern dashboard

---

# 🚀 Features

## ✅ Job Management
- Create new job postings
- View all jobs in table format
- Pagination support
- Job dashboard for each position

## ✅ Resume Upload System
- Drag & Drop upload
- Multiple file upload
- PDF/DOCX validation
- Resume storage linked to jobs

## ✅ AI Resume Ranking
- TF-IDF Vectorization
- Cosine Similarity matching
- Automatic candidate ranking
- Score percentage calculation

## ✅ Recruiter Dashboard
- Job description sidebar
- Candidate ranking view
- Upload dashboard
- Modern ATS-style UI

---

# 🧠 How Ranking Works

The system uses:
- Scikit-learn
- TF-IDF
- Cosine Similarity

### Workflow:
1. Job description is converted into a TF-IDF vector
2. Resumes are converted into vectors
3. Cosine similarity is calculated
4. Resumes are ranked based on similarity score

---

# 🏗️ Tech Stack

## Frontend
- React
- React Router
- Axios
- CSS3

## Backend
- FastAPI
- SQLite
- SQLAlchemy
- Pydantic

## AI / ML
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity

---

# 📂 Project Structure

```bash
project/
│
├── backend/
│   ├── app/
│   │   ├── routes/
│   │   │   ├── jobs.py
│   │   │   ├── ranking.py
│   │   │   └── resume.py
│   │   │
│   │   ├── services/
│   │   │   ├── matcher.py
│   │   │   └── vectorizer.py
│   │   │
│   │   ├── models.py
│   │   ├── database.py
│   │   └── main.py
│   │
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── styles/
│   │   ├── components/
│   │   └── api.js
│   │
│   └── package.json
│
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```bash
git clone <repo-url>
cd project
```

---

## 2️⃣ Backend Setup

```bash
cd backend

python -m venv venv

# Linux/Mac
source venv/bin/activate

# Windows
venv\Scripts\activate

pip install -r requirements.txt
```

### Run Backend

```bash
uvicorn app.main:app --reload
```

Backend runs on:

```bash
http://localhost:8000
```

---

## 3️⃣ Frontend Setup

```bash
cd frontend

npm install
```

### Run Frontend

```bash
npm run dev
```

Frontend runs on:

```bash
http://localhost:5173
```

---

# 📊 API Endpoints

## Job APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/job/create` | Create job |
| GET | `/job/` | Get all jobs |
| GET | `/job/{id}` | Get job by ID |

---

## Resume APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/resume/upload` | Upload resumes |

---

## Ranking APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/ranking/{job_id}` | Rank candidates |

---

# 🎯 Candidate Ranking Formula

Cosine Similarity = (A · B) / (||A|| ||B||)

Where:
- A = Job Description Vector
- B = Resume Vector

Higher similarity score = better candidate match.

---

# 🔥 Future Improvements

- BERT/Sentence Transformer embeddings
- Semantic resume matching
- Skill extraction
- AI-generated recruiter feedback
- Resume parsing pipeline
- Authentication & role-based access
- Cloud deployment
- Docker support

---

# 👨‍💻 Author

Built with ❤️ using FastAPI, React, and Scikit-learn.
