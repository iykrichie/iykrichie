# Ikechukwu (Richard) Mbaliri

**Head of Data & AI · Financial Services · AI Governance · Private LLM Systems**

<div align="center">
  <img src="https://img.shields.io/badge/Data_%26_AI_Leadership-Financial_Services-0052CC?style=for-the-badge" alt="Data & AI Leadership" />
  <img src="https://img.shields.io/badge/Private_AI-On--Prem_LLMs-108A00?style=for-the-badge&logo=ollama&logoColor=white" alt="Private AI" />
  <img src="https://img.shields.io/badge/Azure_%7C_Databricks_%7C_Python-Platforms-8A2BE2?style=for-the-badge&logo=databricks&logoColor=white" alt="Platforms" />
</div>

<br/>

> I lead data and AI teams in regulated financial services, and I still build.
> 16 years in technology, 8+ in data science and AI: from fraud detection and credit pricing models to governed, production-grade GenAI.

- 🏦 **Now:** Head of Data Management & Analytics at a multi-entity financial services group
- 🏆 **Previously:** Head of AI & Insights (tier-1 bank; award-winning AI knowledge platform) · Head of Data Science (built a digital bank's data platform on Azure Databricks) · Lead Data Scientist (first in-house bank fraud detection tool)
- 🌍 **Open to:** Data & AI leadership roles in Ireland, the EU, Canada and Australia

---

## 🧠 What I work on

| Area | Tools & methods |
| :--- | :--- |
| **AI strategy & governance** | Model risk, responsible AI, data quality frameworks, ISO 27001-aligned controls |
| **Generative AI** | RAG, agentic workflows, local LLM orchestration (Ollama, LlamaIndex), document intelligence and OCR |
| **Data platforms & MLOps** | Azure, Databricks, AWS, MLflow, Docker, PostgreSQL |
| **Analytics & ML** | Fraud detection, credit and loan pricing, churn, segmentation (RFM), probabilistic modelling |
| **Engineering** | Python, SQL, PySpark, TypeScript, Node.js, React |

---

## 🚀 Production systems I designed and deployed

*Built for and owned by my employer, a financial services group, and running in production. The code is proprietary, so it is not public. Walkthroughs are available on request.*

### 🔍 AIMatch: GL and bank reconciliation engine with private AI
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Ollama](https://img.shields.io/badge/Local_AI-Ollama-black?style=flat-square&logo=ollama&logoColor=white)

Automates bank-vs-ledger and internal general-ledger reconciliation.
* **Problem:** Manual matching is slow and error-prone, and ledger data is too sensitive for cloud LLMs.
* **Approach:** A strict two-phase engine: exact one-to-one matching with fuzzy identity checks on cleaned narrations, then aggregation for many-to-one cases. A **local** LLM resolves ambiguous records, so no data leaves the organisation.

### 📄 ClaimScan: AI document intelligence for insurance claims
![Python](https://img.shields.io/badge/Python-14354C?style=flat-square&logo=python&logoColor=white) ![LlamaIndex](https://img.shields.io/badge/RAG-LlamaIndex-blueviolet?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

An offline multimodal OCR pipeline that extracts data from handwritten and printed claim forms and risk-scores them with local vision and reasoning models. Role-based review portals keep claims handlers in the loop.

### 🌍 CleanAddress: address verification and standardisation API
![API](https://img.shields.io/badge/REST-API-0052CC?style=flat-square) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

Bulk-verifies, standardises, scores and geocodes messy Nigerian and international addresses for KYC, delivery and risk teams. It combines Google Address Validation and Places with local parsing rules, a concurrent async worker pool and an in-memory cache.

---

## ✨ Personal projects

### 📊 [RFM Customer Segmentation for Retail Banking](https://github.com/iykrichie/rfmSegmentation)
Adapts recency-frequency-monetary scoring to 6 months of retail-bank transaction behaviour to rank customer value and target retention.

### ⚽ [FootyMetrics: Probabilistic match modelling](https://github.com/iykrichie/FootyMetrics)
A Dixon-Coles bivariate Poisson model with 10,000-run Monte Carlo simulation, probability calibration and Brier-score backtesting. It's a sandbox for the same uncertainty-modelling skills used in credit risk.

### 💨 [Lagos Air Quality Monitoring System](https://github.com/iykrichie/AirQualityMonitoringSystem)
A Python desktop app that queries a remote Cassandra (Astra DB) store and plots air-quality metrics on demand.

---

## 🏅 Certifications
Google Cloud: Generative AI, LLMs, Responsible AI, BigQuery ML · Microsoft Azure Fundamentals

## 🔗 Connect
<a href="https://www.linkedin.com/in/ikechukwumbaliri/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
