# 🤖 AI Client Onboarding System

> Built by Neha Durgadmath

## What it does
A fully autonomous AI client onboarding pipeline that conducts natural language conversations with potential clients, analyses their business documents, generates solution recommendations, books validated consultations within business hours and sends confirmation emails automatically — all without human intervention.

## Features
- 💬 Natural language client intake conversation
- 📄 Automatic business document analysis
- 🤖 AI categorises client needs: Data Analytics, Cloud Migration, AI Automation, LLM Solution, Agentic AI
- 📅 Meeting scheduling with time validation (weekdays 9am–5pm only)
- ✉️ Automated confirmation email via AWS SES
- 📊 Full session logging to Excel

## Tech Stack
- R
- OpenAI API (gpt-4o-mini)
- AWS SES
- paws (AWS SDK for R)
- openxlsx

## What is Agentic AI?
Instead of just answering questions, this system takes actions autonomously — it decides when it has enough information, categorises the client's need, schedules a meeting and sends an email all by itself. That's what makes it "agentic."

## Real world application
Validated end-to-end with real client scenarios spanning banking, retail and government sectors. Demonstrates how AI can fully automate client intake workflows that traditionally require human involvement.
