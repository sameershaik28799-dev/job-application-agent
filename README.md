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
