---
title: Death Rates Caused by Air Pollution
layout: post
post-image: "/assets/images/covers/analytics.svg"
description: An analysis of particulate matter and related death rates, built in R and published as an interactive R Shiny app.
date: 2025-03-21 10:00:00
tags:
- R
- R Shiny
- Data Analytics
---

**Live app:** [alisoncg.shinyapps.io/Air_pollution](https://alisoncg.shinyapps.io/Air_pollution/)

## Summary

Air pollution is a silent problem that affects people's health. This project analyzes air pollutant levels, focusing on particulate matter (PM). It combines two datasets:

- **NASA:** population figures and particulate matter levels per million people, from 2003 to 2016.
- **World Health Organization (WHO):** death rates attributed to particulate matter, by cause of death.

I used R to clean the data, run the analysis, and build the interactive dashboard.

## Motivation

The goal of this analysis is to raise awareness of the problem. Multiple sources show that air pollution is responsible for millions of deaths every year. This project focuses specifically on the relationship between pollutant levels and death rates.

## Data dictionary

**Particulate matter (PM):** a mix of particles in the air. Some are visible as smoke or dust; others are too small to see. According to the United States Environmental Protection Agency:

> "Some are emitted directly from a source, such as construction sites, unpaved roads, fields, smokestacks, or fires. Most particles form in the atmosphere as a result of complex reactions of chemicals such as sulfur dioxide and nitrogen oxides, which are pollutants emitted from power plants, industries, and automobiles."

**Death rates:** in this dataset, only deaths caused by particulate matter.

## Methodology

I started by ranking the 10 countries with the highest particulate matter levels. The analysis then compares:

- Particulate matter levels by country
- Death rates caused by particulate matter, by country
- Death rates by continent
- The most common causes of death by continent
