# Supreme Court of India Judgments: PDF → Structured SQL Database

This repository contains a **data engineering pipeline** to convert raw Supreme Court of India judgment PDFs into a **clean, queryable SQLite database**, intended as a foundation for legal analytics and Retrieval-Augmented Generation (RAG) systems.

The project focuses **only on reliable data ingestion and normalization**, deliberately separating data engineering from downstream AI/RAG logic.

---

## 📌 Motivation

Indian legal judgments are commonly distributed as PDFs. While readable to humans, these PDFs are **difficult to work with programmatically** due to:

- Inconsistent formatting
- Very large document sizes
- Poor reliability of direct PDF-based search
- OCR and font-encoding issues in legal PDFs

To build any serious legal AI or search system, the first requirement is a **stable, inspectable text corpus**.

This project solves that problem by:
- Extracting judgment text once
- Normalizing it
- Persisting it into a structured SQL database

Once this step is done, PDFs never need to be touched again.

---

## 📂 Dataset

**Source:** Indian Kanoon fron Kaggle
**Court:** Supreme Court of India  
**Years covered:** User-selectable (example: 2025 only)  
**Format:** Machine-readable PDF judgments  
**Volume:** ~400 PDFs per year

🔗 Dataset source:  
(https://www.kaggle.com/datasets/adarshsingh0903/legal-dataset-sc-judgments-india-19502024)

> ⚠️ Note:  
> This repository does **not** redistribute the PDFs.  
> Users are expected to download the judgments directly from Indian Kanoon in compliance with their terms of use.

---

## 🗂️ Expected Input Structure

Judgments are expected to be stored year-wise:
