# RAG Comparative Analysis

A comparative study of different **chunking strategies, embedding models, and retrieval techniques** for Retrieval-Augmented Generation (RAG) systems.

## Overview

Retrieval-Augmented Generation (RAG) improves the relevance of responses from Large Language Models (LLMs) by retrieving information from an external knowledge source.

The performance of a RAG system depends significantly on how documents are divided into chunks, how those chunks are represented as embeddings, and how relevant information is retrieved for a given query.

This project investigates these components through systematic experimentation using Java Programming lecture notes as the knowledge source.

The objective is to identify how different combinations of chunking, embedding, and retrieval methods influence retrieval quality, semantic relevance, and execution time.

## Project Objectives

- Compare different document chunking strategies.
- Evaluate multiple embedding models.
- Compare dense, sparse, hybrid, and cross-encoder retrieval techniques.
- Analyze semantic similarity between retrieved chunks and expected answers.
- Evaluate retrieval performance using a curated question-answer dataset.
- Identify suitable configurations for building an efficient RAG pipeline.

## Knowledge Source

The experiments use Java Programming lecture notes in PDF format.

| Attribute | Details |
|---|---|
| Document | Java Programming lecture notes |
| Total pages | 115 |
| Total extracted characters | 152,784 |
| Evaluation questions | 21 |

**Note:** The original PDF is not included in this repository. Users must provide their own copy of the document and ensure they have permission to use it.

## Project Structure

```text
rag-comparative-analysis/
│
├── app/
│   ├── chunking/
│   ├── embeddings/
│   ├── evaluation/
│   ├── ingestion/
│   ├── retrieval/
│   └── vectorstore/
│
├── configs/
│
├── data/
│   ├── chunking_results/
│   ├── embedding_results/
│   ├── evaluation/
│   └── retrieval_results/
│
├── notebooks/
│   ├── 01_document_processing.ipynb
│   ├── 02_evaluation_dataset.ipynb
│   ├── 03_chunking_experiments.ipynb
│   ├── 04_embedding_experiments.ipynb
│   ├── 05_retrieval_experiments.ipynb
│   ├── 06_comparative_analysis.ipynb
│   └── 07_final_analysis.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Experimental Methodology

### 1. Document Processing

The Java PDF is processed to extract text from individual pages.

The extracted content is prepared for subsequent chunking experiments.

### 2. Chunking Strategies

Three chunking strategies are evaluated.

| Strategy | Description | Configuration |
|---|---|---|
| Fixed-size | Divides text into chunks of a predefined size | Chunk size: 500, overlap: 100 |
| Recursive | Splits text using hierarchical separators | Chunk size: 500, overlap: 100 |
| Semantic | Groups semantically related sentences using embedding similarity | Similarity-based boundary detection |

#### Chunking Results

| Strategy | Total Chunks | Average Length |
|---|---:|---:|
| Fixed-size | 382 | 499.70 |
| Recursive | 436 | 384.22 |
| Semantic | 475 | 320.50 |

The results help analyze how chunk size and semantic coherence influence retrieval.

### 3. Embedding Models

Three embedding models are compared.

| Model | Model Identifier | Embedding Dimensions |
|---|---|---:|
| MiniLM | `sentence-transformers/all-MiniLM-L6-v2` | 384 |
| MPNet | `sentence-transformers/all-mpnet-base-v2` | 768 |
| BGE | `BAAI/bge-small-en-v1.5` | 384 |

The generated embeddings represent document chunks and evaluation questions in vector space.

For BGE, the query representation uses the retrieval instruction prefix:

`Represent this sentence for searching relevant passages: `

The experiments compare embedding behavior across all three chunking strategies.

### 4. Vector Database

**ChromaDB** is used as the vector database for storing and retrieving embeddings.

- Persistent vector storage.
- Cosine similarity-based dense retrieval.
- Separate collections for different chunking and embedding combinations.
- Top-3 retrieval for evaluation.

### 5. Retrieval Techniques

Four retrieval approaches are evaluated.

| Retrieval Method | Description |
|---|---|
| Dense Retrieval | Retrieves chunks using embedding-based cosine similarity |
| BM25 | Sparse keyword-based retrieval using term relevance |
| Hybrid RRF | Combines dense and BM25 rankings using Reciprocal Rank Fusion |
| Cross-Encoder | Scores query-chunk pairs directly for relevance |

**Hybrid RRF configuration:**
- Dense retrieval: Top-20 candidates.
- BM25 retrieval: Top-20 candidates.
- Reciprocal Rank Fusion constant: 60.
- Final retrieved results: Top-3.

The cross-encoder uses `cross-encoder/ms-marco-MiniLM-L-6-v2`.

### 6. Evaluation Dataset

A curated evaluation dataset containing 21 questions is used consistently across the experiments.

Each evaluation question contains:

- Question ID
- User question
- Expected answer
- Expected source pages
- Expected topic
- Expected keywords

The same evaluation dataset is used to maintain consistency when comparing chunking, embedding, and retrieval configurations.

## Evaluation Methodology

The project evaluates retrieval performance using quantitative and qualitative analysis.

### 1. Semantic Similarity

The model `cross-encoder/stsb-roberta-large` is used to calculate semantic similarity between retrieved chunks and expected answers.

The analysis considers:
- Average Top-1 similarity.
- Average Top-3 similarity.
- Similarity distribution across configurations.

**Important:** Semantic similarity is a measure of textual similarity, not a direct measure of factual correctness or answer relevance.

### 2. Page-Based Retrieval Evaluation

Retrieved source pages are compared against the expected source pages in the evaluation dataset.

The following metrics are used:

| Metric | Purpose |
|---|---|
| MRR | Measures the ranking position of the first relevant result |
| Hit@3 | Checks whether at least one relevant result appears in the top three |
| NDCG@3 | Evaluates the ranking quality of the top-three results |
| Precision@3 | Measures the proportion of the top-three results matching expected pages |
| Page Recall@3 | Measures expected-page coverage across the top-three retrieved results |

Page-based relevance is determined using overlap between expected and retrieved source pages.

### 3. Execution Time

Retrieval duration is recorded to understand the computational cost of different retrieval techniques.

The timing comparisons should be interpreted according to the measured pipeline stage. For example, dense retrieval timing excludes query embedding generation, and cross-encoder timing excludes model loading.

### 4. Qualitative Analysis

Retrieved chunks are also examined against expected answers to understand:

- Whether the retrieved content addresses the question.
- Whether the information is contextually relevant.
- Whether the retrieved chunks contain sufficient information to answer the question.
- How different retrieval methods affect the quality of retrieved context.

## Experimental Scale

The retrieval experiments cover:

| Retrieval Method | Configurations | Questions | Total Experiments |
|---|---:|---:|---:|
| Dense | 9 | 21 | 189 |
| BM25 | 3 | 21 | 63 |
| Hybrid RRF | 9 | 21 | 189 |
| Cross-Encoder | 3 | 21 | 63 |
| **Total** | **24** | **21** | **504** |

Each experiment retrieves the top three chunks for evaluation.

## Repository Results

The repository includes CSV outputs from the experiments:

- `chunking_statistics.csv` – Chunking statistics.
- `embedding_comparison_results.csv` – Embedding model comparison.
- `minilm_embedding_results.csv` – MiniLM results.
- `mpnet_embedding_results.csv` – MPNet results.
- `bge_embedding_results.csv` – BGE results.
- `bm25_performance_summary.csv` – BM25 performance summary.
- `semantic_comparison_results.csv` – Semantic similarity comparison.
- `unified_relevance_judgments.csv` – Unified page-based relevance judgments.
- `final_comparative_analysis.csv` – Consolidated comparative analysis.

## Technologies Used

- **Programming Language:** Python
- **Development Environment:** VS Code, Jupyter Notebook
- **Text Processing:** PyMuPDF, NLTK
- **Embeddings:** Sentence Transformers
- **Embedding Models:** MiniLM, MPNet, BGE
- **Vector Database:** ChromaDB
- **Retrieval:** BM25, Dense Retrieval, Reciprocal Rank Fusion, Cross-Encoder
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Sneha-2k3/rag-comparative-analysis.git

cd rag-comparative-analysis
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Linux or WSL:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Provide the Source PDF

Place your permitted Java Programming PDF inside:

```text
data/raw/
```

The source document and generated intermediate data are excluded from Git tracking through `.gitignore`.

### 5. Run the Notebooks

Open the project in VS Code and execute the notebooks in the following order:

1. `01_document_processing.ipynb`
2. `02_evaluation_dataset.ipynb`
3. `03_chunking_experiments.ipynb`
4. `04_embedding_experiments.ipynb`
5. `05_retrieval_experiments.ipynb`
6. `06_comparative_analysis.ipynb`
7. `07_final_analysis.ipynb`

Execute the notebooks sequentially because later experiments depend on outputs generated by earlier stages.

## Key Takeaways

This project provides an experimental comparison of how chunking strategies, embedding models, and retrieval techniques influence RAG retrieval performance.

It highlights the trade-offs between semantic similarity, page-based relevance, ranking quality, and execution time.

Rather than assuming that one retrieval configuration is universally optimal, the experiments provide evidence to help select suitable components based on the requirements of a RAG application.

## Future Enhancements

- Implement a complete modular RAG pipeline.
- Expose ingestion and retrieval functionality through FastAPI.
- Integrate LLM-based answer generation.
- Add source-grounded citations to generated responses.
- Expand the evaluation dataset with additional domains and questions.
- Evaluate end-to-end RAG response quality.

## Author

**Sneha Sivakumar**

GitHub: [Sneha-2k3](https://github.com/Sneha-2k3)

---

*This project was developed as a comparative experimentation study of Retrieval-Augmented Generation components.*