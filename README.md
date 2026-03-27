# Retrieval-Augmented Generation (RAG) System

![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue.svg)
![LangChain](https://img.shields.io/badge/LangChain-Integration-brightgreen.svg)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-orange.svg)
![Groq API](https://img.shields.io/badge/Groq-LLaMA_3-purple.svg)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Sentence_Transformers-yellow.svg)
This repository contains a comprehensive set of implementations for a Retrieval-Augmented Generation (RAG) system. Built with **LangChain**, **ChromaDB**, **HuggingFace**, and **Groq (LLaMA 3)**, this project demonstrates various RAG architectures ranging from basic data ingestion and document retrieval to advanced history-aware conversational agents and experimental chunking methodologies.

## Key Features

The project is broken down into distinct scripts, each demonstrating a different aspect of the RAG pipeline:

### Core Pipelines
- **Ingestion Pipeline (`ingestion_pipeline.py`)**: Loads textual data from the `docs/` folder, splits documents into manageable chunks using character splitting, generates vector embeddings via HuggingFace's `all-MiniLM-L6-v2`, and persists the indexing into a local Chroma vector database.
- **Retrieval Pipeline (`retrieval_pipeline.py`)**: Demonstrates a fundamental RAG workflow by taking a user query, retrieving semantically relevant documents from the ChromaDB, and generating a coherent LLM response using the Groq LLaMA-3.1 model.
- **History-Aware Generation (`history_aware_generation.py`)**: Implements an interactive conversational agent that retains chat history. It rewrites follow-up questions to be standalone before performing vector retrieval, enabling natural, context-aware conversations over the ingested documents.

### Experimental Chunking Strategies
- **Semantic Chunking (`semantic_chunking.py`)**: Uses LangChain's `SemanticChunker` to split content intelligently at natural topic boundaries based on embedding similarity metrics (percentiles).
- **Agentic Chunking (`agentic_chunking.py`)**: Instructs the LLM (Groq) to intelligently analyze and delineate logical breakpoints in unstructured text.
- **Recursive Character Splitter (`recursive_character_test_splitter.py`)**: Tests out and demonstrates different separators and splitting behaviors using `RecursiveCharacterTextSplitter` versus standard `CharacterTextSplitter`.

## Prerequisites

- Python 3.9+
- A valid **Groq API Key** for the LLM inferences.

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Install the required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Note: Core requirements include `langchain`, `langchain-huggingface`, `langchain-chroma`, `langchain-groq`, and `sentence-transformers`.)*

3. **Configure Environment Variables:**
   Create a `.env` file in the root of your directory to store your Groq API credentials.
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

## Usage Guide

### 1. Ingest Documents
First, ensure you have `.txt` files in a folder named `docs/` at the root directory. Then, generate the embeddings and create your vector store:
```bash
python ingestion_pipeline.py
```
This will process the documents and create a `db/chroma_db` folder containing the vector database.

### 2. Basic Retrieval Query
Run the basic retrieval script to ask a hardcoded single question against your documents:
```bash
python retrieval_pipeline.py
```

### 3. Interactive History-Aware Chat
Start the interactive CLI chatbot that understands follow-up questions:
```bash
python history_aware_generation.py
```
Type your questions at the prompt and see how responses leverage the document context as well as the chat history. Type `quit` to exit.

### 4. Test Advanced Chunking
You can run any of the chunking scripts independently to observe how text is separated into semantically meaningful blocks.
```bash
python semantic_chunking.py
python agentic_chunking.py
python recursive_character_test_splitter.py
```

## Technologies Used
- **[LangChain](https://langchain.com/)**: Orchestration framework for LLMs and pipelines.
- **[ChromaDB](https://www.trychroma.com/)**: Local vector database for embedding storage.
- **[Groq API](https://groq.com/)**: High-speed inference using LLaMA models.
- **[HuggingFace Sentence Transformers](https://huggingface.co/sentence-transformers)**: Open-source embedding generation (`all-MiniLM-L6-v2`).
