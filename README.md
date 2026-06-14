# 🚀 Hi, I'm Arijit Ghosh! 

👋 I am a passionate **Cybersecurity Student & Builder** focused on developing secure software architectures, AI-driven security automation, threat intelligence engines, and interactive learning tools. 

---

## 🛠️ Tech Stack & Toolkit

<p align="left">
  <!-- Languages -->
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  
  <br/>
  
  <!-- Frameworks & Core Tech -->
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F27?style=for-the-badge&logo=sqlalchemy&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />

  <br/>

  <!-- Security Tools & Operations -->
  <img src="https://img.shields.io/badge/JWT_Authentication-000000?style=for-the-badge&logo=json-web-tokens&logoColor=white" />
  <img src="https://img.shields.io/badge/OAuth2-3C3C3D?style=for-the-badge&logo=oauth&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white" />
</p>

---

## 🛡️ Featured Projects

### 1. 🛡️ ZenithSec — AI-Powered Cybersecurity Mentor
*A high-performance, AI-driven cybersecurity laboratory and educational platform designed for real-time threat analysis, secure code auditing, and interactive learning.*

* **🔍 Threat Intelligence & Code Auditing**: Real-time analysis of code snippets and configuration files to identify security vulnerabilities.
* **🤖 AI Cyber Mentor**: Context-aware guidance powered by advanced LLMs (OpenAI, Anthropic, Groq) orchestrated using LangChain.
* **🔐 Secure Vault & Session Control**: High-security, local JWT-based session persistence (7-day longevity) with state-of-the-art hashing (Bcrypt).
* **📊 Security Analytics & Certificate Hub**: Track learning progress and earn/manage verified digital learning certificates.
* **💻 Premium UX**: Modern React + Vite frontend styled with clean HSL colors and glassmorphic designs.

---

### 2. 🌐 ZenURL Scan
*An intelligent URL scanning and analysis tool built to evaluate, detect, and flag phishing URLs, malicious redirection scripts, and unsafe domain vectors.*

---

### 3. 🔍 Vulnerability Scanner
*A dedicated custom vulnerability auditing tool built to run static analysis on source code, parsing abstract syntax trees (AST) to flag insecure practices, SQL injections, and cross-site scripting (XSS) vectors.*

---

## 🏗️ Architecture Design (ZenithSec Hub)

```mermaid
graph TD
    User([User Client]) <-->|HTTPS / JWT| FE[React + Vite Frontend]
    FE <-->|Async API Requests| BE[FastAPI Backend Server]
    BE <-->|Read/Write Operations| DB[(SQLAlchemy Database)]
    BE <-->|LangChain Orchestration| AI[Multi-Provider LLM Engine]
    BE <-->|Static Analysis Modules| SA[Security Auditing Engine]
    
    style User fill:#0284c7,stroke:#fff,stroke-width:2px,color:#fff
    style FE fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#fff
    style BE fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#fff
    style DB fill:#312e81,stroke:#6366f1,stroke-width:2px,color:#fff
    style AI fill:#581c87,stroke:#c084fc,stroke-width:2px,color:#fff
    style SA fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fff
```

---

## 🗺️ Learning & Development Roadmap

* [x] **Phase 1: Foundation** — Built responsive web dashboards, integrated sqlite databases with async support, and designed authentication schemas.
* [x] **Phase 2: Core Engineering** — Added interactive AI Mentor pipelines and AST-based vulnerability scanners.
* [/] **Phase 3: Deep Security Automation** — Implementing real-time file-integrity monitors and automated sandbox testing tools.
* [ ] **Phase 4: Cloud Integration** — Deploying to serverless environments with containerized isolation.

---

## 🤝 Connect with Me
- **LinkedIn**: [Arijit Ghosh](https://linkedin.com) *(Insert your profile link here)*
- **Email**: [arijitghosh8768@gmail.com](mailto:arijitghosh8768@gmail.com)
- **Portfolio**: [arijitghosh8768.github.io](https://arijitghosh8768.github.io) *(Optional)*
