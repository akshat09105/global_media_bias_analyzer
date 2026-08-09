# 🌍 Global Media Bias Analyzer

> A sentiment-driven media intelligence dashboard for analyzing and comparing media bias across regions and news sources.

## 🚀 Live Demo

🔗 **[Open Global Media Bias Analyzer](https://globalmediabiasanalyzer-hcq4pdgashr9yhmolwscqc.streamlit.app/)**

## 💻 GitHub Repository

🔗 **[View Source Code](https://github.com/akshat09105/global_media_bias_analyzer)**

---

## 📌 Overview

**Global Media Bias Analyzer** is an interactive Streamlit-based media intelligence platform that analyzes sentiment signals from news sources to identify patterns of positive, negative, and neutral media coverage across different regions.

The application allows users to select a target country, analyze media outlets based on their average sentiment scores, visualize sentiment distributions, compare regions, and flag potentially biased sources.

The platform uses **PostgreSQL** for data storage and querying, **Pandas** for data processing, and **Plotly** for interactive visualizations.

---

## ✨ Features

### 🎯 Regional Media Analysis

- Select a target country or region.
- Search for a specific country manually.
- Retrieve relevant news signals from the database.
- Rank media outlets based on sentiment.
- Filter results by most negative or most positive coverage.

### 🎰 Regional Roulette

- Randomly select a country from the available dataset.
- Quickly explore different regional media landscapes.
- Interactive roulette-style target selection.

### 📊 Media Bias Dashboard

The dashboard provides:

- Media outlet rankings
- Average sentiment scores
- Article volume by source
- Sentiment classification
- Recent media signals
- Direct links to source articles

Sentiment is classified as:

| Sentiment Score | Classification |
|---|---|
| `< -4` | 🛑 Systemic Negative |
| `-4 to 4` | ⚖️ Neutral Alignment |
| `> 4` | ✨ Systemic Positive |

---

## 📈 Signal Analytics

The application provides interactive visualizations for analyzing media sentiment.

### Sentiment Distribution

A histogram showing the distribution of sentiment scores for media sources covering the selected region.

### Bias by Outlet

A horizontal bar chart comparing the average sentiment score across different media outlets.

---

## 🌎 Cross-Regional Bias Comparison

The **Compare Regions** module allows users to compare media sentiment between two different regions.

Users can select:

- Region Alpha
- Region Beta

The application then provides a visual comparison of their media sentiment signals.

---

## 🚨 Bias Reporting

Users can flag a media outlet directly from the dashboard.

Flagged events are stored in the PostgreSQL database through the `bias_reports` table.

The application also includes a **Bureau Audit** feature that logs audit events for the currently selected target region.

---

## 📰 Recent Signal Intercepts

The dashboard displays recent media signals containing:

- News source
- Sentiment score
- Direct article link

Users can click **Read Article** to open the original article.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Web application and UI |
| PostgreSQL | Database |
| Psycopg2 | PostgreSQL connectivity |
| Pandas | Data processing |
| Plotly | Data visualization |
| HTML/CSS | Custom dashboard styling |

---

## 🏗️ Architecture

```text
                    ┌─────────────────────┐
                    │    News Signals     │
                    │   Sentiment Data    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │     PostgreSQL      │
                    │      Database       │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │      Streamlit      │
                    │    Application      │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
       ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
       │  Dashboard  │  │   Region    │  │    Bias     │
       │  Analytics  │  │  Comparison │  │   Reports   │
       └─────────────┘  └─────────────┘  └─────────────┘
