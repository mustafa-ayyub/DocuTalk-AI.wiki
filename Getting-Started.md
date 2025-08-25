# Getting Started

## Prerequisites
- Python 3.8+
- Git
- OpenAI API key
- Pinecone API key

## Installation

### 1. Clone Repository
```bash
git clone https://github.com/mustafa-ayyub/DocuTalk-AI.git
cd DocuTalk-AI
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Environment Setup
Create `.env` file:
```env
OPENAI_API_KEY=your_openai_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENVIRONMENT=your_pinecone_environment
```

### 4. Run Application
```bash
streamlit run app.py
```
Access at: `http://localhost:8501`

## First Usage
1. Upload a document (PDF, DOCX, TXT)
2. Wait for processing to complete
3. Ask questions in the chat interface
4. View AI responses with source references

## Live Demo
No installation needed: [https://docutalk-ai.streamlit.app/](https://docutalk-ai.streamlit.app/)

## Common Issues
- **ModuleNotFoundError**: Run `pip install -r requirements.txt`
- **Invalid API Key**: Check your `.env` file for correct keys
- **Port in use**: Use `streamlit run app.py --server.port 8502`