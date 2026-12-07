<div align="center">

# Lúcio Lima

**Full-Stack Software Engineer · AI & Integrations**

TypeScript · Node.js · C# / .NET · PostgreSQL · Docker

<a href="https://www.linkedin.com/in/luciolimap/">LinkedIn</a> · <a href="mailto:luciolimap.contato@gmail.com">luciolimap.contato@gmail.com</a>

---

I design, build and run internal software end to end: web applications, APIs,<br>
integrations with ERP and HR systems, and LLM-powered agents.<br>
I am currently at ADR Empreendimentos, a real estate developer in João Pessoa, Brazil,<br>
where my work supports the finance, HR and sales teams every day.

## Selected work

Proprietary projects; the source code is not public.<br>
I am happy to discuss the architecture and design decisions in detail.

| Project | Scope and impact | Stack |
| :---: | :--- | :---: |
| **Accounts payable dashboard** | Built a service that synchronises payables data from the company's ERP API into PostgreSQL and serves role-based dashboards to the finance team and senior leadership. Shipped an installable mobile version (PWA) and cut server response times roughly 65-fold through memoisation, caching between syncs and HTTP compression. | Node.js, Express, PostgreSQL |
| **WhatsApp AI recruitment assistant** | Extended an LLM-powered agent built on n8n. Moved vacancy data from a hard-coded prompt into PostgreSQL, so HR can update openings without changing the agent; added automatic conversation labelling by vacancy; and built a tested web app for HR to manage vacancies. | n8n, LLMs, Node.js, PostgreSQL |
| **HR system integration** | Prepared an ASP.NET Core HR application for Linux production deployment (AES-GCM key management, antivirus scanning of uploads, container tests in CI) and integrated it with the time and attendance system's API, keeping employee records in sync every 30 minutes. | C#, ASP.NET Core, Docker |
| **Landing pages and corporate website** | Built landing pages for new property launches with lead capture forms routed to the sales team, linked an LGPD-aligned privacy notice (Brazil's counterpart to GDPR) from every form, and raised the website's Google PageSpeed score from 54 to 83. | HTML, CSS, JavaScript, WordPress |
| **Infrastructure and operations** | Upgraded the company's self-hosted n8n instance in production after validating it in an isolated staging environment, with a documented rollback plan, and introduced container resource monitoring on the Linux server. | Docker, Linux, n8n |

## Public projects

| Project | Highlights | Stack |
| :---: | :--- | :---: |
| [BankCore](https://github.com/luciolimap/BankCore) | Core banking system decomposed from a monolith into microservices, using event-driven messaging, eventual consistency and idempotent consumers. | C#, .NET, EF Core, RabbitMQ, SQL Server |
| [inbox-omnichannel](https://github.com/luciolimap/inbox-omnichannel) | Unified inbox for Telegram, WhatsApp and email, with a low-latency webhook gateway in front of a transactional domain service. | Java, Node.js, PostgreSQL, WebSockets |
| [app-mobile-flutter](https://github.com/luciolimap/app-mobile-flutter) | Offline-first Android app for field inspections, with photo capture, GPS tagging and a local sync queue. Built as a technical assessment. | Flutter, Dart |
| [CoreDev](https://github.com/luciolimap/CoreDev) | Desktop developer workspace that brings Claude Code, GitHub and terminal sessions into a single window. Work in progress. | TypeScript, Electron, React |

## Technical skills

| Area | Technologies |
| :---: | :---: |
| Languages | TypeScript, JavaScript, C#, Java, Python, Dart, SQL |
| Back end | Node.js (Express, Fastify), ASP.NET Core, REST APIs, webhooks |
| Data | PostgreSQL, SQL Server, SQLite |
| Front end | React, Vite, HTML, CSS, PWAs |
| AI and automation | LLM agents (OpenAI API), n8n, WhatsApp and Chatwoot integrations |
| DevOps | Docker, Docker Compose, Linux, GitHub Actions |
| Desktop and mobile | Electron, Flutter |
| Practices | Automated testing, continuous integration, code review, security hardening |

## Education

Undergraduate degree in Systems Analysis and Development (Tecnólogo)<br>
Unipê, João Pessoa, Brazil · expected December 2026

## Languages

Portuguese (native) · English (B2, CEFR)

</div>
