---
title: "RevOps Intelligence Platform, Part 1: Architecture"
layout: post
post-image: "/assets/images/revops/architecture.svg"
description: Designing a revenue-operations data platform from scratch, with layered models, automated runs and data quality built in from day one.
date: 2026-12-01 10:00:00
tags:
- Data Architecture
- dbt
- Automation
- Data Quality
---

<!--
DRAFT FOR ALISON: every design choice below is a proposal. Change anything that doesn't
match what you plan to build, and fill in the [brackets] before publishing.
-->

> **TL;DR**
>
> - **Problem:** founders selling online have revenue data scattered across Stripe, Gumroad, ad platforms and a CRM, so nobody can answer "which channel actually makes us money?"
> - **What I'm building:** a platform that brings all of it into one warehouse, models it into trusted revenue KPIs and serves them through an API and dashboards.
> - **Stack:** Python, SQL, dbt, [DuckDB / Snowflake], [Dagster / Airflow], FastAPI, Streamlit, Docker, GitHub Actions
> - **Code:** [GitHub repo link]


This is the first post in a build log. I'm designing the architecture before writing the pipelines, because the decisions here decide how easy the platform is to trust, change and run.

## The questions it has to answer

- What is revenue by channel, product and month, net of refunds?
- What does it cost to acquire a paying customer, per channel?
- Which deals in the CRM turned into real payments, and how long did that take?

Every model in the warehouse exists to answer one of these. If a table doesn't serve a question, it doesn't get built.

## Data model

The warehouse has three layers, each with one job:

| Layer | Job | Example models |
| --- | --- | --- |
| **raw** | Exact copy of what each source sent, never edited | `raw_stripe__charges`, `raw_google_ads__campaign_stats` |
| **staging** | One model per source table: renamed, typed, deduplicated | `stg_stripe__charges`, `stg_crm__deals` |
| **marts** | Business entities and KPIs people actually query | `dim_customers`, `dim_channels`, `fct_payments`, `fct_ad_spend`, `mart_revenue_by_channel` |

The marts follow a star schema: facts (`fct_payments`, `fct_ad_spend`) joined to shared dimensions (`dim_customers`, `dim_channels`, `dim_date`). A shared customer dimension is what lets a CRM deal, a Stripe payment and an ad click be tied to the same person.

## Automation

The goal is that nothing runs because a person remembered to run it.

- **Orchestration:** [Dagster / Airflow] schedules each extract job and the dbt run after it, and retries failures.
- **Incremental, idempotent loads:** each job pulls only new or changed records, and re-running a job never creates duplicates.
- **CI/CD:** every pull request runs `dbt build` against a test environment in GitHub Actions; nothing merges if a model or test fails.
- **Infrastructure as code:** [Terraform] defines the warehouse, schemas and roles, so the whole environment can be rebuilt from the repo.

## Data management and quality

Revenue numbers are only useful if people trust them, so quality checks are part of the design, not an afterthought.

- **Tests on every model:** primary keys are `unique` and `not_null`; foreign keys use `relationships` tests; amounts can't be negative except refunds.
- **Source freshness:** dbt warns if a source hasn't updated in [24] hours, before anyone sees a stale dashboard.
- **Documentation and lineage:** every mart column has a description, and dbt docs shows where each number comes from.
- **Naming conventions:** `stg_`, `dim_`, `fct_` prefixes and `source__table` names, so anyone can find things.
- **Access:** raw data is visible only to the pipeline role; analysts and the API read from marts only.

## Key decisions

1. **ELT, not ETL.** Raw data lands untouched and all transformation happens in dbt. If a business rule changes, I rebuild from raw instead of re-extracting from every API.
2. **[DuckDB / Snowflake] as the warehouse.** [Why: e.g. DuckDB keeps it free and fast for a portfolio project; the dbt models stay portable to Snowflake.]
3. **One definition per metric.** "Revenue" is calculated once, in `fct_payments`, and the API and dashboards read it from there, so two charts can never disagree.

## What's next

- Part 2: building the Stripe and Google Ads extractors.
- Part 3: the dbt models and tests for the revenue marts.
- Part 4: the API and dashboard layer.

*Follow along on [GitHub](link) as I build it.*
