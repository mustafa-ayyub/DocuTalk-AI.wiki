# Developer Guide

## Development Setup

### Prerequisites
- Python 3.8+
- Git
- Virtual environment tool

### Local Setup
```bash
git clone https://github.com/mustafa-ayyub/DocuTalk-AI.git
cd DocuTalk-AI
python -m venv docutalk-env
source docutalk-env/bin/activate  # Windows: docutalk-env\Scripts\activate
pip install -r requirements.txt
```

### Environment Config
Create `.env` file:
```env
OPENAI_API_KEY=your_key
PINECONE_API_KEY=your_key
PINECONE_ENVIRONMENT=your_env
DEBUG=true
```

## Project Structure
```
DocuTalk-AI/
├── app.py                 # Main Streamlit app
├── requirements.txt       # Dependencies
├── src/                   # Source code
│   ├── auth/             # Authentication
│   ├── document/         # Document processing
│   ├── embeddings/       # Embedding generation
│   ├── query/            # Query processing
│   └── storage/          # Storage interfaces
└── tests/                # Test suite
```

## Code Standards
- Follow PEP 8
- Use type hints
- Maximum line length: 88 characters
- Document all public functions

## Testing
```bash
# Run tests
pytest

# With coverage
pytest --cov=src
```

## Contributing
1. Fork repository
2. Create feature branch: `git checkout -b feature/your-feature`
3. Make changes and test
4. Commit: `git commit -m "Add feature"`
5. Push and create Pull Request

## Key Components

### Document Processing
```python
def process_document(file_path: str) -> Dict[str, Any]:
    # Extract text → Clean → Chunk → Generate embeddings → Store
    pass
```

### Query Processing
```python
def process_query(query: str) -> Dict[str, Any]:
    # Generate query embedding → Search vectors → Get context → LLM response
    pass
```

## Running Locally
```bash
streamlit run app.py
```
Access at: `http://localhost:8501`