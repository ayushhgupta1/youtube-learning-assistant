# youtube-learning-assistant

An AI-powered Retrieval-Augmented Generation (RAG) system that transforms YouTube videos into a queryable knowledge base, enabling semantic search, timestamp-aware answers, and automated learning workflows.

Repository: https://github.com/ayushhgupta1/youtube-learning-assistant

---

## Overview

Learning from long YouTube videos is inefficient:

- Difficult to search specific concepts
- Time-consuming to revise
- Lack of structured notes

This project builds an AI assistant for YouTube learning that allows users to:

- Ask questions from videos
- Retrieve exact timestamps
- Generate notes and summaries
- Learn across entire playlists

---

## Architecture

```mermaid
flowchart TD
    A[YouTube URL] --> B[Transcript Extraction]
    B --> C[Chunking]
    C --> D[Embeddings]
    D --> E[Vector DB]
    E --> F[Retriever]
    F --> G[LLM]
    G --> H[Chat Interface]
```

---

## Tech Stack

| Component              | Tools Used                  |
|------------------------|-----------------------------|
| Transcript Extraction  | youtube-transcript-api      |
| Embeddings             | BGE / Instructor            |
| Vector Database        | FAISS / Chroma              |
| LLM                    | Llama3 / Mistral            |
| Backend                | FastAPI                     |
| Frontend               | Streamlit                   |

---

## Features

### Core Capabilities

- Semantic question answering over video transcripts
- Context-aware retrieval using embeddings
- Conversational chat interface

---

## Advanced Features

### Timestamp Retrieval

- Returns exact moments from videos
- Example: `"Explained at 1:24:11"`
- Uses metadata: `video_id`, `start_time`

---

### Multi-Video Querying

- Query across entire playlists
- Unified knowledge from multiple videos

---

### Smart Notes Generator

- Concise notes
- Revision summaries
- Flashcards

---

## Topic Graph

```mermaid
graph TD
    T[Transformers] --> A[Attention]
    T --> P[Positional Encoding]
    T --> D[Decoder]
```

---

## Development Roadmap

### Phase 1: Single Video Question Answering

- Input: One YouTube video
- Output: Answer questions using transcript

---

### Phase 2: Playlist-Level Retrieval

- Query across multiple videos
- Build unified vector database

---

### Phase 3: Timestamp Citations

- Return answers with exact timestamps
- Improves explainability and trust

---

### Phase 4: Notes and Summaries

- Generate structured notes
- Create revision-ready summaries



## Example Use Cases

- "Explain attention mechanism from this course"  

- "Summarize this lecture"  

- "Give revision notes for transformers"  

- "Where is backpropagation explained?"  
