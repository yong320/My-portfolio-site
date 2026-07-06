# My Portfolio Site

This is a personal portfolio website project showcasing AI and robotics engineering work, project experience, technical skills, and contact information.

## Current Status

- ✅ Completed: avatar addition
- ✅ Completed: Japanese version added
- ⬜ In progress: AI chat bot application using RAG technology
- ⬜ In progress: import resume file and enable PDF download

## Technology Stack

- Frontend: HTML, CSS, and vanilla JavaScript
- Static site hosting: GitHub Pages / Vercel (static frontend)
- Backend: planned AI bot service using RAG (Retrieval-Augmented Generation)
- AI / NLP: large language models with contextual retrieval for portfolio QA
- Resume delivery: PDF download endpoint or static asset serving

## Deployment

The frontend can be deployed as a static site, and the backend AI bot service is intended to run on Vercel with serverless functions.

- Static files: `index.html`, `ja.html`, and supporting assets
- Backend API: Vercel serverless function for RAG query handling and model responses
- Resume download: hosted as a static PDF asset or served through a Vercel endpoint

## Run Locally

In the project root, run:

```bash
python3 -m http.server 8000
```

Then open:

```
http://127.0.0.1:8000
```
