# GrowthOS AI

### Intelligence. Automation. Growth.

An Agentic AI-Powered Business Growth and Marketing Automation Platform.

Developed for SVC Buildathon 2026 — Problem Statement 02.

## Key Features

- Intelligent lead scoring and customer segmentation
- Opportunity Radar
- AI-powered customer follow-up generation
- Four-agent business growth engine
- Marketing campaign generation
- AI Business Copilot
- Interactive business analytics and charts
- Business calendar and activity scheduling
- Human-in-the-loop approval system
- PDF business reports
- Persistent business profile
- Responsive premium dashboard

## Technology Stack

- Python
- FastAPI
- Google Gemini API
- SQLite
- HTML, CSS and JavaScript
- ReportLab
- Uvicorn

## System Architecture

User Interface
    |
FastAPI Backend
    |
AI Agents and Business Logic
    |
Gemini API and SQLite Database

## Installation

Clone the repository:

    git clone https://github.com/johnsjoseph1718/GrowthOS-AI.git
    cd GrowthOS-AI

Create a virtual environment:

    python -m venv .venv

Activate on Windows:

    .venv\Scripts\activate

Install dependencies:

    pip install -r requirements.txt

Create a .env file using .env.example and configure
your own Gemini API key.

Start the application:

    python -m uvicorn main:app --reload

Open http://127.0.0.1:8000

## Responsible AI

- Lead scoring uses a weighted heuristic model.
- AI-generated recommendations require human review.
- Approving a draft does not automatically send messages.
- Demo customer data is synthetic.
- API credentials are excluded from version control.

## Current Limitations

- External marketing channels are not connected.
- Calendar activities are manually scheduled.
- Lead scores are not calibrated conversion probabilities.
- Production authentication is not implemented.

## Developer

Johns Joseph

## Version

V3.2 - Premium Buildathon Edition

## Live Application

Experience GrowthOS AI directly without installing any software.

**[Launch GrowthOS AI](https://growthos-ai-pchz.onrender.com/)**

Note: The application is hosted on Render's free tier.
The initial loading may take a little longer due to cold starts.
Use the built-in fictional demo dataset to explore the features.
