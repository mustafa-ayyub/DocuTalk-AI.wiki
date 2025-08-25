# API Documentation

## Base URL
```
https://api.docutalk-ai.com/v1
```

## Authentication
```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

## Endpoints

### Upload Document
```http
POST /documents/upload
```
**Request:**
```json
{
  "file": "base64_encoded_content",
  "filename": "document.pdf",
  "category": "health"
}
```
**Response:**
```json
{
  "document_id": "doc_12345",
  "status": "processing"
}
```

### Query Documents
```http
POST /queries
```
**Request:**
```json
{
  "query": "What are the main symptoms?",
  "document_ids": ["doc_12345"],
  "max_results": 3
}
```
**Response:**
```json
{
  "answer": "The main symptoms include...",
  "sources": [{
    "document_id": "doc_12345",
    "page_number": 5,
    "text_snippet": "Relevant text..."
  }]
}
```

### List Documents
```http
GET /documents
```
**Response:**
```json
{
  "documents": [{
    "document_id": "doc_12345",
    "filename": "document.pdf",
    "status": "completed"
  }]
}
```

### Get User Info
```http
GET /user
```
**Response:**
```json
{
  "queries_remaining": 45,
  "plan": "basic"
}
```

## Error Codes
- `200`: Success
- `400`: Bad Request
- `401`: Unauthorized
- `429`: Rate Limited
- `500`: Server Error

## Rate Limits
- Basic Plan: 60 requests/month
- Premium Plan: 1000 requests/month