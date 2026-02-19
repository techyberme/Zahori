# RAG Lab - Retrieval Augmented Generation

A comprehensive educational lab for learning and experimenting with Retrieval Augmented Generation (RAG) systems. This project is designed for master's students to understand RAG architecture, implement different retrieval strategies, and evaluate system performance.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Start](#quick-start)
- [Typical Workflow](#typical-workflow)
- [Setup](#setup)
- [Configuration](#configuration)
- [Usage](#usage)
  - [1. Document Ingestion](#1-document-ingestion)
  - [2. Create Evaluation Dataset](#2-create-evaluation-dataset)
  - [3. Run Evaluation](#3-run-evaluation)
  - [4. Interactive Q&A (Optional)](#4-interactive-qa-optional)
  - [5. Download ArXiv Papers (Optional)](#5-download-arxiv-papers-optional)
- [Project Structure](#project-structure)
- [Key Concepts](#key-concepts)
  - [Chunking Strategies](#chunking-strategies)
  - [Retrieval Methods](#retrieval-methods)
  - [Evaluation Metrics](#evaluation-metrics)
- [Files Generated](#files-generated)
- [Development](#development)

## Overview

This RAG lab implements a complete pipeline for building and evaluating Retrieval Augmented Generation systems. It covers the entire workflow from document ingestion to answer generation and evaluation, with support for multiple retrieval strategies and comprehensive metrics.

**Key Learning Objectives:**
- Understand RAG architecture and components
- Experiment with different chunking strategies
- Compare dense, sparse, and hybrid retrieval methods
- Evaluate RAG system performance using LLM-as-a-Judge
- Analyze trade-offs between retrieval quality and computational cost

## Features

### Document Processing
- **Multiple chunking strategies**: Fixed-size, recursive, and semantic chunking
- **PDF support**: Extract and process PDF documents
- **Batch processing**: Efficient embedding generation with progress tracking
- **ChromaDB integration**: Vector storage with automatic batching

### Retrieval Methods
- **Dense retrieval**: Semantic search using embeddings (Azure OpenAI)
- **Sparse retrieval**: Keyword-based search using BM25
- **Hybrid retrieval**: Weighted fusion using Reciprocal Rank Fusion (RRF)
- **Reranking**: Cross-encoder models available (code present, not yet integrated into pipeline)

### Evaluation
- **Faithfulness**: Measures answer grounding in retrieved context
- **Answer Relevance**: Evaluates how well answers address queries
- **Context Relevance**: Assesses retrieval quality
- **LLM-as-a-Judge**: Structured evaluation using Groq
- **Detailed reports**: JSON output with per-query scores and reasoning

### Observability
- **LangFuse integration**: Trace all LLM calls and RAG operations
- **Cost tracking**: Monitor API usage and costs
- **Performance monitoring**: Track latency and success rates

## Quick Start

```bash
# 1. Setup
cp .env.example .env
# Edit .env with your credentials

# 2. Install dependencies
uv sync

# 3. Ingest documents
uv run python -m src.cli.ingest

# 4. Create evaluation dataset (small sample for testing)
uv run python -m src.cli.create_eval_dataset -n 10

# 5. Run evaluation
uv run python -m src.cli.evaluate
```

## Typical Workflow

The standard workflow for this lab follows three main steps:

```
┌─────────────────┐
│  1. INGEST      │  Process documents and build vector store
│                 │  → uv run python -m src.cli.ingest
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  2. CREATE      │  Generate evaluation dataset
│     DATASET     │  → uv run python -m src.cli.create_eval_dataset -n 10
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3. EVALUATE    │  Run comprehensive evaluation
│                 │  → uv run python -m src.cli.evaluate
└─────────────────┘
```

**Optional:**
- **Interactive Q&A**: Manually test the system (`uv run python -m src.cli.qa`)
- **Download Papers**: Get documents from ArXiv (`uv run python -m src.cli.download_arxiv`)

**Important Note on Evaluation Dataset Size:**
When creating the evaluation dataset, use `-n 10` or similar small numbers (5-10) to generate a manageable evaluation set. Evaluation is the bottleneck - each query requires multiple LLM calls (generation + 3 metrics), making full evaluations time-consuming and costly. Start small, validate your configuration, then scale up if needed.

## Setup

### Prerequisites
- Python 3.12 or higher
- [uv](https://github.com/astral-sh/uv) package manager
- Groq account with API access (LLM generation + evaluation)
- Azure OpenAI account with API access (embeddings)
- LangFuse account (free tier available at https://cloud.langfuse.com)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd rag-lab-iap
   ```

2. **Install dependencies:**
   ```bash
   uv sync
   ```

   This will create a virtual environment and install all dependencies automatically.

3. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```

   Edit `.env` with your credentials (see Configuration section below).

4. **Add your documents:**
   Place PDF files in `data/raw/` or use the ArXiv downloader.

## Configuration

All configuration is managed through environment variables in the `.env` file:

### Groq LLM
```bash
GROQ_API_KEY=your-groq-api-key-here
GROQ_BASE_URL=https://api.groq.com/openai/v1
GROQ_MODEL_NAME=llama-3.1-70b-versatile
# Optional (defaults to GROQ_MODEL_NAME)
# GROQ_JUDGE_MODEL_NAME=llama-3.1-70b-versatile
```

### Azure OpenAI Embeddings
```bash
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-azure-api-key-here
AZURE_OPENAI_API_VERSION=2025-03-01-preview
AZURE_OPENAI_EMBEDDING_DEPLOYMENT_NAME=text-embedding-3-large
```

### LangFuse (Observability)
```bash
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
LANGFUSE_BASE_URL=https://cloud.langfuse.com
```

### Retrieval Configuration
```bash
# Number of results from each retriever
RETRIEVAL_DENSE_TOP_K=20
RETRIEVAL_SPARSE_TOP_K=20
RETRIEVAL_HYBRID_FINAL_TOP_K=10

# Reranking (not yet integrated)
RERANK_TOP_K=5
RERANKER_MODEL_NAME=cross-encoder/ms-marco-MiniLM-L-6-v2

# Hybrid search weights
HYBRID_SEARCH_DENSE_WEIGHT=0.7
HYBRID_SEARCH_SPARSE_WEIGHT=0.3
```

### Ingestion Configuration
```bash
INGESTION_DATA_DIR=./data/raw
INGESTION_FILE_PATTERN=**/*.pdf
INGESTION_CHUNK_STRATEGY=fixed  # Options: fixed, recursive, semantic
INGESTION_CHUNK_SIZE=1000
INGESTION_CHUNK_OVERLAP=200
INGESTION_SIMILARITY_THRESHOLD=0.65  # For semantic chunking
INGESTION_SAVE_PROCESSED=true
INGESTION_PROCESSED_DIR=./data/processed
```

### Generation Configuration
```bash
GENERATION_TEMPERATURE=0.0
```

**Note on Reasoning Models:** The system automatically detects reasoning models (o1, o3, gpt-5) and skips the temperature parameter, as these models don't support it.

## Usage

### 1. Document Ingestion

Process and index documents into the vector store:

```bash
uv run python -m src.cli.ingest
```

**What it does:**
1. Loads PDF documents from `data/raw/`
2. Splits them into chunks using configured strategy
3. Generates embeddings for each chunk (with progress bar)
4. Stores chunks in ChromaDB vector store
5. Optionally saves processed chunks to `data/processed/chunks.json` (for debugging)

**Output:**
```
Found 50 files to process
Chunker: FixedSizeChunker

Step 1: Loading and chunking documents...
Processing documents: 100%|████████████████| 50/50

✓ Created 5,234 chunks

Step 2: Saving processed chunks...
✓ Saved to data/processed

Step 3: Generating embeddings for 5,234 chunks...
Generating embeddings: 100%|████████████████| 21/21

✓ Generated 5,234 embeddings

Step 4: Storing in vector database...
✓ Stored 5,234 chunks in vector database
Ingestion complete!
```

**Chunking Strategies:**
- **fixed**: Simple fixed-size chunks with overlap (fastest)
- **recursive**: Respects document structure (balanced)
- **semantic**: Uses embedding similarity (most coherent, slowest)

### 2. Create Evaluation Dataset

Generate a dataset of questions and answers for evaluation:

```bash
# Create small evaluation set (recommended for testing)
uv run python -m src.cli.create_eval_dataset -n 10

# Create from specific queries file
uv run python -m src.cli.create_eval_dataset \
    --queries-file evaluations/my_queries.json \
    --output-file evaluations/my_examples.json \
    -n 5

# Use all queries (can be expensive!)
uv run python -m src.cli.create_eval_dataset
```

**Parameters:**
- `-n, --num-questions`: Number of questions to sample (default: all)
  - **Recommended**: Start with 5-10 for testing
  - Evaluation is expensive (4 LLM calls per question)
- `--queries-file`: Path to input queries JSON (default: `evaluations/evaluation_queries.json`)
- `--output-file`: Path to output examples JSON (default: `evaluations/evaluation_examples.json`)
- `--seed`: Random seed for reproducible sampling

**What it does:**
1. Loads queries from the queries file
2. Randomly samples `-n` queries (if specified)
3. For each query:
   - Runs through RAG pipeline
   - Retrieves relevant chunks
   - Generates answer
   - Saves query + answer + contexts
4. Writes to output file for evaluation

**Output:**
```
Creating evaluation dataset...
Loaded 50 queries from evaluations/evaluation_queries.json
Processing 10 randomly sampled queries...

Processing queries: 100%|████████████████| 10/10

✓ Created 10 evaluation examples
✓ Saved to evaluations/evaluation_examples.json
```

**Why limit the number?**
Evaluation is the bottleneck. Each example requires:
- 1 LLM call for generation
- 3 LLM calls for evaluation metrics (faithfulness, answer relevance, context relevance)
- Total: 4 LLM calls per query × 10 queries = 40 LLM calls

Start with 5-10 examples to validate your configuration, then scale up for comprehensive evaluation.

### 3. Run Evaluation

Evaluate RAG system performance:

```bash
# Evaluate using default examples file
uv run python -m src.cli.evaluate

# Evaluate specific examples
uv run python -m src.cli.evaluate \
    --examples-file evaluations/my_examples.json \
    --output-dir evaluations/my_results
```

**Parameters:**
- `--examples-file`: Path to evaluation examples JSON (default: `evaluations/evaluation_examples.json`)
- `--output-dir`: Directory for output reports (default: `evaluations/results`)

**What it does:**
1. Loads evaluation examples
2. For each example, evaluates:
   - **Faithfulness**: Is answer grounded in context?
   - **Answer Relevance**: Does answer address question?
   - **Context Relevance**: Is retrieved context useful?
3. Generates comprehensive report with:
   - Summary table with average/min/max scores
   - Per-query detailed results
   - LLM reasoning for each score

**Output:**
```
Evaluating RAG System
Loaded 10 evaluation examples

Evaluating examples: 100%|████████████████| 10/10

Evaluation Summary
┏━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━┓
┃ Metric                 ┃ Average Score ┃   Min ┃   Max ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━┩
│ FaithfulnessMetric     │         0.949 │ 0.000 │ 1.000 │
│ AnswerRelevanceMetric  │         0.799 │ 0.000 │ 1.000 │
│ ContextRelevanceMetric │         0.482 │ 0.000 │ 0.925 │
└────────────────────────┴───────────────┴───────┴───────┘

✓ Evaluation complete!
✓ Report saved to evaluations/results/evaluation_20250110_193052.json
```

**Understanding the metrics:**
- **Faithfulness** (0.949): 94.9% of claims are supported by context - very good!
- **Answer Relevance** (0.799): Answers are quite relevant to questions
- **Context Relevance** (0.482): Retrieved contexts have room for improvement

### 4. Interactive Q&A (Optional)

Launch an interactive Q&A interface for manual testing:

```bash
uv run python -m src.cli.qa
```

**Purpose:**
This is a complementary tool for manual exploration and debugging. The primary workflow is automated evaluation, but Q&A is useful for:
- Testing specific edge cases
- Demonstrating the system
- Understanding how retrieval works
- Quick validation before running full evaluation

**Features:**
- Ask questions about your documents
- View retrieved sources with scores
- See which chunks were used
- Each query is independent (no conversation memory)

**Commands:**
- `/help` - Show available commands
- `/clear` - Clear the screen
- `/exit` - Exit the Q&A system

**Example session:**
```
╭───────────────────────────────────────────╮
│ RAG Q&A System                            │
│                                           │
│ Ask questions about the documents         │
│ in the knowledge base.                    │
│                                           │
│ Note: Each query is independent - there   │
│ is no conversation memory.                │
│                                           │
│ Type /help for available commands,        │
│ or /exit to quit.                         │
╰───────────────────────────────────────────╯

You: What is retrieval augmented generation?

Assistant
╭───────────────────────────────────────────╮
│ Retrieval Augmented Generation (RAG) is   │
│ a technique that combines information      │
│ retrieval with text generation...         │
╰───────────────────────────────────────────╯

Sources:
┏━━━━┳━━━━━━━━┳━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┓
┃ #  ┃  Score ┃ Text             ┃ Source       ┃
┡━━━━╇━━━━━━━━╇━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━┩
│ 1  │  0.234 │ RAG is a method… │ paper.pdf    │
│ 2  │  0.256 │ The technique…   │ paper2.pdf   │
└────┴────────┴──────────────────┴──────────────┘
```

### 5. Download ArXiv Papers (Optional)

Download research papers from ArXiv:

```bash
uv run python -m src.cli.download_arxiv \
    --query "retrieval augmented generation" \
    --max-results 10 \
    --output-dir data/raw
```

**Parameters:**
- `--query`: ArXiv search query (required)
- `--max-results`: Maximum number of papers to download (required)
- `--output-dir`: Output directory for PDFs (default: `data/raw`)

**What it does:**
1. Searches ArXiv for papers matching the query
2. Downloads up to `max-results` papers as PDFs
3. Saves to output directory
4. Skips papers that already exist

**Example output:**
```
Downloading ArXiv Papers
Query: retrieval augmented generation
Max Results: 10

⠋ Searching ArXiv...
Found 10 papers

Downloading papers...
✓ Downloaded: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks
✓ Downloaded: In-Context Retrieval-Augmented Language Models
...

✓ Downloaded 10 papers to data/raw
```

## Project Structure

```
rag-lab-iap/
├── src/
│   ├── cli/                    # Command-line interfaces
│   │   ├── create_eval_dataset.py  # Generate evaluation dataset
│   │   ├── download_arxiv.py       # Download ArXiv papers
│   │   ├── evaluate.py             # Run evaluation
│   │   ├── ingest.py               # Document ingestion
│   │   └── qa.py                   # Interactive Q&A
│   ├── config.py              # Configuration management
│   ├── evaluation/            # Evaluation metrics and LLM judge
│   │   ├── evaluator.py           # Evaluation orchestrator
│   │   ├── llm_judge.py           # LLM-as-a-Judge implementation
│   │   └── metrics.py             # Faithfulness, relevance metrics
│   ├── generation/            # RAG answer generation
│   │   └── rag.py                 # RAG pipeline
│   ├── ingestion/             # Document processing
│   │   ├── chunkers.py            # Chunking strategies
│   │   ├── loaders.py             # Document loaders (PDF)
│   │   └── pipeline.py            # Ingestion orchestrator
│   ├── models/                # Model wrappers
│   │   └── embedding_model.py     # Azure OpenAI embeddings
│   ├── observability/         # Tracing and monitoring
│   │   └── langfuse_client.py     # LangFuse configuration
│   ├── retrieval/             # Retrieval implementations
│   │   ├── fusion.py              # Reciprocal Rank Fusion
│   │   ├── reranker.py            # Cross-encoder reranking (not integrated)
│   │   ├── retrievers.py          # Dense, sparse, hybrid retrievers
│   │   └── types.py               # Retriever protocol
│   ├── storage/               # Vector store
│   │   └── vector_store.py        # ChromaDB wrapper
│   └── utils.py               # Shared utilities
├── data/
│   ├── raw/                   # Raw PDF documents
│   └── processed/             # Processed chunks (debug only)
│       └── chunks.json            # JSON export of all chunks
├── evaluations/
│   ├── evaluation_queries.json     # Input queries
│   ├── evaluation_examples.json    # Generated examples (query+answer+context)
│   └── results/               # Evaluation reports
│       └── evaluation_*.json      # Timestamped reports
├── chroma_db/                 # ChromaDB persistence (vector store)
├── .env                       # Configuration (not in git)
├── .env.example              # Configuration template
├── pyproject.toml            # Project dependencies
└── README.md                 # This file
```

## Key Concepts

### Chunking Strategies

Text is split into chunks before embedding. Strategy choice affects retrieval quality:

**1. Fixed-Size Chunking** (`fixed`)
- Splits text into fixed-size chunks with overlap
- Simple and predictable
- May break semantic coherence
- **Best for**: Quick setup, consistent chunk sizes
- **Parameters**:
  - `INGESTION_CHUNK_SIZE`: Characters per chunk
  - `INGESTION_CHUNK_OVERLAP`: Overlap between chunks

**2. Recursive Chunking** (`recursive`)
- Respects document structure (paragraphs, sentences)
- Tries to split at natural boundaries
- More semantically coherent than fixed-size
- **Best for**: Well-structured documents
- **Parameters**: Same as fixed-size

**3. Semantic Chunking** (`semantic`)
- Uses embedding similarity between consecutive sentences
- Creates chunks based on semantic coherence
- Most computationally expensive (requires embeddings)
- **Best for**: Maximum semantic coherence, academic papers
- **Parameters**:
  - `INGESTION_CHUNK_SIZE`: Maximum chunk size
  - `INGESTION_SIMILARITY_THRESHOLD`: Similarity threshold (0-1)

**Trade-offs:**
- Fixed: Fast, simple, may break context
- Recursive: Balanced, respects structure
- Semantic: Best coherence, slowest, requires embeddings

### Retrieval Methods

**1. Dense Retrieval**
- Uses semantic embeddings for similarity search
- Captures meaning beyond exact keyword matches
- Requires embedding model (Azure OpenAI)
- **Best for**: Semantic similarity, conceptual questions
- **Cost**: Embedding generation + vector search

**2. Sparse Retrieval (BM25)**
- Keyword-based search using TF-IDF
- Fast and doesn't require embeddings
- Good for exact term matching
- **Best for**: Specific terms, named entities
- **Cost**: Very low (no API calls)

**3. Hybrid Retrieval**
- Combines dense and sparse using Reciprocal Rank Fusion (RRF)
- Gets benefits of both approaches
- Configurable weights for each method
- **Best for**: Robust retrieval across query types
- **Cost**: Both dense and sparse combined

**Configuration:**
```bash
RETRIEVAL_DENSE_TOP_K=20      # Results from dense retriever
RETRIEVAL_SPARSE_TOP_K=20     # Results from sparse retriever
RETRIEVAL_HYBRID_FINAL_TOP_K=10  # Final results after fusion
HYBRID_SEARCH_DENSE_WEIGHT=0.7
HYBRID_SEARCH_SPARSE_WEIGHT=0.3
```

**Trade-offs:**
- More initial results (20) → Better recall, higher latency
- Fewer final results (10) → Lower cost, may miss context
- Higher dense weight → Better semantic matching
- Higher sparse weight → Better keyword matching

**Note on Reranking:**
Reranker code exists in `src/retrieval/reranker.py` but is not yet integrated into the pipeline. Future versions will add reranking as an optional post-retrieval step using cross-encoder models.

### Evaluation Metrics

All metrics use LLM-as-a-Judge for evaluation, providing structured scores and reasoning.

**1. Faithfulness**
- **Question**: Is the answer grounded in the retrieved context?
- **Process**:
  1. Extract all factual claims from the answer
  2. Verify each claim against the retrieved contexts
  3. Count supported vs unsupported claims
- **Score**: (number of supported claims) / (total number of claims)
- **Range**: 0.0 to 1.0
- **Interpretation**:
  - 1.0 = All claims supported by context (perfect grounding)
  - 0.5 = Half the claims lack support
  - 0.0 = No claims supported (complete hallucination)

**2. Answer Relevance**
- **Question**: Does the answer address the user's query?
- **Process**: LLM judges how well answer addresses question on 1-5 scale, normalized to 0-1
- **Score**: (LLM score - 1) / 4
- **Range**: 0.0 to 1.0
- **Interpretation**:
  - 1.0 = Directly and completely addresses question
  - 0.75 = Addresses question with minor gaps
  - 0.5 = Partially addresses question
  - 0.0 = Completely irrelevant

**3. Context Relevance**
- **Question**: Is the retrieved context useful for answering?
- **Process**:
  1. Evaluate each context chunk's relevance to query (1-5 scale)
  2. Average across all chunks
  3. Normalize to 0-1
- **Score**: average((score - 1) / 4) across all contexts
- **Range**: 0.0 to 1.0
- **Interpretation**:
  - 1.0 = All contexts highly relevant
  - 0.5 = Contexts somewhat relevant
  - 0.0 = No relevant contexts retrieved

**Understanding Combined Results:**

| Faithfulness | Context Rel | Answer Rel | Interpretation |
|-------------|-------------|-----------|----------------|
| High | High | High | Well-performing system |
| High | Low | High | Conservative system, poor retrieval |
| Low | High | Low | Hallucination despite good retrieval |
| Low | Low | Low | System needs improvement across board |

**Example from real evaluation:**
```
Faithfulness: 0.949  → System rarely hallucinates
Answer Rel:   0.799  → Answers are quite relevant
Context Rel:  0.482  → Retrieval quality could improve
```
**Diagnosis**: System is trustworthy (high faithfulness) and gives relevant answers, but retrieval is bringing in some irrelevant context. Consider:
- Adjusting retrieval parameters (top-k values)
- Changing chunking strategy
- Adding reranking

## Files Generated

Understanding what files are created and their purpose:

### During Ingestion

**`data/processed/chunks.json`** (Optional, controlled by `INGESTION_SAVE_PROCESSED`)
- **Purpose**: Debug file to inspect chunking results
- **Contents**: All chunks with their text, metadata, and indices
- **Use case**:
  - Validate chunking strategy is working correctly
  - Check chunk sizes and overlap
  - Inspect what text ended up in each chunk
- **Note**: Not used during retrieval - chunks are in ChromaDB. This is purely for debugging.

**`chroma_db/`** (Automatic)
- **Purpose**: ChromaDB vector store persistence
- **Contents**: Vector embeddings and metadata for all chunks
- **Use case**: This is what the retrieval system actually uses
- **Note**: Binary format, not human-readable

### During Evaluation Dataset Creation

**`evaluations/evaluation_examples.json`**
- **Purpose**: Evaluation dataset with queries, answers, and contexts
- **Contents**:
  ```json
  [
    {
      "query": "What is RAG?",
      "answer": "RAG is...",
      "contexts": ["chunk1...", "chunk2..."]
    }
  ]
  ```
- **Use case**: Input for evaluation
- **Note**: This is the file you evaluate

### During Evaluation

**`evaluations/results/evaluation_TIMESTAMP.json`**
- **Purpose**: Comprehensive evaluation report
- **Contents**:
  ```json
  {
    "timestamp": "2025-01-10T19:30:52",
    "summary": {
      "FaithfulnessMetric": {"average": 0.949, "min": 0.0, "max": 1.0}
    },
    "results": [
      {
        "query": "What is RAG?",
        "metrics": {
          "faithfulness": {"score": 0.95, "reasoning": "..."}
        }
      }
    ]
  }
  ```
- **Use case**:
  - Analyze overall system performance
  - Debug individual queries
  - Compare different configurations
- **Note**: Timestamped to keep history

## Development

### Code Structure

The codebase follows clean architecture principles:

- **CLI layer** (`src/cli/`): Entry points, argument parsing
- **Application layer** (`src/generation/`, `src/evaluation/`): Business logic
- **Domain layer** (`src/retrieval/`, `src/ingestion/`): Core RAG components
- **Infrastructure layer** (`src/storage/`, `src/models/`): External services

### Key Design Decisions

**1. Single-Turn Q&A**
- Each query is independent (no conversation memory)
- Simplifies evaluation - metrics assume single-turn interactions
- Easier to understand and debug
- Suitable for learning RAG fundamentals

**2. Granular Top-K Configuration**
- Separate top-k for dense, sparse, and hybrid retrieval
- Allows experimentation with different retrieval depths
- Example: Retrieve 20 from each method, return top 10 after fusion

**3. Automatic Reasoning Model Detection**
- Detects reasoning models (o1, o3, gpt-5) automatically
- Skips temperature parameter for these models
- No configuration changes needed when switching models

**4. Automatic Batching**
- ChromaDB batch size limits handled transparently (max 5461)
- Embedding generation batched with progress tracking
- Prevents API errors with large document collections

**5. Evaluation as Primary Workflow**
- Automated evaluation with structured metrics
- Reproducible and comparable results
- Q&A interface is secondary (manual testing only)

### Adding New Components

**New Chunking Strategy:**
1. Extend `Chunker` abstract class in `src/ingestion/chunkers.py`
2. Implement `chunk()` method returning `list[Chunk]`
3. Add to chunker factory in `src/cli/ingest.py`

**New Retrieval Method:**
1. Extend `Retriever` protocol in `src/retrieval/types.py`
2. Implement `search(query: str) -> list[SearchResult]` method
3. Add to retriever configuration in CLI scripts

**New Evaluation Metric:**
1. Extend `Metric` class in `src/evaluation/metrics.py`
2. Implement `evaluate(query, answer, contexts) -> EvaluationResult`
3. Add LLM prompts with structured output (Pydantic models)
4. Add to evaluator in `src/evaluation/evaluator.py`

### Common Issues

**ChromaDB batch size error:**
- Handled automatically by vector store
- Batches large ingestions into chunks of 5000

**LangFuse timeout during ingestion:**
- Reduce trace volume by removing `@observe` decorators
- Current configuration minimizes tracing during embedding generation

**Module not found when debugging:**
- Ensure `PYTHONPATH` is set in VS Code launch configuration
- Already configured in `.vscode/launch.json`

**Temperature error with reasoning models:**
- Handled automatically
- System detects o1, o3, gpt-5 models and skips temperature

## Contributing

This is an educational project for master's students. Contributions welcome:
- Improving documentation and learning materials
- Adding new chunking or retrieval strategies
- Implementing additional evaluation metrics
- Performance optimizations

## License

[Add your license here]

## Acknowledgments

Built with:
- [ChromaDB](https://www.trychroma.com/) - Vector database
- [LangFuse](https://langfuse.com/) - LLM observability
- [Groq](https://groq.com/) - LLM generation and evaluation
- [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service) - Embeddings
- [sentence-transformers](https://www.sbert.net/) - Cross-encoder models
- [Rich](https://github.com/Textualize/rich) - Beautiful terminal output

## Support

For questions or issues:
1. Check this documentation
2. Review LangFuse traces for debugging
3. Inspect `data/processed/chunks.json` to validate chunking
4. Review evaluation reports in `evaluations/results/`
5. Contact course instructors

---

**Happy Learning! 🚀**
