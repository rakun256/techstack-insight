# TechStack Insight

A multi-source job market analysis system that collects, processes, and analyzes software job postings to identify the most in-demand technologies.

---
## Emre Uslu - Team 14
---

## 🚀 Overview

TechStack Insight is a fullstack data-driven application designed to help junior developers make informed decisions about which technologies to learn.

The system collects job postings from multiple sources, normalizes the data into a unified format, and performs analysis using a relational database.

---

## 🎯 Problem

Job postings are scattered across different platforms and presented in inconsistent formats. This makes it difficult for developers to understand which technologies are truly in demand.

As a result, many junior developers rely on guesswork instead of data when planning their learning path.

---

## 💡 Solution

This project introduces a system that:

* Collects job postings from multiple APIs
* Normalizes heterogeneous data into a unified schema
* Extracts skills from job descriptions
* Stores structured data in a relational database
* Provides analytical insights via a dashboard

---

## 🏗️ Architecture

```
     External APIs (Greenhouse, Lever)
            ↓
     Spring Boot Backend
     (Data Collection & Normalization)
            ↓
     PostgreSQL (Supabase)
            ↓
     REST API Layer
            ↓
     Frontend (React + Vite)
```

The system follows a **data pipeline architecture**, where data collection is separated from user queries.

---

## 🛠️ Tech Stack

* **Backend:** Spring Boot
* **Database:** PostgreSQL (Supabase)
* **Frontend:** React + Vite
* **Data Sources:** Greenhouse API, Lever API
* **Deployment:** Render (Backend), Vercel (Frontend)

---

## 📊 Features

* Multi-source job data integration
* Data normalization across different APIs
* Keyword-based skill extraction
* SQL-based analytics
* Dashboard visualization

---

## 🗄️ Database Design

Main tables:

* `companies`
* `jobs`
* `skills`
* `job_skills`

This schema enables efficient querying and analysis of job market trends.

---

## 🔄 Data Pipeline

1. Fetch job postings from external APIs
2. Map raw data into a unified model
3. Normalize and clean data
4. Extract skills using keyword matching
5. Store results in PostgreSQL

User queries do not trigger external API calls; they only read from the database.

---

## 🔗 Repositories

* Backend: [https://github.com/rakun256/techstack-insight-backend](https://github.com/rakun256/techstack-insight-backend)
* Frontend: [https://github.com/rakun256/techstack-insight-frontend](https://github.com/rakun256/techstack-insight-frontend)

---

## 📄 Milestone

The milestone report is available in the `/milestone` directory.

---

## 📈 Future Improvements

* Advanced NLP-based skill extraction
* Trend analysis over time
* More data sources integration
* Real-time data updates

---

## 📌 Conclusion

TechStack Insight demonstrates how real-world data can be collected, processed, and analyzed using SQL and modern fullstack technologies. It provides meaningful insights into the software job market and supports data-driven decision making for developers.
