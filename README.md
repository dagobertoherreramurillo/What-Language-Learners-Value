# What Language Learners Value: An Analysis of User Reviews of Mobile Language Learning Applications

This repository accompanies the research article **"What Language Learners Value: An Analysis of User Reviews of Mobile Language Learning Applications"** and contains all code required to reproduce the analytical workflow presented in the paper.

The study investigates how users evaluate language learning applications through the analysis of **1,250,037 Google Play reviews** collected from **21 popular language learning applications** published during **2025**.

The repository implements an end-to-end pipeline covering application categorization, review collection, review sampling, large language model (LLM)-based annotation, and the analyses conducted to answer the three research questions of the study.

---

# Research Questions

The repository reproduces the analyses corresponding to the following research questions.

**RQ1.** What categories of language learning applications emerge from the analysis of descriptions of popular language learning applications?

**RQ2.** Which evaluation dimensions and criteria are most frequently discussed in user reviews of language learning applications, and how positively or negatively are they evaluated?

**RQ3.** How do the prevalence and sentiment scores associated with the dimensions and criteria vary across different categories of language learning applications?

---

# Repository Structure

```text
.
├── 1. application_categorization.ipynb
├── 2. review_collection.ipynb
├── 3. review_sampling.ipynb
├── 4. llm_based_annotation_with_sentiment.ipynb
├── 5. review_analysis_rq2.ipynb
├── 6. cluster_comparison_rq3.ipynb
│
├── data/
│   ├── app_descriptions/
│   ├── reviews/
│   ├── samples/
│   └── annotations/
│
├── outputs/
│
└── README.md
```

---

# Analytical Workflow

The complete workflow consists of six notebooks that should be executed sequentially.

## 1. Application Categorization

**Notebook**

```text
1. application_categorization.ipynb
```

This notebook answers **RQ1** by identifying categories of language learning applications from their Google Play descriptions.

Main steps:

- Collect application descriptions
- Text preprocessing
- TF–IDF vectorization
- K-means clustering
- Silhouette analysis
- PCA visualization
- Extraction of representative cluster terms

**Output**

Five application categories:

- General Language Learning Platforms
- Early Childhood Language Learning Apps
- Subscription and Account-Centered Platforms
- Vocabulary Practice and Micro-Learning Apps
- AI-Mediated Conversational Learning Apps

---

## 2. Review Collection

**Notebook**

```text
2. review_collection.ipynb
```

This notebook retrieves reviews from the Google Play Store using the `google-play-scraper` package.

Main steps:

- Download reviews published during 2025
- Collect reviews in English, Spanish, and French
- Store ratings and metadata
- Generate the complete review corpus

**Dataset**

- 21 applications
- 1,250,037 reviews
- English
- Spanish
- French

---

## 3. Review Sampling

**Notebook**

```text
3. review_sampling.ipynb
```

This notebook generates the samples used throughout the study.

### Sample for RQ2

- Approximately 5,000 reviews
- Square-root allocation across applications

### Sample for RQ3

- Approximately 1,000 reviews per application category
- Independent sampling for each cluster

---

## 4. LLM-Based Annotation

**Notebook**

```text
4. llm_based_annotation_with_sentiment.ipynb
```

This notebook automatically annotates reviews according to the language learning application evaluation framework proposed by Rosell-Aguilar (2017).

The annotation protocol combines two model providers:

- GPT-4o-mini
- Gemini 3.1 Flash Lite

and two prompting strategies:

- Strict
- Loose

resulting in four independent annotation configurations.

Each review may receive multiple labels belonging to the four evaluation dimensions:

- Pedagogy
- Language Learning
- User Experience
- Technology

For every detected criterion, the models also estimate a criterion-level sentiment score using a five-point ordinal scale.

A criterion is retained when at least **two of the four configurations** agree on its presence.

---

## 5. Review Analysis (RQ2)

**Notebook**

```text
5. review_analysis_rq2.ipynb
```

This notebook analyzes the consensus annotations obtained from the stratified sample of approximately 5,000 reviews.

The notebook computes:

- Dimension prevalence
- Criterion prevalence
- Mean sentiment
- Mean Google Play ratings
- Representative terms
- Consensus review examples
- Fleiss' Kappa
- Pairwise Cohen's Kappa
- Jaccard similarity between evaluation dimensions
- Figures included in the manuscript

---

## 6. Cluster Comparison (RQ3)

**Notebook**

```text
6. cluster_comparison_rq3.ipynb
```

This notebook independently analyzes the review samples corresponding to each application category identified in RQ1.

Outputs include:

- Dimension prevalence by cluster
- Criterion prevalence by cluster
- Mean sentiment by cluster
- Comparative tables
- Bubble heatmaps
- Representative review terms
- Criterion salience analysis
- Cross-cluster comparisons

---

# Evaluation Framework

The annotation protocol is based on the language learning application evaluation framework proposed by **Rosell-Aguilar (2017)**.

The framework organizes app evaluation into four dimensions:

- Pedagogy
- Language Learning
- User Experience
- Technology

Each dimension contains multiple evaluation criteria. Because the annotation is formulated as a **multi-label classification task**, each review may simultaneously discuss multiple dimensions and criteria.

---

# Main Methodological Components

The repository implements the following analytical methods:

- TF–IDF text representation
- K-means clustering
- Principal Component Analysis (PCA)
- Square-root sampling
- Multi-label LLM annotation
- Consensus-based aggregation
- Criterion-level sentiment analysis
- Inter-model agreement analysis
- Bubble heatmaps
- Representative-term extraction
- Cluster salience analysis

---

# Software Requirements

The notebooks were developed using **Python 3**.

Main packages:

```text
pandas
numpy
matplotlib
scikit-learn
scipy
openpyxl
google-play-scraper
tqdm
openai
google-generativeai
```

Some notebooks additionally require API credentials for:

- OpenAI API
- Google Gemini API

---

# Data Availability

The repository provides the complete analytical pipeline required to reproduce the study.

Because Google Play reviews are subject to Google's Terms of Service, the complete review corpus is **not redistributed**.

Researchers may reproduce the study by independently collecting reviews using the provided collection notebook.

---

# Reproducibility

The notebooks should be executed in the following order:

```text
1 → 2 → 3 → 4 → 5 → 6
```

Each notebook generates intermediate outputs used as inputs by subsequent notebooks.

---
