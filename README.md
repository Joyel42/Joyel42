<h1 align="center">Hi, I'm Joyel George 👋</h1>
<h3 align="center">Full-stack developer · Backend-focused (Django, FastAPI) · Angular & TypeScript on the front</h3>

<p align="center">
  <a href="mailto:joyelgeorge42@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/Joyel42"><img src="https://img.shields.io/github/followers/Joyel42?style=for-the-badge&logo=github&label=Followers" alt="Followers"/></a>
</p>

---

## 🚀 What I do

I'm a full-stack developer at **ATAI**, a startup building AI-powered computer vision products. My focus is the backend: APIs, data layer and services. I started in frontend, so I can take a feature from the database to the Angular UI when the product needs it.

- 🏗️ **Backend**: Django and FastAPI services with clear module boundaries
- 🗄️ **Data layer**: PostgreSQL schema design, safe migrations, multi-customer / multi-environment setups
- ⚡ **Async & background work**: Celery tasks, Redis queues and caching
- 🎨 **Frontend**: Angular, TypeScript and JavaScript UIs, CSP-compliant builds
- 🔐 **Auth & security**: Keycloak-based authentication, secrets hygiene
- 📈 **Performance & observability**: profiling request paths, structured logging, Logstash / OpenSearch

## 🎯 Recent work

- **Modular Django architecture:** split a growing codebase into dedicated apps, moving models and logic into an app of their own with its own logger, so ownership is clear and changes stay local.
- **Per-customer, per-environment migrations:** reworked Django migrations so each customer and environment can be migrated independently and predictably.
- **Latency profiling:** measured where request time actually goes (synchronous logging and audit writes on the request path) and designed a path to move logging off the event loop.
- **Architecture direction:** helped settle on a split where an intermediate layer owns customer-specific logic and the backend focuses on storage and clean APIs, with a sub-500 ms response target.
- **Frontend hardening:** moved Node-style globals into a shim and updated the Angular app's `index.html` to be CSP-compliant.

## 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,django,fastapi,postgres,redis,docker,linux,git,gitlab,github,angular,ts,js,html,css&theme=dark" alt="skills"/>
</p>

| Area | Tools |
|---|---|
| Backend | Python, Django, Django REST Framework, FastAPI |
| Frontend | Angular, TypeScript, JavaScript, HTML, CSS, Bootstrap |
| Async / Queues | Celery, Redis |
| Databases | PostgreSQL, MSSQL, SQLite |
| Auth | Keycloak |
| Observability | Logstash, OpenSearch |
| Tools | Git, GitLab, GitHub, Docker, Linux, Postman, VS Code |

## 📊 GitHub stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Joyel42&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Joyel42&theme=tokyonight&hide_border=true&layout=compact" />
</p>

## ⚡ How I work

- Simple, readable code over clever code
- Measure first, then optimize
- Ship the MVP, then harden it
- Conventional commits, small PRs, trunk-based development

---
<p align="center"><i>Coding is a passion, not just a profession.</i></p>
