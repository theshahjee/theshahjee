# Abdullah Mughees

AI and backend engineer in Multan, Pakistan. Full Stack and AI Engineer at [Neural Lines](https://neurallines.com/).

[Portfolio](https://abdullah-mughees.vercel.app) · [LinkedIn](https://www.linkedin.com/in/abdullahmughees/) · [Medium](https://medium.com/@abdullah5mughees) · [Hugging Face](https://huggingface.co/theshahjee) · [Email](mailto:abdullah5mughees@gmail.com)

I build retrieval systems, voice agents, and pipelines that pull structure out of messy documents. I work mostly in Python, FastAPI, Django, LangChain and LangGraph, PostgreSQL, Docker and AWS.

## What I'm working on

I'm the lead engineer on a question answering platform over classical Arabic texts. People use it in Arabic, English and Urdu, and around 4,000 people use it. The corpus is about 7.5 million pages, stored as 9.3 million vectors.

A small model sits in front of the main one. It decides whether a question needs retrieval and rewrites the query. When retrieval is weak, it asks a clarifying question or declines to answer. English questions used to retrieve badly because the embedding model only handles Arabic, so I translate the query before embedding. On a small test of six query pairs, the overlap between English and Arabic results went from 0.15 to 0.83.

I'm also leading the AI voice receptionist offering at Neural Lines.

## Earlier work

**Sonoria**, a voice agent product. It started on OpenAI's Realtime API and moved to our own pipeline on CUDA: a voice activity model, speech to text, an LLM, and text to speech. Moving routing decisions to a much smaller model cut response time from about 600 to 700ms to about 180ms, at roughly $0.06 a minute. It didn't reach production.

**Pace and AI Course Factory**, at IR Studios. Pace reviews dissertations against rubrics, and Course Factory turns source material into structured courses.

**MX Hub**, at VerticalSols. A B2B wholesale platform on Django and PostgreSQL with Stripe payments, deployed on AWS.

## Public repos

- [cinemind](https://github.com/theshahjee/cinemind): a self-hosted movie and TV recommender with pgvector, tests, CI and Docker.
- [outbound-call-agent](https://github.com/theshahjee/outbound-call-agent): a FastAPI and Celery backend that places AI voice calls over Twilio or Vapi.
- [nawa-speaking-studio](https://github.com/theshahjee/nawa-speaking-studio): a local-first speaking studio for Urdu and English.
- [world-rps-bracket](https://github.com/theshahjee/world-rps-bracket): everyone on Earth in one rock paper scissors bracket.

Most of my production work is client code in private repos. I'm happy to walk through it on a call.

## Experience

- Neural Lines, Full Stack and AI Engineer, Sep 2025 to present
- Pseudobytes, co-founder and AI Solutions Architect (part time), Nov 2024 to Dec 2025
- IR Studios FFZ LLC, Dubai, Full Stack Developer, Sep 2024 to Jul 2025
- VerticalSols, Multan, Software Engineer, Jul 2023 to Aug 2024
- FAST NUCES, BS Computer Science, Aug 2019 to Jul 2023

I'm open to freelance builds and collaborations. The best way to reach me is [email](mailto:abdullah5mughees@gmail.com).
