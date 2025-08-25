# Troubleshooting

## Installation Issues

### ModuleNotFoundError
```bash
pip install -r requirements.txt --force-reinstall
```

### Python Version Error
- Ensure Python 3.8+ is installed
- Use `python --version` to check

## API Key Issues

### Invalid OpenAI API Key
- Check `.env` file has correct key format: `sk-...`
- Verify key is active at [[OpenAI Platform](https://platform.openai.com/)](https://platform.openai.com/)
- Remove extra spaces or quotes

### Pinecone Connection Failed
- Verify API key and environment in `.env`
- Check Pinecone index exists
- Create index if missing:
```python
import pinecone
pinecone.init(api_key="your_key", environment="your_env")
pinecone.create_index("docutalk-index", dimension=1536, metric="cosine")
```

## Application Issues

### Streamlit Port Already in Use
```bash
streamlit run app.py --server.port 8502
```

### File Upload Fails
- Check file size (default limit: 10MB)
- Ensure supported format: PDF, DOCX, TXT
- Try different file or smaller size

### Slow Response Times
- Check internet connection
- Verify API rate limits not exceeded
- Try smaller documents first

### Empty or Wrong Responses
- Ensure document was processed successfully
- Rephrase your question
- Check if information exists in uploaded document
- Verify document text is readable (not scanned image)

## Performance Issues

### High Memory Usage
- Process smaller documents
- Restart application periodically
- Check system resources

### Processing Timeouts
- Reduce document size
- Check API service status
- Verify network connection

## Common Fixes

### Clear Cache
```bash
streamlit cache clear
```

### Reset Environment
```bash
pip uninstall -r requirements.txt -y
pip install -r requirements.txt
```

### Check Logs
- Look at terminal output for error messages
- Enable debug mode: `DEBUG=true` in `.env`

## Getting Help
- Check [[FAQ]] for common questions
- Report issues on [[GitHub](https://github.com/mustafa-ayyub/DocuTalk-AI/issues)](https://github.com/mustafa-ayyub/DocuTalk-AI/issues)
- Review error messages carefully before reporting