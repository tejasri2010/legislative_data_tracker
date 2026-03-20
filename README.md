# UIUC Legislative Intelligence Platform
https://huggingface.co/spaces/tajoshi2/RAG_Pipeline
An AI-powered platform that transforms unstructured legislative text into structured, actionable insights to support data-driven decision-making at the University of Illinois.

---

## Overview
The Legislative Intelligence Platform enables users to analyze, search, and interpret legislative activity using a combination of large language models, semantic search, and statistical analysis.

It helps shift policy monitoring from reactive tracking to proactive strategy by identifying trends, emerging signals, and institutional impact.

---

## Key Features

- **Semantic Search & Filtering**  
  Hybrid search combining structured filters (policy domain, beneficiaries, impact, status) with vector-based semantic retrieval.

- **AI-Extracted Legislative Insights**  
  Automatically generates summaries, policy goals, beneficiaries, impact ratings, and key provisions from raw bill text.

- **Trend & Anomaly Analysis**  
  Detects seasonal patterns and significant deviations using statistical modeling (Z-scores, regression trends).

- **Conversational AI Assistant**  
  Provides structured, citation-backed answers to natural language questions about legislation.

---

## How It Works

1. **Data Ingestion**  
   Legislative data is collected from LegiScan and ILGA and converted into structured formats.

2. **Processing & Chunking**  
   Large documents are segmented for scalable analysis.

3. **AI Feature Extraction**  
   LLMs convert raw text into standardized intelligence signals.

4. **Semantic Retrieval (RAG)**  
   Vector embeddings with FAISS enable similarity-based search and contextual retrieval.

5. **Analytics & Visualization**  
   Dashboards and tools provide insights into trends, anomalies, and policy impact.

---

## My Role

**Data Science Analyst — Data Ingestion & RAG Systems**

- Built and maintained data ingestion pipelines to collect and standardize legislative data from external sources  
- Designed and implemented Retrieval-Augmented Generation (RAG) pipelines using embeddings and FAISS for semantic search  
- Supported integration of structured features into downstream analytics and AI workflows  

---

## Tech Stack

`Python` `SQL` `FAISS` `LangChain` `Hugging Face Transformers` `LLMs (LLaMA / GPT)` `Tableau`

---

## Outcome

The platform enables scalable legislative analysis, improves accessibility of complex policy data, and supports institutional decision-making with AI-driven insights.
