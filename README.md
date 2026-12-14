# Sabbella Bhagya Sai Anil Reddy

**Software Engineer | Python · GenAI · RAG · FastAPI**

I’m a software engineer with 3+ years of experience across enterprise data engineering, production support and internal automation at Accenture. Alongside my professional work, I build Python applications and AI systems — including document automation, retrieval-augmented generation (RAG), LLM integrations and API tooling. I focus on practical engineering, clear system boundaries and validating real behaviour.

- 💼 **Experience:** Accenture Analyst — Internal Tooling & Automation (Mar 2025–Present); earlier Associate Software Engineer on a banking data-engineering project
- 🧠 **Focus:** AI engineering, GenAI applications, RAG, document workflows, FastAPI and MCP
- 🛠️ **Internal tooling:** Built a Flask SQL Validator that reduced manual SQL review/query-verification effort by 30–40%
- 📍 **Location:** Hyderabad, India
- 🌐 **Portfolio:** [anilreddysbs.vercel.app](https://anilreddysbs.vercel.app)
- 💬 **LinkedIn:** [anil-reddy-sabbella9](https://www.linkedin.com/in/anil-reddy-sabbella9/)

## Featured projects

### [DocuPilot — AI-Assisted Document Editing](https://github.com/anilreddysbs/DocuPilot)

A mobile-first document workspace where users upload a DOCX or searchable PDF, describe edits in natural language, review a structured AI-generated plan, approve changes, preview revisions and export the result.

**Live demo:** [docupilot-exf2.onrender.com](https://docupilot-exf2.onrender.com) · [Source code](https://github.com/anilreddysbs/DocuPilot)

- React + TypeScript PWA backed by a FastAPI application.
- Gemini produces structured edit plans; Pydantic validation and deterministic Python operations control document changes.
- DOCX editing, searchable-PDF operations, format conversion, revision history, preview, restore and export.
- Modular reader, planner, editor, formatter, QA and exporter agents/services.
- Browser-side IndexedDB persistence, automated backend/frontend tests and GitHub Actions CI.

**Stack:** Python, FastAPI, React, TypeScript, Gemini, Pydantic, python-docx, PyMuPDF, LibreOffice, Docker.

**Status:** Deployed on Render. Open the [live DocuPilot app](https://docupilot-exf2.onrender.com) to try it.

### [LLM Gateway — Unified API for Multiple LLM Providers](https://github.com/anilreddysbs/LLM_Gateway)

An OpenAI-compatible FastAPI gateway routing requests across Gemini and OpenAI-compatible providers through model aliases, with Server-Sent Events streaming.

- Redis-backed rate limiting, exact-match caching and lock-based cache-stampede protection.
- Per-key monthly budgets, retry/backoff, circuit breaking and provider fallback before the first streamed chunk.
- Token/cost tracking, PostgreSQL usage logging, admin analytics and Prometheus metrics.
- Custom load-test results documented in the repository.

**Stack:** Python, FastAPI, Redis, PostgreSQL, Docker, Prometheus.

### [DocuTrace — Multi-PDF RAG Assistant](https://github.com/anilreddysbs/DocuTrace-)

A RAG application that answers questions over multiple PDFs while keeping retrieved evidence traceable to its source document and page.

- Page-aware extraction, recursive chunking and 384-dimensional MiniLM embeddings.
- Hybrid retrieval combining dense search and BM25 with reciprocal rank fusion.
- Persistent ChromaDB storage, evidence references and retrieval evaluation using Precision@K, Recall@K and MRR.

**Stack:** Python, Streamlit, PyMuPDF, Sentence Transformers, ChromaDB, Gemini.

### [Stonebranch MCP Server — VS Code Scheduling Workflow](https://github.com/anilreddysbs)

Built the original local Model Context Protocol server prototype connecting Stonebranch scheduling workflows with VS Code. Also contributed to the VSIX integration; the VSIX packaging was a collaborative effort.

## Professional experience

**Accenture — Analyst | Internal Tooling & Automation**  
*March 2025 – Present · Hyderabad, India*

- Built an internal Flask-based SQL Validator to automate rule-based SQL checks and reduce manual review/query-verification effort by 30–40%.
- Developed the original MCP server prototype for connecting Stonebranch scheduling workflows to VS Code and contributed to the VSIX integration.
- Work with project teams on internal tooling, production support and data/query investigation.

**Accenture — Associate Software Engineer | Data Engineering (Banking Project)**  
*July 2023 – February 2025 · Hyderabad, India*

- Worked across banking data workflows using Hadoop and Hive.
- Supported production operations, investigated data issues and performed SQL/Hive-based validation.
- Progressed from Associate Software Engineer to Analyst in March 2025.

## Technical areas

| Area | Technologies and concepts |
| --- | --- |
| **AI / GenAI** | Gemini API, prompt design, RAG ingestion, chunking, embeddings, hybrid retrieval, MCP |
| **Python / APIs** | Python, FastAPI, Flask, Django, Django REST Framework, REST APIs |
| **Data** | SQL, Hive, Hadoop, PostgreSQL, MySQL, SQLite |
| **Project tooling** | Git, Docker, pytest, Vitest, Linux basics, Postman |
| **Frontend** | React, TypeScript, HTML, CSS |

## Education & certification

- **B.Tech, Computer Science and Engineering** — Lakireddy Bali Reddy College of Engineering · CGPA: 8.93 / 10
- **Claude Certified Associate — Foundations**, Anthropic · Issued November 2026 · Valid until November 2027

## Connect

- **Portfolio:** [anilreddysbs.vercel.app](https://anilreddysbs.vercel.app)
- **Email:** [anilreddysbs@gmail.com](mailto:anilreddysbs@gmail.com)
- **LinkedIn:** [linkedin.com/in/anil-reddy-sabbella9](https://www.linkedin.com/in/anil-reddy-sabbella9/)
- **GitHub:** [github.com/anilreddysbs](https://github.com/anilreddysbs)
