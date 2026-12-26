# Hi! I'm Zahir Jacob

AI graduate of the **Tecnicatura Universitaria en Inteligencia Artificial**, Universidad Nacional de Rosario (UNR), Argentina (December 2026, diploma in process). I build deep learning, computer vision and NLP systems end to end, from data exploration and training to reproducible inference and deployment, and I ship production web apps with Django and PostgreSQL.

Relocating to **Copenhagen, Denmark** around April 2027 (EU citizen). Open to machine learning, computer vision and data roles.

[📄 Resume (PDF)](./Zahir_Jacob_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/zahir-jacob/) · [zahirjacob81@gmail.com](mailto:zahirjacob81@gmail.com)

## Experience

**Software Development Intern** · Estudio LESA, accounting firm with 200+ clients · Rosario, hybrid · Oct – Dec 2026
Professional internship of my degree. I gathered requirements with the partners, then designed, built and shipped an internal deadline and task management system that replaced a paid tool. It runs in production with 7 users and 172 clients.

- **Tax-deadline engine:** deterministic parsers for the national, provincial and municipal tax calendars (PDF and XLS), holidays per jurisdiction from a public API, and a daily scheduled job that creates each client's tasks from their tax profile.
- **Data migration:** spreadsheet import with preview and validation (tax ID check digit). I migrated 172 clients and more than 900 obligations from the previous system. PDF parsing of tax returns proposes period, amount and result for human confirmation.
- **Google Workspace integration over OAuth:** client emails with attachments from each partner's mailbox (Gmail API), a Google Drive folder linked to every client, and daily Drive backups with 30-day retention. Also role-based permissions, a full audit log and iCal feeds.
- **AI-assisted development:** I led Claude Code agent teams, with one unit of work per git branch and worktree, test-driven development and automated code review before each pull request. I wrote the specs, reviewed all 67 PRs and approved every merge to production.
- **Adoption:** I wrote the user manual and ran a training for the partners on using AI tools in their daily work.
- **Security with sensitive data:** tax credentials and secrets never pass through the AI, no client data in the repository, secrets in environment variables.

1,800+ automated tests · Python, Django 5.2, PostgreSQL 16, Docker, uv, pytest, Render · The code is private.

## Featured projects

**[multi-source-rag-assistant](https://github.com/ZahirJacob/multi-source-rag-assistant)** · NLP
A conversational assistant that answers questions over three heterogeneous sources — documents, tabular data and a knowledge graph — using hybrid retrieval (semantic + BM25 + cross-encoder re-ranking), a local LLM that writes JSON filters and Cypher queries, conversational memory and a ReAct agent with tools. Runs entirely on local models, and the adopted local-LLM intent classifier reached 0.96 macro F1 on the project test set.

**[face-recognition-api](https://github.com/ZahirJacob/face-recognition-api)** · Computer vision
Face detection (SCRFD), alignment and ArcFace embeddings behind an asynchronous FastAPI service with pgvector and Docker, built with a classmate. We calibrated the unknown-rejection threshold on validation so that at most 1% of unknown people get a name: on 150 unseen people it recognizes 99.7% of the registered ones and rejects 99.2% of the unknowns. We also trained a custom CNN from scratch as a baseline and analyzed the errors of both models.

**[dog-breed-recognition-api](https://github.com/ZahirJacob/dog-breed-recognition-api)** · Computer vision
Dog detection with YOLO11, breed classification among 70 breeds and similarity search with pgvector, built with a classmate. We compared transfer learning (frozen ResNet18) and full fine-tuning, both at 95.4% test accuracy, against 88.0% for our own CNN. On our own set of real-world photos the frozen network, the one the app uses, drops to 62% (44% for the fine-tuned one), and cropping the dog with YOLO first lifts it to 70%. We also found and removed a 9% leakage between splits of the public dataset with perceptual hashing.

**[repuestos-radar](https://github.com/ZahirJacob/repuestos-radar)** · Data engineering
Price-intelligence platform built for a real client, a phone-repair shop in Rosario. A daily GitHub Actions job collects prices of spare parts and used phones from 8 vetted reseller storefronts under a documented courtesy policy (robots.txt, honest user-agent, backoff), stores them as a Postgres price history and serves a Streamlit dashboard with current prices, history and repair margins. The client manages the watchlist without touching code, and CI runs on every change.

**[australia-rain-prediction](https://github.com/ZahirJacob/australia-rain-prediction)** → **[australia-rain-app](https://github.com/ZahirJacob/australia-rain-app)** · Machine learning
Next-day rain classifier trained on ten years of Australian weather observations (142,153 labeled rows from 49 stations): 23 candidate configurations compared with stratified cross-validation and expanding-window temporal evaluation, leakage-aware preprocessing and Docker inference. The selected neural network reached F1 0.640 on the temporal check and ROC-AUC 0.885 on the held-out test. Then deployed as a [live web app](https://australia-rain-app.onrender.com) that fetches today's weather for any of the 49 stations and runs the model in pure NumPy — no TensorFlow, no API key.

**Data Warehouse & Sales Dashboard** · Data engineering and BI
Integrated multiple data sources through SSIS ETL processes into a SQL Server data warehouse (dimensions, fact tables, views and stored procedures), then built a Power BI dashboard for sales, customer, category, location and Pareto analysis.

**[activcelu](https://github.com/ZahirJacob/activcelu)** · Web
Website for a phone-repair business in Rosario, built and delivered for a real client (the same client as repuestos-radar).

## Education

**University Technical Degree in Artificial Intelligence** · FCEIA, Universidad Nacional de Rosario (UNR) · 2023 – December 2026 (diploma in process)
Relevant areas: Machine Learning, Deep Learning, Data Mining, Databases, Business Intelligence, Computer Vision and NLP.

## Languages and tools

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=sqlite&logoColor=white&style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=white&style=flat) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=flat) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&style=flat)

**Machine learning and deep learning**

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white&style=flat) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white&style=flat) ![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white&style=flat) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white&style=flat) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white&style=flat) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white&style=flat) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white&style=flat) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white&style=flat) ![YOLO](https://img.shields.io/badge/YOLO-111F68?logo=ultralytics&logoColor=white&style=flat)

**NLP and LLM apps**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white&style=flat) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=white&style=flat) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat) ![Gradio](https://img.shields.io/badge/Gradio-F97316?logo=gradio&logoColor=white&style=flat)

**Data engineering and BI**

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=flat) ![SSIS](https://img.shields.io/badge/SSIS-0078D4?style=flat) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logoColor=black)

**Web and backend**

![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white&style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white&style=flat) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white&style=flat) ![Google APIs](https://img.shields.io/badge/Google_APIs-4285F4?logo=google&logoColor=white&style=flat) ![Render](https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black&style=flat)

**AI-assisted development**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white&style=flat) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat)

**Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=flat) ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white&style=flat) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white&style=flat) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white&style=flat) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat)

## Spoken languages

**Spanish** native · **English** upper-intermediate (advanced comprehension, functional spoken communication)
