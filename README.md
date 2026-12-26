<div align="center">

# Vibhor Naryani

### GTM Engineer · Clay · n8n · Claude Code · Signal-based outbound

**I build the systems that find the companies that need you this week, reach the person who owns the problem, and write the email from facts, not guesses.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-vibhor--naryani-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vibhor-naryani)
[![Book a call](https://img.shields.io/badge/Book%20a%2015--min%20call-cal.com-111827?style=flat-square&logo=googlecalendar&logoColor=white)](https://cal.com/vibhornaryani/15min)

</div>

---

## What I do

```
1. Pick the signal       a dated event that creates a need (a job post, a new leader, a site visit)
2. Pull the accounts     every company showing it, from the source, not a stale list
3. Pick the person       the one who owns the problem, not the most senior title
4. Prove the email       verified work email, waterfall, every bounce checked
5. Write from facts      copy that uses only what the data says, nothing invented
6. Route and learn       send, tag every reply, feed the winners back into targeting
```

**GTM engineering (main work)**
- **Signal pipelines** in Clay and n8n: hiring, new leaders, website visitors, funding, return-to-office, IPO and spin-off, geo-expansion, competitor moves, CEO changes
- **Enrichment waterfalls**: Apollo, Findymail, Exa, Apify, Connector OS, LocalContact, with cost per row tracked
- **Contact selection** that checks the function, not just the title, and ranks people best-first
- **AI copy at scale**: Claude and GPT prompts that return the full sequence as JSON and may only use signals present in the row
- **Cold email infrastructure**: 30+ masked sending domains, Google and Microsoft inboxes, PlusVibe, Instantly, Sender Pools, blocklist checks
- **RevOps hygiene**: model migrations, error-logging audits, naming standards, dashboards

**Automation for small businesses (second line)**
- Lead response, quote intake, follow-ups and win-back flows in n8n for cleaning companies, sign shops and gyms

---

## Numbers I can show

| What | Result |
|---|---|
| Own outbound machine (19 n8n workflows, 180+ nodes) | 9,432 emails to 4,293 leads, **1.9% reply, 30.5% of replies positive, 0.4% bounce** |
| Every PlusVibe campaign, 21 Nov to 21 Dec 2026 | 2,527 emails to 1,373 people, **5.1% reply (70 replies), 42 positive**, 1.7% bounce |
| Best six campaigns, 5 Nov to 21 Dec 2026 | 312 companies emailed, **23.4% reply (73 replies), 59 positive** |
| Top campaign: cleaning companies, Jacksonville | 89 emailed, **32.6% reply (29 replies), 26 positive** |
| Clay model migration (contract) | **1,700+ AI steps across 482 tables in 6 days** |
| n8n error-logging audit (contract) | **105 workflows audited, 42 fixed** |
| AI job-curation pipeline (paid client) | New prompt shadow-tested on 256 jobs: **19 of 33 good jobs accepted vs 2 of 33 before, 0 of 40 junk** |
| Signal audit for a SaaS client | Found why **13 of 18** target jobs never reached Clay, plus **45 US jobs** lost to a headquarters filter |

<details open>
<summary><b>PlusVibe dashboard screenshots (21 Dec 2026)</b></summary>

**Every campaign, last month**

![PlusVibe stats for every campaign, last month: 2,527 emails sent, 1,373 leads contacted, 5.1% reply rate, 42 positive replies, 1.7% bounce](assets/plusvibe-all-campaigns-2026-12-21.png)

**Top campaign: cleaning companies, Jacksonville, all time**

![PlusVibe stats for the Jacksonville cleaning campaign: 89 leads contacted, 32.6% reply rate, 26 positive replies](assets/plusvibe-jacksonville-2026-12-21.png)

</details>

---

## Selected work

### 🛃 Signal-based outbound for Docxster (AI document processing for customs brokers)
> **Stack:** Clay · Apollo · Findymail · Claude · PlusVibe · HeyReach

Three signals feeding one outbound motion for US and Canada customs brokers and importers:
- **Signal 1, hiring:** companies posting customs entry writer, import coordinator and customs clerk roles. My audit found the title list was too narrow and the HQ-country filter was dropping US desks of global forwarders, and proposed filtering by job location instead.
- **Signal 2, new leaders:** recently hired heads of customs, trade compliance and import operations.
- **Signal 3, website visitors:** daily pull of visiting companies, high and medium match only.
- Company-level flags per contact (files with FDA or USDA, cross-border freight, parts database, time in role) decide which angle the email opens with.
- Importer A/B/C tiering from entities importing, ERP count and recent acquisitions, with a cost test of two models before running 468 companies.
- Function-gated people finder (rejects senior people outside customs and operations) and size-based contact rules.

Write-up: [gtm-signal-outbound-playbook](https://github.com/vibhornaryani/gtm-signal-outbound-playbook)
Runnable template: [hiring-signal-monitor](https://github.com/vibhornaryani/hiring-signal-monitor), an n8n version of Signal 1 (test run: 20 live postings in, 15 kept at 10 companies, filtered on job location, not HQ).

### 📰 GTM Daily: AI job-curation pipeline (paid client, live at [gtmdaily.com](https://gtmdaily.com))
> **Stack:** n8n · Apify · Supabase · Slack · LLM scoring

7+ production workflows collect GTM jobs from LinkedIn, Slack and job boards, extract and score them, and route them to include, review or reject, with a daily approval step before publishing. The site's monthly GTM job-market report runs on this data.

### 📡 Signal library for an outbound agency (GTM Engineer, contract)
> **Stack:** Clay · n8n · Apify · Crunchbase · SEC filings

Built signals for agency clients: return-to-office, IPO / take-private / spin-off / activist, geo-expansion, competitor moves, SEC cost-cutting, funding, CEO step-down, hiring surge, and a LinkedIn topic listener. Plus lead sourcing for 4 clients, an email waterfall, an outbound analytics dashboard and a bounce-rate investigation.

### ⚙️ Outbound machine for agencies
> **Stack:** n8n · Exa · Apify · LLM fit scoring · email finder · PlusVibe

Find, enrich, score fit, find the email, personalize, then check every claim word for word against the prospect's own site before a human approves the send.

### 🧲 AI customer-acquisition app (Automation Engineer, Visiopt)
> **Stack:** React · TypeScript · tRPC · Node · MySQL · OpenAI / OpenRouter · Docker

Built and run end to end with Claude Code: lead tools that give a prospect a personal result and give the business the lead plus intent data, a URL analyzer, embeds with lead capture and per-bot tracking pixels, card billing, and a price bug caught before any live charge.

### 🧹 Automations for local businesses (n8n templates)

| Repo | Who it's for | What it does |
|---|---|---|
| [cleaning-rebid-radar](https://github.com/vibhornaryani/cleaning-rebid-radar) | Commercial cleaning companies | Weekly list of federal janitorial contracts in your state that end in 90 to 365 days, with the current cleaner named (Florida test: 74 contracts, $79.5M) |
| [cleaning-quote-responder](https://github.com/vibhornaryani/cleaning-quote-responder) | Cleaning companies | Quote form to a priced reply in under a minute (prices from the owner's rate card), lead alert to the owner |
| [sign-shop-opening-radar](https://github.com/vibhornaryani/sign-shop-opening-radar) | Sign shops | Weekly list of businesses about to open in your cities, read from local news (Tampa Bay test: 9 openings kept out of 13 articles) |
| [sign-shop-quote-desk](https://github.com/vibhornaryani/sign-shop-quote-desk) | Sign shops | Storefront sign request to a spec and price range, saved as a draft for the owner to approve |
| [gym-trial-follow-up](https://github.com/vibhornaryani/gym-trial-follow-up) | Gyms and studios | Answers a free-trial request in under a minute, alerts the front desk to call, one nudge next day only if not booked |
| [gym-member-winback](https://github.com/vibhornaryani/gym-member-winback) | Gyms and studios | Finds members who stopped coming and sends a short personal note before they cancel |
| [local-review-requests](https://github.com/vibhornaryani/local-review-requests) | Any local business | One-tap rating email after each job: 4-5 go to Google, 1-3 go to a private form and the owner gets an alert |

---

## Stack

**GTM**

![Clay](https://img.shields.io/badge/Clay-000000?style=flat-square)
![Apollo](https://img.shields.io/badge/Apollo-1A1A1A?style=flat-square)
![Bitscale](https://img.shields.io/badge/Bitscale-4F46E5?style=flat-square)
![Exa](https://img.shields.io/badge/Exa-1F2937?style=flat-square)
![Apify](https://img.shields.io/badge/Apify-97D700?style=flat-square&logo=apify&logoColor=black)
![Findymail](https://img.shields.io/badge/Findymail-2563EB?style=flat-square)
![Instantly](https://img.shields.io/badge/Instantly-0EA5E9?style=flat-square)
![PlusVibe](https://img.shields.io/badge/PlusVibe-7C3AED?style=flat-square)
![HeyReach](https://img.shields.io/badge/HeyReach-0A66C2?style=flat-square)

**Automation and AI**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-CC785C?style=flat-square&logo=anthropic&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude%20API-CC785C?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-111827?style=flat-square)

**Build**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

---

## Background

- **Finance first:** MBA in Finance, then Financial Analyst at Deutsche Bank and Assistant Manager at Axis Bank. I still read a pipeline like a P&L.
- **Marketing since 2020:** ran Facebook ads for my own store, then sold affiliate and high-ticket coaching offers for other people.
- **Freelance GTM and automation engineer since 2024**, for clients in the US, UK and India.
- Admin of **AI Systems That Actually Work**, a 157.8K-member AI community on Facebook. Taught 4 n8n classes. Clay Bootcamp "Claude Code for GTM Engineers" cohort, demoed at Demo Day.
- Based in India. Hindi, English, Sindhi.

<div align="center">

**Have a market you want to reach this quarter?** [Book 15 minutes](https://cal.com/vibhornaryani/15min) or message me on [LinkedIn](https://www.linkedin.com/in/vibhor-naryani).

</div>
