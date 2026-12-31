<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-dark.png" width="100%" alt="MIRAI Club Platform" />
</picture>

# MIRAI Club Platform

Web platform for MIRAI (Minds in Rise with AI), the student AI club at Université Mouloud Mammeri de Tizi-Ouzou (UMMTO).

Live: [mirai-club.vercel.app](https://mirai-club.vercel.app)

![MIRAI club platform](docs/hero.jpg)

## About

MIRAI is a UMMTO student club focused on machine learning and deep learning. This platform is the club's public home: it presents the club, its activities, and its events, and it includes an AI assistant that answers questions about the club.

I am a co-founder and vice president of the club, and I lead its brand and web work. I built this platform and co-engineered the assistant behind it.

## What is inside

- Multilingual public website for the club, built with React 19, Vite, Tailwind CSS, GSAP, and Framer Motion
- Django REST API backend, split into 8 Django apps, with PostgreSQL
- RAG assistant built with Python, Django, and Pinecone, with rate limiting and usage quotas
- Club visual identity designed alongside the platform

The club also runs ML and deep learning workshops and hackathons at UMMTO.

## Architecture

```mermaid
flowchart LR
    Visitor[Visitor] --> Web[React 19 frontend<br/>Vite, Tailwind, GSAP, Framer Motion]
    Web --> API[Django REST API<br/>8 Django apps]
    API --> DB[(PostgreSQL)]
    Web --> Assistant[RAG assistant<br/>Python and Django]
    Assistant --> Pinecone[(Pinecone vector index)]
```

## Tech stack

- **Frontend:** React 19, Vite, Tailwind CSS, GSAP, Framer Motion
- **Backend:** Django, Django REST Framework, PostgreSQL
- **AI:** Pinecone, retrieval-augmented generation (RAG), rate limiting and quotas on the assistant
- **Deployment:** Vercel (frontend)

## Author

Djillali Tareb, co-founder, vice president, and brand/web lead at MIRAI.

- Portfolio: [djillali-tareb.vercel.app](https://djillali-tareb.vercel.app)
- GitHub: [github.com/djulTrb](https://github.com/djulTrb)
- LinkedIn: [linkedin.com/in/djillali-tareb-b47040361](https://www.linkedin.com/in/djillali-tareb-b47040361/)
