<div align="center">

# Chaitanya Kolwankar

### I build the systems a GTM team runs on.

Sourcing &nbsp;·&nbsp; Enrichment &nbsp;·&nbsp; Scoring &nbsp;·&nbsp; Routing &nbsp;·&nbsp; Research briefs &nbsp;·&nbsp; Inbound triage

![Open to work](https://img.shields.io/badge/Open_to-remote_GTM_%26_AI_automation_roles-2ea44f?style=for-the-badge)

[![Portfolio](https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=cloudflare&logoColor=white)](https://chaitanya-kolwankar.pages.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/chaitanya-kolwankar)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chaitanyakolwankar@gmail.com)

</div>

---

## 🧩 The systems I build

| System | The question it answers | Where it lives |
| :-- | :-- | :-- |
| **Sourcing** | Who should we be looking at? | Lead Engine: n8n, Google Maps scraper, Gemini scoring (in use, not public yet) |
| **Enrichment and scoring** | Which accounts fit, and why now? | [gtm-kit](https://github.com/Chaitanya-Kolwankar/gtm-kit) |
| **Routing and hand-offs** | Who gets it, and where does it land? | [gtm-call-list-pipeline](https://github.com/Chaitanya-Kolwankar/gtm-call-list-pipeline): Slack, HubSpot, Clay and sequencer CSVs |
| **Research briefs** | What do I say on the call? | gtm-kit, [secfix-gtm-pipeline](https://github.com/Chaitanya-Kolwankar/secfix-gtm-pipeline) |
| **Inbound triage** | Which inbound lead is worth a reply? | gtm-kit |

### How the pieces connect

```mermaid
flowchart LR
    A[Company domains] --> B[Clean and dedupe<br/>one account table]
    B --> C[Score<br/>rules + AI why-now]
    C --> D[Research briefs<br/>fact-checked]
    D --> E[Hand-off<br/>call list · Clay · Slack · HubSpot]
```

## 🚀 Featured builds

| Build | What it does | Stack |
| :-- | :-- | :-- |
| [**gtm-call-list-pipeline**](https://github.com/Chaitanya-Kolwankar/gtm-call-list-pipeline) | Agency-ready pipeline: domains in, ranked call list with the reason to call, fact-checked briefs, Clay and sequencer CSVs, Slack and HubSpot payloads (dry-run) and a dashboard out. Runs with zero API keys. | Python · SQLite |
| [**gtm-kit**](https://github.com/Chaitanya-Kolwankar/gtm-kit) | The config-driven engine underneath it: scoring, routing, research briefs, inbound triage and n8n workflows. A new client is a config change. | Python · n8n |
| [**secfix-gtm-pipeline**](https://github.com/Chaitanya-Kolwankar/secfix-gtm-pipeline) | v1 built against a security-compliance company's stated GTM problems: no central data, no rep alerts, manual research. One command, a ranked call list and AI briefs. | Python · SQLite · LLM |

## 🛠️ Stack

**GTM and automation**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=flat-square&logo=hubspot&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white)
![Clay](https://img.shields.io/badge/Clay--style_workflows-222222?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_%2F_Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

**Code and data**

[![Code and data](https://skillicons.dev/icons?i=py,sqlite,postgres,bash,git,github,docker&perline=7)](https://skillicons.dev)

**Hosting**

[![Hosting](https://skillicons.dev/icons?i=aws,cloudflare,linux&perline=3)](https://skillicons.dev)

## 🎯 Currently

- Shipping one company-specific GTM build a week, each with a short Loom walkthrough
- Next on the kit: rep alerts in Slack and a live HubSpot write-back (both exist today as dry-run payloads)

## 🧱 Background

Nearly four years of production software at **VIVA Software Solutions**: payment gateway integrations, a daily reconciliation service and a SQL-driven rules engine for a multi-tenant platform serving 12 institutions. I now apply that to GTM: systems that run on messy real data, not demo data.

Based in Maharashtra, India. Remote, flexible on time zones.

<div align="center">

**Want a system like this for your team? [Email me](mailto:chaitanyakolwankar@gmail.com) or see the [portfolio](https://chaitanya-kolwankar.pages.dev).**

</div>
