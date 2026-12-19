# Nabeegh Khan

I like building machine learning systems that start from a real user problem, and I want every output to be something I can trace back to its source.

MEng in Electrical and Computer Engineering, University of Toronto. Open to part-time roles from January 2027, and full-time ML, AI, software and full-stack roles from May 3, 2027.

## Featured work

| Project | What it does | Architecture | Result |
| --- | --- | --- | --- |
| **cAIro**, my MEng project<br><br>*Private repository* | A conversational agent that tests students' understanding of C and C++ programs they wrote. Designed from over 380 papers. | Python backend with sandboxed runs, a job queue and PostgreSQL. Mobile-first React front end. | Over 10,000 tests, with Playwright end-to-end tests in CI. Deployed live for a January pilot. ASEE 2027 work-in-progress abstract accepted. |
| **AI-M**, University of Toronto<br>Research Software Engineer<br><br>*Private repository* | An LLM pipeline that extracts depression (PHQ-8), PTSD (PCL-C) and anxiety (GAD-7) evidence from clinical interview transcripts, built with one other researcher. | Every piece of evidence must be an exact quote, checked in code. | Precision 0.53 to 0.66 on 17 sessions against a psychiatrist-annotated key. Expected calibration error 0.24 to 0.05. A two-rater audit of one session found every listed item correct (22 of 22). Over 300 tests in required CI. |
| [**JurisEngine**](https://github.com/nabeegh-khan/jurisengine), built after being shortlisted for the Vector Institute FastLane Machine Learning Associate (MLA) program | Jurisdiction-aware retrieval for Canadian employment law, built in five days. | Code resolves the province and the law in force before retrieval. The LLM only phrases an answer a validator checks. | Met all four success metrics in CI; 100% jurisdiction precision over 27,918 served citations. |
| [**ContentCollab**](https://github.com/nabeegh-khan/contentcollab)<br>Team project, I led architecture and cloud | A cloud application for reviewing documents together (course project, completed December 2026; the cluster was shut down after grading). | Node.js and TypeScript API with Socket.IO, a BullMQ worker on Redis, PostgreSQL as a two-instance CloudNativePG cluster, Spaces storage and a DigitalOcean Function, on DigitalOcean Kubernetes. | I built the cluster, CI/CD with automatic rollback, autoscaling from two to five API pods, backup and restore, Prometheus and Grafana monitoring, the worker, the serverless function and four web client panels: 96 of 119 merged pull requests. Load tested at up to 250 requests a second. |
| [**FitnessCoach**](https://github.com/harunm1/FitnessCoach)<br>Team project, I built the AI coach and foundation | A training app with an AI workout coach (course project, completed December 2026). | Next.js 16 and TypeScript, Prisma over PostgreSQL (Neon), Better Auth with four access tiers, Stripe test-mode billing, Tailwind and shadcn/ui. | I built the schema, migrations and CI, and the coach: Groq and Gemini with failover, a plan verifier, guarded streamed chat and a replay evaluation in CI that passes 10 of 10. Also history, exports and CSV import: 117 of 152 merged pull requests. |
| **Engineering education research**, ISTEP, University of Toronto | Research assistant with Dr. Qin Liu, analysing engineering student survey data. | Survey analysis in Python and LLM-assisted qualitative coding. | Equivalence tests and false-discovery-rate correction on 2024 to 2026 survey data. Presented at the University of Toronto Engineering Research Conference in 2025 and 2026. |

## Stack

**Machine learning and LLMs:** Python, PyTorch, Hugging Face Transformers, PEFT and LoRA, scikit-learn, pandas, OpenAI, OpenRouter, Groq and Gemini APIs, RAG, ChromaDB, RAGAS, ONNX

**Data and MLOps:** Kafka, Spark, DuckDB, dbt, MLflow, FastAPI, Docker, Redis, BullMQ

**Web and cloud:** TypeScript, React, Next.js, Node.js, Express, Socket.IO, Tailwind and shadcn/ui, PostgreSQL, Prisma, Supabase, Neon, Better Auth, Stripe, Vercel, Kubernetes, Helm, Kustomize, Prometheus and Grafana, DigitalOcean

**Engineering practice:** Git, GitHub Actions, pytest, Jest, Playwright, pull-request review, Claude Code

## Earlier ML repos

[3gpp-rag](https://github.com/nabeegh-khan/3gpp-rag) · [real-time-anomaly-mlops](https://github.com/nabeegh-khan/real-time-anomaly-mlops) · [6g-lwm-beam-prediction](https://github.com/nabeegh-khan/6g-lwm-beam-prediction) · [Ontario-Electricity-Demand-Forecasting](https://github.com/nabeegh-khan/Ontario-Electricity-Demand-Forecasting) · [cadusd-cot-feature-engineering](https://github.com/nabeegh-khan/cadusd-cot-feature-engineering) · [canada-innovation-policy-analysis](https://github.com/nabeegh-khan/canada-innovation-policy-analysis)

## Background

Before graduate school I spent nearly six years in engineering.

## How I use AI

Each README says which parts AI wrote and which I designed and checked.

[Portfolio](https://nabeegh-khan.github.io) · [LinkedIn](https://www.linkedin.com/in/nabeeghkhan/) · nabeegh.as.khan@gmail.com · Cambridge, Ontario
