# Architecture

## System Overview

DocuTalk-AI uses a modular architecture with separate layers for frontend, processing, storage, and AI services.

## Components

### Frontend Layer
- **Streamlit App**: Main web interface
- **File Upload**: Document upload handler
- **Chat Interface**: Query and response display

### Processing Layer
- **Document Parser**: Extract text from files
- **Text Chunker**: Split documents into segments
- **Embedding Generator**: Create vector embeddings

### Storage Layer
- **Pinecone**: Vector database for embeddings
- **Firebase**: User authentication and management

### AI Layer
- **OpenAI GPT**: Response generation
- **OpenAI Embeddings**: Text-to-vector conversion
- **LangChain**: Orchestration and prompt management

## Data Flow

### Document Upload
```
Upload → Text Extraction → Chunking → Embedding Generation → Vector Storage
```

### Query Processing
```
User Query → Query Embedding → Vector Search → Context Retrieval → LLM Response
```

## Key Design Principles
- **Scalable**: Handles large document collections
- **Modular**: Independent components for easy maintenance
- **Secure**: User data isolation and encrypted transmission
- **Efficient**: Optimized for fast query processing