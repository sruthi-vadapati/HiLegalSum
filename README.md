# HiLegalSum: Hybrid Extractive Summarization of Long Legal Texts

HiLegalSum is a legal-aware extractive summarization system designed to identify and extract important sentences from long legal documents while preserving legally significant information.

## Overview

Legal documents are often lengthy and complex, making it difficult to identify the most important information efficiently. HiLegalSum addresses this problem using a hybrid sentence-ranking approach that combines multiple relevance signals.

The proposed approach incorporates:

* TF-IDF-based sentence relevance
* Sentence embeddings
* Positional information
* Legal keyword relevance
* Graph-based centrality

These signals are combined to rank sentences and generate concise extractive summaries of legal documents.

## Dataset

The system is evaluated using the **BillSum dataset**, which contains U.S. Congressional and California state bills along with their corresponding human-written summaries.

The evaluation was performed on **500 test samples**.

## Methodology

The HiLegalSum pipeline consists of the following steps:

1. Load the legal document dataset.
2. Preprocess and clean the documents.
3. Segment documents into sentences.
4. Calculate TF-IDF-based sentence relevance.
5. Generate sentence embeddings using `all-mpnet-base-v2`.
6. Calculate legal keyword relevance.
7. Incorporate sentence positional information.
8. Calculate graph-based sentence centrality.
9. Combine the different scoring components.
10. Rank sentences based on the hybrid score.
11. Select the highest-ranked sentences to generate the final extractive summary.

## Baseline Methods

HiLegalSum is compared with the following baseline summarization methods:

* Lead-3
* Random
* LexRank
* TextRank

## Evaluation Metrics

The summarization performance is evaluated using:

* **ROUGE-1**
* **ROUGE-2**
* **ROUGE-L**
* **BERTScore F1**

## Results

The evaluation was performed on 500 test samples.

| Method         |    ROUGE-1 |    ROUGE-2 |    ROUGE-L | BERTScore F1 |
| -------------- | ---------: | ---------: | ---------: | -----------: |
| Lead-3         |     0.1773 |     0.0981 |     0.1233 |       0.8254 |
| Random         |     0.3547 |     0.1443 |     0.2044 |       0.8306 |
| LexRank        |     0.3369 |     0.1535 |     0.2118 |       0.7093 |
| TextRank       |     0.3369 |     0.1535 |     0.2118 |       0.7093 |
| **HiLegalSum** | **0.3929** | **0.1709** | **0.2210** |   **0.8329** |

HiLegalSum achieved the highest ROUGE-1, ROUGE-2, ROUGE-L, and BERTScore F1 among the evaluated methods.

## Ablation Study

An ablation study was conducted to analyze the contribution of individual components of the proposed hybrid approach.

| Variant                             |    ROUGE-L | BERTScore F1 |
| ----------------------------------- | ---------: | -----------: |
| Base TF-IDF                         |     0.1921 |       0.8241 |
| + Position                          |     0.2017 |       0.8289 |
| + Legal Keywords                    |     0.2089 |       0.8332 |
| **+ Graph Centrality (HiLegalSum)** | **0.2210** |   **0.8329** |

The results demonstrate the improvement obtained by progressively incorporating positional information, legal keywords, and graph-based centrality into the summarization framework.

## Technologies Used

* Python
* Natural Language Processing (NLP)
* Sentence Transformers
* Scikit-learn
* Hugging Face Datasets
* ROUGE
* BERTScore
* NetworkX
* TextRank
* LexRank
* Matplotlib

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/HiLegalSum.git
cd HiLegalSum
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Open `HiLegalSum.ipynb` using:

* Jupyter Notebook
* JupyterLab
* Google Colab

The BillSum dataset is loaded through the Hugging Face Datasets library.

## Research Paper

**HiLegalSum: Hybrid Extractive Summarization of Long Legal Texts**

ResearchGate:

https://www.researchgate.net/publication/408532718_HiLegalSum_Hybrid_Extractive_Summarization_of_Long_Legal_Texts

## Project Type

Academic Research Project

## Author

**Sruthi Vadapati**

VIT-AP University
Integrated M.Tech – Software Engineering
