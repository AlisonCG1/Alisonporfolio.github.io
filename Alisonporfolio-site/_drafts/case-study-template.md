---
title: "[Project name]: [what it does in a few words]"
layout: post
post-image: "/assets/images/[project]/architecture.svg"
description: "[One sentence a recruiter can read in 5 seconds.]"
date: YYYY-MM-DD 10:00:00
tags:
- Data Architecture
- Automation
- Data Quality
---

<!--
HOW TO USE: copy this file into _posts/ as YYYY-MM-DD-project-name.md, then fill every [bracket].
Use it for the capstone and the go-to-market pipeline lookalike.
For the lookalike: use sample or public data only. No client names, real table names,
business rules or numbers from work (NDA).
-->

> **TL;DR**
>
> - **Problem:** [who needed what, and why it was hard]
> - **What I built:** [the system in one sentence]
> - **Stack:** [tools]
> - **Code:** [GitHub repo link]

<img src="/assets/images/[project]/architecture.svg" alt="[Describe the flow in one sentence]" width="100%" />

## The problem

[2 to 3 sentences. What question or pain did this solve? Who uses the output?]

## Architecture

[Walk through the diagram left to right: sources, ingestion, storage layers, serving. One short paragraph.]

## Data model

| Layer | Job | Example models or tables |
| --- | --- | --- |
| raw | [as loaded] | [names] |
| staging | [cleaned, typed] | [names] |
| marts | [business entities, KPIs] | [names] |

## Automation

- **Orchestration:** [tool, schedule, retries]
- **Loads:** [full or incremental, how re-runs avoid duplicates]
- **CI/CD:** [what runs on each pull request]
- **Infrastructure:** [Docker, Terraform, cloud services]

## Data quality and governance

- **Tests:** [which dbt or custom tests, on what]
- **Freshness / monitoring:** [how you know data is late or wrong]
- **Documentation:** [dbt docs, data dictionary, README]
- **Access:** [who can read what]

## Key decisions

1. **[Decision].** [Why, and what you gave up.]
2. **[Decision].** [Why.]
3. **[Decision].** [Why.]

## Results and what I'd do next

- [What it delivers: e.g. "a dashboard refreshed every morning without manual steps"]
- [What you'd improve with more time]

```sql
-- Optional: one short, interesting snippet as text (never a screenshot)
```
