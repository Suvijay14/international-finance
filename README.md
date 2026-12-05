<div align="center">

# IF Study

**Pass International Finance.**

An exam-prep site I built for my classmates in SKEMA Business School's International Finance course:
topic modules, a trap trainer, a timed mock exam, a grade calculator, a live doubt board, and an AI
tutor that answers from the actual course slides.

[![Live site](https://img.shields.io/badge/Live_site-international--finance.vercel.app-0B1220?style=for-the-badge&logo=vercel)](https://international-finance.vercel.app)

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase_Realtime-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel_Functions-000?style=flat-square&logo=vercel)

<img src="docs/screenshot.jpg" alt="IF Study home page" width="900">

</div>

## What's inside

| Feature | What it does |
|---|---|
| **Topic modules IF1–IF9** | One topic at a time in a focused full-screen view, plus a "How to Study" guide |
| **Story Mode** | 72 short stories that each open with a real-world hook ("Toyota went up 12% but the investor lost money"), then the concept, a worked example and a check question |
| **Trap Trainer** | Multiple-choice questions on the mistakes people actually make, with exam-style negative marking (+1 / 0 / −0.25) |
| **Mock Exam** | Timed: 8 MCQ, 7 problems and 10 open questions, out of 30 |
| **Grade calculator** | Midterm (40%), online course (10%) and final (50%): shows what you need on the final |
| **Doubt Board** | Classmates post questions and insights, updating live for everyone |
| **Ask your tutor** | A chatbot that answers from the course material, not from general knowledge |
| **Formula sheet** and **exam countdown** | Everything for the last week in one place |
| **3 languages** | English, French and Norwegian |

## How the AI tutor works

It's a small retrieval setup (RAG), with no vector database:

1. The course slides and PDF were turned into a keyword index (`data/keyword_index.json`).
2. A question goes to a Vercel function (`api/chat.js`), which finds the most relevant slides by keyword.
3. Those slides are sent to a Groq-hosted LLM as context, so answers stay grounded in what the course taught.

The Doubt Board uses a Supabase `doubts` table with row-level security, and a Realtime
subscription pushes new posts to everyone at once.

## Project structure

```
index.html, style.css     Single-page app shell and styling
script.js                 Modules, trap trainer, mock exam, grades, i18n
STORY_MODE.js             Story Mode content and logic
chatbot.js                Tutor chat UI
api/chat.js               Serverless RAG endpoint (Groq)
supabase.js               Doubt Board: insert, list, realtime
data/keyword_index.json   Keyword index built from the course slides
MASTER_REFERENCE.md       Course reference notes
NUMERICAL_APPENDIX.md     Worked numerical examples
```

## Run it locally

```bash
npm i -g vercel
vercel dev            # serves the static site and api/chat.js together
```

Set `GROQ_API_KEY` for the tutor. For the Doubt Board, create the `doubts` table using the SQL
at the top of `supabase.js`, then add your Supabase URL and anon key there.

## Built by

**Suvijay Mahendru**, for the SKEMA International Finance class. [More projects →](https://github.com/Suvijay14)
