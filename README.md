🚀 Job Finder AI Agent
Automated AI-Powered Job Matching System (n8n + Groq + LinkedIn)












An end-to-end AI automation system that automatically searches LinkedIn jobs, analyzes them against your resume using LLMs, calculates a job match score, generates personalized cover letters, and notifies you via Telegram — all fully automated using n8n.

📌 Overview

This project solves a common problem:

Applying manually to dozens of jobs without knowing which ones truly match your profile.

This AI-powered workflow:

📄 Reads your resume (PDF)

🔍 Searches LinkedIn jobs automatically

🤖 Uses AI to calculate a job matching score

✍️ Generates a tailored cover letter

📊 Stores results in Google Sheets

📲 Sends high-match jobs to Telegram

🏗 System Architecture
Schedule Trigger (Daily)
        ↓
Download Resume (Google Drive)
        ↓
Extract PDF Text
        ↓
Generate LinkedIn Search URL
        ↓
Fetch Job Listings
        ↓
Extract Job Details
        ↓
AI Agent (Groq LLM)
        ↓
Score + Cover Letter (JSON Output)
        ↓
Store in Google Sheets
        ↓
Send Telegram Alert
🧠 AI Matching Engine

Powered by Groq (qwen/qwen3-32b)

The AI agent:

Compares resume with job description

Calculates compatibility score (0–100)

Generates 2+ paragraph professional cover letter

Returns strict JSON format:

{
  "score": 84,
  "coverLetter": "Custom cover letter..."
}
📊 Data Storage (Google Sheets)
🔹 Filter Sheet

Stores:

Keyword

Location

Experience Level

Remote Preference

Job Type

Easy Apply

🔹 Result Sheet

Stores:

Title

Company

Location

Description

Score

Cover Letter

Apply Link

Includes duplicate prevention using link as unique key.

📲 Telegram Notifications

If job score meets threshold:

Title: Software Engineer
Company: Emerson
Location: Pune
Score: 82
Apply Link: https://linkedin.com/jobs/view/xxxx
🛠 Tech Stack
Layer	Technology
Automation	n8n
AI Model	Groq (qwen3-32b)
Job Source	LinkedIn (HTML parsing)
Storage	Google Sheets
Resume Source	Google Drive
Notifications	Telegram Bot API
⚙️ Key Features

✅ Fully automated daily execution

✅ Dynamic LinkedIn URL generation

✅ AI job scoring

✅ AI cover letter generation

✅ Google Sheets tracking

✅ Duplicate detection

✅ Loop batching + delay to avoid rate limits

✅ Structured JSON parsing from LLM

✅ Resume-aware personalization

🔐 Required Credentials

Before running, configure in n8n:

Google Drive OAuth

Google Sheets OAuth

Groq API Key

Telegram Bot API

LinkedIn access (public scraping endpoint)

🚀 How To Run

Import Job Finder.json into n8n

Set up credentials

Adjust filters in Google Sheet

Activate workflow

Let automation run daily

📈 Future Improvements

Minimum score threshold (e.g., ≥70 only)

Email notifications

ATS keyword optimization

Multi-location search

Company blacklist

Auto-apply integration

Dashboard analytics

🎯 Use Case

Perfect for:

Freshers

Software Engineers

Job switchers

AI automation enthusiasts

Resume optimization workflows
