# Mini RAG Chatbot using PDF, FAISS and FLAN-T5

## Overview

This project implements a simple Retrieval-Augmented Generation (RAG) chatbot.

The chatbot:

1. Reads a PDF document
2. Extracts text
3. Splits text into chunks
4. Generates embeddings using Sentence Transformers
5. Stores embeddings in FAISS
6. Retrieves relevant chunks for a user question
7. Uses FLAN-T5 to generate answers from retrieved context

## Technologies Used

* Python
* PyPDF
* Sentence Transformers
* FAISS
* Hugging Face Transformers
* FLAN-T5

## Project Workflow

PDF → Text Extraction → Chunking → Embeddings → FAISS Index → Retrieval → Answer Generation

## Example

Question:
What is supervised learning?

Answer:
Supervised learning is a machine learning approach that learns a mapping from inputs to outputs using labeled training examples.

## Future Improvements

* Better chunking with overlap
* Use larger LLMs
* Streamlit UI
* Multiple PDF support
* Conversation memory
