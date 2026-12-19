# EduAssist AI: AI Student Helpdesk Chatbot

An AI-powered student helpdesk chatbot built on **Botpress**. It gives students instant guidance on exam preparation, assignments, coding skills, study resources and time management.

**SDG:** SDG 4, Quality Education

**Live chatbot:** https://vdk-viber-runtime-prod.bot.botpress.host/edge/?botId=ce1a780d-3139-4870-87a5-4a3cb57bb85c

## Problem

Students often lack quick, reliable academic guidance outside class hours. Mentors are limited, and study material is scattered across many sources.

## Solution

EduAssist AI answers student questions 24/7 using a curated knowledge base. It stays within student-help topics and politely declines unrelated questions.

## Features

- Conversational student helpdesk
- Answers based on a curated knowledge base (FAQs)
- Structured replies with clear steps
- Study resource and time-management recommendations
- Scope control for off-topic questions
- Branded webchat (name, avatar, dark theme, rounded design)
- Shareable chat link and embeddable chat bubble
- Voice input option in the chat interface

## Tech Stack

| Component | Technology |
|---|---|
| Chatbot platform | Botpress |
| Generative AI / NLP | LLM through the Botpress AI agent |
| Knowledge | Botpress Knowledge Base (FAQs) |
| Interface | Botpress Webchat |
| Source control | GitHub |

## Repository Structure

```
EduAssist-AI/
├── README.md
├── instructions.txt                  # Agent instructions and greeting
├── index.html                        # Demo page with the embedded chat bubble
├── knowledge-base/
│   └── faqs.md                       # FAQs uploaded to the Botpress knowledge base
└── EduAssist-AI-Screenshots.pdf      # Project screenshots
```

## How to Set Up

1. Create a free account at [botpress.com](https://botpress.com) and create a new AI agent.
2. Open **Knowledge > FAQs** and add the questions and answers from `knowledge-base/faqs.md`.
3. Open the agent instructions and paste the contents of `instructions.txt`.
4. Go to **Channels > Webchat > Appearance** and set the display name to "EduAssist AI".
5. Click **Publish**.
6. Go to **Channels > Webchat > Share** and copy the Bubble embed code, or use the chat link.
7. To test the embed, open `index.html` in your browser.

## Future Scope

- More subjects, syllabus content and past question papers
- Multiple languages
- Mobile app, WhatsApp and Telegram integration
- Personalised study plans and progress tracking
- Quizzes with instant feedback
- Admin dashboard with analytics on frequent questions

## Author

Anushka Ratan Dupte, Rajarambapu Institute of Technology, Sangli
