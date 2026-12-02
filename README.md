# Sabih Usman

**Product Owner and Business Analyst | AI product builder | MBA | CFP (FP Canada) | 10 years in financial services**

I spent ten years as a financial advisor in Canadian wealth management, and I'm now moving into product. My work starts with the problem: I talk to the people doing the work, find the root cause, write the requirements, and test every release before it goes live. I build with Claude Code and Codex.

🇺🇸 US permanent resident, no sponsorship needed · 📫 sabih.usman@gmail.com · [LinkedIn](https://linkedin.com/in/sabihusman)

## Work for real organizations

| Project | What it is |
|---|---|
| **Stride scheduling app** (pro bono, Sep 2026 to present) | A rules-based scheduling app for a Des Moines autism therapy clinic. The clinic's staffing rules lived in people's heads and a workbook rebuilt by hand every morning. I ran discovery with the director, a BCBA and the coordinator, wrote the rules into a living requirements document, tested the business rules against acceptance scenarios, and refined the build through live prototyping with the clinic team. It is now heading into a pilot at the clinic. *The repo is private to protect the clinic's data and its scheduling methodology.* |
| **Easterseals Iowa Volunteer Scheduler** (volunteer, Jan to May 2026) | One coordinator was handling 100+ active volunteers across 6 departments. I measured the process for four weeks first (28.3-hour average response time, 1 in 7 requests needing a follow-up), then built a production-ready platform with self-serve booking for three user roles. Role-based access with row-level security, MFA, audit logging, and CI/CD-gated tests. I turned off two finished features before release because they created privacy risk. Presented to Easterseals Iowa's Chief Development Officer as my MBA capstone. |

## Featured: Sabih's Birdbrain

A phone web app that listens to bird calls and tells you the species. An AI assistant then answers questions about that bird, using only free sources (Wikipedia, eBird, NatureServe), so its answers stay grounded instead of made up.

- **Guardrails:** the assistant is built against the OWASP risks for LLM apps, so it stays on topic and can't be talked into misbehaving
- **Access control:** new accounts need my approval, and sign-in uses a one-time emailed code
- **Measured:** anonymous usage tracking with PostHog, so I can see what people actually use
- **Stack:** phone web app (PWA) running BirdNET on-device with TensorFlow.js, Docker, PostHog

## My own products

| Project | What it is |
|---|---|
| **Company Watch** | Turns SEC filings, news, job postings and pricing pages into one daily brief, ranked by importance. Every item passes an AI relevance check, and weekly test sets catch it when accuracy starts to slip. |
| **Portfolio Sentinel** | An investment app with strict checks. Any import that does not reconcile to its source within a dollar is rejected, each account is tested against a written investment policy, and AI commentary cannot cite a number the system did not calculate. |
| **Comparative Translation Explorer** | Live in production. An onboarding A/B test produced a 35% engagement lift, measured in PostHog. |
| **Job Assist** | Pulls job postings from applicant tracking systems, scores each one with AI, and tracks what happened to each application through Gmail. |
| **MBA-Vault** | Answers questions over roughly 790 course documents using only cited sources, and an MCP connector lets outside AI agents query it with only the access I grant them. |

*Some of these repos are private. I'm happy to walk through any of them.*

## How I work

- Problem first: measure the current process and find the root cause before building anything
- Requirements I can test: PRDs, user stories, acceptance criteria, UAT
- Compliance and audit trails are part of the design from the start. Ten years in a regulated industry does that.

## Background

- MBA, University of Iowa (Tippie), May 2026, with distinction
- Product School: Product Management Foundations, AI Product Management, AI Evaluations, Go-to-Market, Product Analytics & Experimentation, Agentic Workflows & Loops
- CFP (FP Canada) and Canadian Securities Institute credentials
- Financial advisor at ATB Wealth (2017 to 2025) and Bank of Nova Scotia (2014 to 2017)
