# RAG Pipeline: Question Answering over PDF Documents

09/2025 – 03/2026

> This repository documents the project. The source code is not included.

## Overview

An end-to-end retrieval-augmented generation (RAG) pipeline that answers questions about the content of PDF documents. Documents are parsed, split into chunks, embedded and stored in a vector database; at question time, the most relevant chunks are retrieved and passed to a language model as context.

## What I did

**Built:** an end-to-end RAG pipeline for answering questions over PDF documents, covering PDF parsing with PyMuPDF, recursive text chunking and semantic retrieval.

**Implemented:** semantic search with 384-dimensional Sentence-Transformer embeddings stored in a ChromaDB vector database, using top-k cosine-similarity retrieval with an adjustable relevance threshold.

**Designed:** modular embedding and vector-store components so that embedding models and vector databases can be swapped without changing the pipeline; tested locally on a small multi-document corpus.

## Pipeline

PDF → PyMuPDF text extraction → recursive chunking → Sentence-Transformer embeddings (384-d) → ChromaDB → top-k retrieval with score threshold → LLM answer

## Tech stack

Python · LangChain · Sentence-Transformers · ChromaDB · PyMuPDF
