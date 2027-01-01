# NL Legal Guidance — Showcase

> **This is a public showcase repository only. It intentionally contains no source code.**
>
> The source code is kept **private for client and confidentiality reasons**. Please do not be disappointed or assume the product does not exist because no code is published here — that is deliberate.
>
> We are happy to show the **full product and a complete code walkthrough in a live demo, meeting, or call** with serious prospective clients and partners.

## About the product

An AI-assisted legal guidance platform for the Netherlands, built by **StarIT Firm**. It helps Dutch residents understand their legal situation, prepare documents, and connect with an advocate when professional help is needed. The product was designed around GDPR-conscious, privacy-first data handling.

## Highlights

- Client, advocate, and administrator portals with role-based access
- Guided legal intake and case workflows
- AI-assisted guidance with retrieval over a legal knowledge base (RAG)
- Document generation, uploads, and e-signature-ready workflows
- Voice assistance, including text-to-speech and voice intake
- Appointment scheduling and secure client–advocate communication
- Progressive Web App (PWA) experience for mobile users
- Audit logging, two-factor authentication, and privacy controls

## Technology

- TypeScript frontend with a FastAPI backend
- PostgreSQL with pgvector for semantic search
- Redis and Celery for queues and background jobs
- Self-hosted AI components, including local LLM and speech tooling
- WebRTC/TURN infrastructure for calls
- Docker-based deployment

## Architecture at a glance

```text
Client / Advocate / Admin portals (PWA)
                |
          FastAPI services
       /        |          \
PostgreSQL   Redis/Celery   AI services
+ pgvector   job queues     RAG + voice
```

## See it live

Want the real thing instead of a README? Book a live demo and we will walk through the product, the architecture, and the code with you.

- Email: [admin@staritfirm.com](mailto:admin@staritfirm.com)
- Website: [staritfirm.com](https://staritfirm.com)
- WhatsApp: [+8801829503540](https://wa.me/8801829503540)

---

Built by **StarIT Firm** — [staritfirm.com](https://staritfirm.com)


![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis%20%2F%20Celery-DC382D?style=flat-square&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![RAG](https://img.shields.io/badge/AI-Self--hosted%20RAG-blueviolet?style=flat-square)

## More from StarIT Firm

- [Ummah Help](https://github.com/staritfirm/ummah-help-showcase) · [Live ↗](https://ummahhelp.com) — charitable fundraising platform
- [StarChart Platform](https://github.com/staritfirm/starchart-platform-showcase) — real-time market charting
- [Qatar Logistics ERP](https://github.com/staritfirm/qatar-logistics-erp-showcase) — logistics & workforce ERP
- [StarIT Firm Website](https://github.com/staritfirm/staritfirm-website-showcase) — official agency website
