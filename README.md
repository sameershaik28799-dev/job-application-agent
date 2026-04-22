# job-application-agent
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
pip-wheel-metadata/
share/python-wheels/
*.egg-info/
.installed.cfg
*.egg
MANIFEST
.venv
env/
venv/
ENV/
env.bak/
venv.bak/
.env
.env.local

# Node
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.npm
package-lock.json

# IDE
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Database
*.db
*.sqlite
*.sqlite3

# Credentials
credentials.json
secrets.json
config/credentials.py
# 🚀 Job Application Agent

> **Automated job scraping, AI-powered resume customization, and mass job application tool**

[![GitHub License](https://img.shields.io/github/license/sameershaik28799-dev/job-application-agent)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue)](https://www.python.org/)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

## 📋 Overview

**Job Application Agent** is an intelligent automation tool that:

1. **Scrapes** job postings from major platforms (LinkedIn, Naukri, Foundit, 24*7, tech company sites)
2. **Customizes** your resume with AI to match each job description for maximum ATS score
3. **Auto-applies** to jobs across all platforms automatically
4. **Tracks** all applications and results in a dashboard

## ✨ Features

- ✅ Multi-platform job scraping (LinkedIn, Naukri, Foundit, 24*7, tech company career pages)
- ✅ Location & timeframe-based filtering
- ✅ AI-powered resume customization using OpenAI GPT-4
- ✅ ATS (Applicant Tracking System) score optimization
- ✅ Automated job application submission
- ✅ Application tracking dashboard
- ✅ Resume versioning and history
- ✅ Rate limiting & anti-bot protection
- ✅ Error handling and retry logic
- ✅ Docker containerization

## 🏗️ Project Structure

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- Node.js 16+ (for frontend)
- Docker & Docker Compose (optional)
- OpenAI API Key
- Playwright/Selenium (for browser automation)

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/sameershaik28799-dev/job-application-agent.git
cd job-application-agent

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r backend/requirements.txt

# Create .env file
cp .env.example .env
# Edit .env with your API keys and credentials

# Run backend server
python backend/api/app.py
cd frontend

# Install dependencies
npm install

# Start development server
npm start
# Build and start all services
docker-compose up --build

# Access:
# - Frontend: http://localhost:3000
# - Backend API: http://localhost:8000
# - API Docs: http://localhost:8000/docs
curl -X POST http://localhost:8000/api/resume/upload \
  -F "file=@your_resume.pdf" \
  -F "email=your@email.com" \
  -F "phone=1234567890"
curl -X POST http://localhost:8000/api/scrape-jobs \
  -H "Content-Type: application/json" \
  -d '{
    "locations": ["Bangalore", "Hyderabad"],
    "time_frame": "7d",
    "keywords": ["Python", "Machine Learning"]
  }'
curl -X POST http://localhost:8000/api/apply-jobs \
  -H "Content-Type: application/json" \
  -d '{
    "job_ids": [1, 2, 3, 4, 5],
    "auto_apply": true
  }'
curl http://localhost:8000/api/applications
# OpenAI
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxx

# LinkedIn (if using API)
LINKEDIN_API_KEY=xxxxxxxx
LINKEDIN_API_SECRET=xxxxxxxx

# Naukri
NAUKRI_USERNAME=your_email@gmail.com
NAUKRI_PASSWORD=your_password

# Database
DATABASE_URL=postgresql://user:password@localhost/job_agent_db

# Job Search
DEFAULT_LOCATION=Bangalore
DEFAULT_TIMEFRAME=7d

# Application Settings
AUTO_APPLY_ENABLED=true
MAX_APPLICATIONS_PER_DAY=10
REQUEST_DELAY_SECONDS=2

# Logging
LOG_LEVEL=INFO
# Clone your new repository
git clone https://github.com/sameershaik28799-dev/job-application-agent.git
cd job-application-agent

# Add all these files to your repo (create the directory structure)
# Then push to GitHub

git add .
git commit -m "Initial project setup with complete structure"
git push origin main

```python name=backend/requirements.txt
# Web Framework
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
pydantic-settings==2.1.0

# Web Scraping
selenium==4.15.2
playwright==1.40.0
beautifulsoup4==4.12.2
requests==2.31.0
lxml==4.9.3

# Database
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
alembic==1.13.0

# AI/ML
openai==1.3.9
langchain==0.1.0
langchain-openai==0.0.5
nltk==3.8.1

# Utilities
python-dotenv==1.0.0
python-dateutil==2.8.2
PyPDF2==3.0.1
pdf2image==1.16.3

# Async
aiohttp==3.9.1
asyncio==3.4.3

# Logging & Monitoring
loguru==0.7.2

# Testing
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0

# Code Quality
black==23.12.0
flake8==6.1.0
isort==5.13.2
{
  "name": "job-application-agent-frontend",
  "version": "1.0.0",
  "description": "Frontend for Job Application Agent",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "axios": "^1.6.2",
    "react-router-dom": "^6.20.0",
    "zustand": "^4.4.2",
    "@mui/material": "^5.14.0",
    "@mui/icons-material": "^5.14.0",
    "@emotion/react": "^11.11.0",
    "@emotion/styled": "^11.11.0",
    "recharts": "^2.10.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": ["react-app"]
  },
  "browserslist": {
    "production": [">0.2%", "not dead", "not op_mini all"],
    "development": ["last 1 chrome version", "last 1 firefox version"]
  }
}
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: job_agent_db
    environment:
      POSTGRES_USER: jobagent
      POSTGRES_PASSWORD: jobagent_secure_password
      POSTGRES_DB: job_agent_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - job_agent_network

  backend:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: job_agent_backend
    environment:
      DATABASE_URL: postgresql://jobagent:jobagent_secure_password@postgres:5432/job_agent_db
      OPENAI_API_KEY: ${OPENAI_API_KEY}
    ports:
      - "8000:8000"
    depends_on:
      - postgres
    volumes:
      - ./backend:/app/backend
    networks:
      - job_agent_network
    command: uvicorn backend.api.app:app --host 0.0.0.0 --port 8000 --reload

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: job_agent_frontend
    ports:
      - "3000:3000"
    environment:
      REACT_APP_API_URL: http://localhost:8000
    depends_on:
      - backend
    networks:
      - job_agent_network

networks:
  job_agent_network:
    driver: bridge

volumes:
  postgres_data:
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Install Playwright browsers
RUN playwright install

# Copy application code
COPY . .

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "backend.api.app:app", "--host", "0.0.0.0", "--port", "8000"]
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
import logging

# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Create FastAPI app
app = FastAPI(
    title="Job Application Agent API",
    description="Automated job scraping and application tool",
    version="1.0.0"
)

# Add CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/")
async def root():
    return {
        "message": "Job Application Agent API",
        "version": "1.0.0",
        "docs": "/docs"
    }

@app.get("/health")
async def health_check():
    return {"status": "healthy"}

# Include routers (to be implemented)
# from backend.api.routes import jobs, resume, applications
# app.include_router(jobs.router, prefix="/api/jobs", tags=["Jobs"])
# app.include_router(resume.router, prefix="/api/resume", tags=["Resume"])
# app.include_router(applications.router, prefix="/api/applications", tags=["Applications"])

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
# OpenAI Configuration
OPENAI_API_KEY=sk-your-api-key-here

# Database Configuration
DATABASE_URL=postgresql://jobagent:password@localhost:5432/job_agent_db

# Job Search Settings
DEFAULT_LOCATION=Bangalore
DEFAULT_TIMEFRAME=7d

# Application Settings
AUTO_APPLY_ENABLED=false
MAX_APPLICATIONS_PER_DAY=10
REQUEST_DELAY_SECONDS=2

# Logging
LOG_LEVEL=INFO

# Scraper Settings
NAUKRI_USERNAME=your-email@gmail.com
NAUKRI_PASSWORD=your-password

# LinkedIn (if available)
LINKEDIN_USERNAME=your-email@gmail.com
LINKEDIN_PASSWORD=your-password

# Frontend URL
FRONTEND_URL=http://localhost:3000
BACKEND_URL=http://localhost:8000
from pydantic_settings import BaseSettings
from typing import Optional

class Settings(BaseSettings):
    # API
    API_TITLE: str = "Job Application Agent"
    API_VERSION: str = "1.0.0"
    DEBUG: bool = True
    
    # Database
    DATABASE_URL: str = "postgresql://user:password@localhost/job_agent_db"
    
    # OpenAI
    OPENAI_API_KEY: str = ""
    OPENAI_MODEL: str = "gpt-4"
    
    # Job Search
    DEFAULT_LOCATION: str = "Bangalore"
    DEFAULT_TIMEFRAME: str = "7d"
    
    # Application Settings
    AUTO_APPLY_ENABLED: bool = False
    MAX_APPLICATIONS_PER_DAY: int = 10
    REQUEST_DELAY_SECONDS: int = 2
    
    # Scraper Credentials
    NAUKRI_USERNAME: Optional[str] = None
    NAUKRI_PASSWORD: Optional[str] = None
    
    # Logging
    LOG_LEVEL: str = "INFO"
    
    # Frontend/Backend
    FRONTEND_URL: str = "http://localhost:3000"
    BACKEND_URL: str = "http://localhost:8000"
    
    class Config:
        env_file = ".env"
        case_sensitive = True

settings = Settings()
from .base_scraper import BaseScraper
from .naukri_scraper import NaukriScraper

__all__ = ["BaseScraper", "NaukriScraper"]
from abc import ABC, abstractmethod
from datetime import datetime
from typing import List, Dict
import logging

logger = logging.getLogger(__name__)

class BaseScraper(ABC):
    """Abstract base class for all job scrapers"""
    
    def __init__(self, location: str, time_frame: str = "7d"):
# OpenAI
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxx

# LinkedIn (if using API)
LINKEDIN_API_KEY=xxxxxxxx
LINKEDIN_API_SECRET=xxxxxxxx

# Naukri
NAUKRI_USERNAME=your_email@gmail.com
NAUKRI_PASSWORD=your_password

# Database
DATABASE_URL=postgresql://user:password@localhost/job_agent_db

# Job Search
DEFAULT_LOCATION=Bangalore
DEFAULT_TIMEFRAME=7d

# Application Settings
AUTO_APPLY_ENABLED=true
MAX_APPLICATIONS_PER_DAY=10
REQUEST_DELAY_SECONDS=2

# Logging
LOG_LEVEL=INFO
        self.location = location
        self.time_frame = time_frame
        self.jobs = []
    
    @abstractmethod
    def scrape(self) -> List[Dict]:
        """Scrape jobs and return list of job dictionaries"""
        pass
    
    def normalize_job_data(self, job: Dict) -> Dict:
        """Standardize job data across all scrapers"""
        return {
            "title": job.get("title", ""),
            "company": job.get("company", ""),
            "location": job.get("location", ""),
            "description": job.get("description", ""),
            "requirements": job.get("requirements", []),
            "salary": job.get("salary", ""),
            "job_url": job.get("url", ""),
            "posted_date": job.get("posted_date", ""),
            "source": self.__class__.__name__,
            "scraped_at": datetime.now().isoformat()
        }
