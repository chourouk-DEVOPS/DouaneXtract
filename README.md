# 🛃 DouaneXtract

> **Tunisian Customs Document Intelligence Platform**  
> Transforming thousands of scanned PDFs into an instantly searchable, secure knowledge base.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Deployed-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Production-success?style=flat-square)

---

## 🎯 The Problem

A customs officer at the **Tunisian Customs Authority (Douane Tunisienne)** was spending entire days — sometimes multiple days — manually searching through thousands of scanned PDF documents to find a single tariff ruling or administrative notice.

**No search. No structure. No time.**

---

## 💡 The Solution

I designed and built **DouaneXtract** from scratch as a **solo freelance project** — handling everything from requirements gathering to production deployment.

A self-hosted, secure web platform that:
- Indexes **3,007+ scanned documents** across 3 categories
- Returns full-text search results in **under 1 second**
- Provides **role-based access control** so sensitive documents stay protected
- Runs entirely on a **private server** — no cloud dependency, no data leaks

---

## 📸 Screenshots

| Login | Dashboard | Search |
|-------|-----------|--------|
| ![Login](screenshots/Login_DouaneXtract.png) | ![Dashboard](screenshots/Acceuil_DouaXtract.png) | ![Search](screenshots/Recherche_DouaneXtract.png) |

---

## 📊 Impact

| Metric | Value |
|--------|-------|
| 📄 Documents indexed | **3,007** |
| ⚡ Search response time | **< 1 second** |
| 📁 Document categories | **3** (Avis Tarifaires, Secrétariat, Décisions OMD) |
| 🔐 Auth system | **JWT + Role-based (Admin / Reader)** |
| 🐳 Deployment | **Docker + Nginx, self-hosted** |

---

## 🗂️ Document Categories

| Category | Description | Count |
|----------|-------------|-------|
| 📋 Avis Tarifaires | Scanned tariff ruling PDFs | 338 |
| 📁 Secrétariat | Administrative correspondence & notices | 1,796 |
| 🌐 Décisions OMD | World Customs Organization decisions | 873 |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│                  Client Browser              │
└──────────────────┬──────────────────────────┘
                   │ HTTPS
┌──────────────────▼──────────────────────────┐
│               Nginx Reverse Proxy            │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Python Backend (Flask/FastAPI)        │
│  • JWT Authentication                         │
│  • Full-text PDF search engine                │
│  • OCR processor (ocr_processor.py)           │
│  • REST API                                   │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│              PostgreSQL Database              │
│  • Document metadata & index                  │
│  • User management                            │
└─────────────────────────────────────────────┘
         All containerized with Docker 🐳
```

---

## 🛠️ Tech Stack

### Backend
- **Python** — core application logic
- **OCR processing** — extracting text from scanned PDFs
- **JWT** — secure stateless authentication
- **PostgreSQL** — document metadata & full-text indexing

### Frontend
- **HTML / CSS / JavaScript** — responsive UI
- **Dark navy sidebar** — professional government-grade design
- **PDF viewer** — inline document preview
- **Advanced filters** — search by N° Avis, NDP, N° Tarifaire

### DevOps
- **Docker + Docker Compose** — containerized deployment
- **Nginx** — reverse proxy & static file serving
- **Batch scripts** — one-click start/stop/update (`LANCER_DOCKER.bat`, `ARRETER_DOCKER.bat`, `METTRE_A_JOUR.bat`)
- **Git workflow** — documented in `WORKFLOW_GIT.md`

---

## 🚀 Getting Started

### Prerequisites
- Docker Desktop installed
- Python 3.11+

### Run with Docker

```bash
# Clone the repo
git clone https://github.com/chourouk-DEVOPS/DouaneXtract.git
cd DouaneXtract

# Start the application
docker-compose up -d

# Access at http://localhost:5000
```

### Run locally (development)

```bash
# Install dependencies
pip install -r requirements.txt

# Start the app
python app.py
```

### Windows quick start
```bash
# Double-click or run:
LANCER_DOCKER.bat     # Start
ARRETER_DOCKER.bat    # Stop
METTRE_A_JOUR.bat     # Update
```

---

## 📁 Project Structure

```
DouaneXtract/
├── app.py                  # Main application entry point
├── auth.py                 # JWT authentication logic
├── database.py             # DB connection & queries
├── ocr_processor.py        # PDF text extraction engine
├── style.css               # Frontend styles
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container definition
├── docker-compose.yml      # Multi-container orchestration
├── LANCER_DOCKER.bat       # Windows: start containers
├── ARRETER_DOCKER.bat      # Windows: stop containers
├── METTRE_A_JOUR.bat       # Windows: pull & rebuild
├── WORKFLOW_GIT.md         # Git workflow documentation
├── data/                   # 📵 PDF storage (not in repo)
├── screenshots/            # App screenshots
│   ├── login.png
│   ├── dashboard.png
│   └── search.png
└── .gitignore
```

---

## 🔒 Security

- All documents stored on a **private self-hosted server**
- **JWT tokens** with expiration for session management
- **Role-based access**: Admins can add/edit/delete, Readers are read-only
- Sensitive data (`data/`, `.env`) excluded from version control

---

## 👩‍💻 About This Project

This project was **designed, developed, and deployed entirely by me** as a freelance mission.

**What I handled solo:**
- 🤝 Client interview & requirements analysis
- 🎨 UI/UX design
- 🐍 Backend development (Python, OCR, search engine)
- 🖥️ Frontend development
- 🐳 Docker containerization
- 🔧 Server configuration (Nginx)
- 🚀 Production deployment
- 📚 Documentation

> *"From a frustrated customs officer spending days searching PDFs, to finding any document in under a second."*

---

## 📬 Contact

**Chourouk** — Freelance Developer & DevOps Engineer

[![GitHub](https://img.shields.io/badge/GitHub-chourouk--DEVOPS-181717?style=flat-square&logo=github)](https://github.com/chourouk-DEVOPS)

---

*Built with ❤️ for the Tunisian Customs Authority*
