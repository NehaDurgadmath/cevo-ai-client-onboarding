# 🤖 Cevo AI Client Onboarding System

> Built by Neha Durgadmath — inspired by Cevo's Agentic AI Systems practice

## What it does
A fully autonomous AI client onboarding pipeline that conducts natural language conversations with potential clients, analyses their business documents, generates AWS-specific solution recommendations, books validated consultations within business hours, sends confirmation emails via AWS SES and logs everything to Excel automatically.

## Features
- 💬 Natural language client intake conversation
- 📄 Automatic business document analysis
- 🤖 AI categorises needs: DATA_ANALYTICS, CLOUD_MIGRATION, AI_AUTOMATION, LLM_SOLUTION, AGENTIC_AI
- 📅 Meeting scheduling with time validation (weekdays 9am–5pm only)
- ✉️ Automated confirmation email via AWS SES
- 📊 Full session logging to Excel

## Tech Stack
- R
- OpenAI API (gpt-4o-mini)
- AWS SES
- openxlsx

## Why I built this
After reading about Cevo's agentic AI systems practice, I wanted to understand what enterprise agentic AI actually looks like in practice. So I built a mini version of it — before applying for any roles.

## What is Agentic AI?
Instead of just answering questions, this system takes actions autonomously — it decides when it has enough information, categorises the client's need, schedules a meeting and sends an email all by itself. That's what makes it "agentic."
