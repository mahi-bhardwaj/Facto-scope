# 📰 News Agent

An AI-powered News Agent built using **Spring Boot**, **MongoDB**, and **Google Gemini AI** that retrieves, stores, verifies, and answers questions about news articles using Retrieval-Augmented Generation (RAG).

The system automatically ingests news from external sources, stores it in MongoDB, performs semantic search, and generates context-aware responses with citations.

---

## Features

- AI-powered conversational news assistant
- News ingestion from external News APIs
- Automatic scheduled news updates
- News verification using Gemini AI
- Intent classification
- Context-aware chat
- Semantic vector search
- Session-based conversations
- Citation support
- MongoDB storage
- REST APIs

---

## Tech Stack

### Backend

- Java 17
- Spring Boot 3
- Spring Web
- Spring Data MongoDB
- Maven

### AI

- Google Gemini API
- Ollama (optional local LLM support)

### Database

- MongoDB

### Other Libraries

- JSoup
- Lombok

---

## Project Structure

```
src
 ├── controller
 │    ├── ChatController
 │    ├── NewsController
 │    └── IngestionController
 │
 ├── service
 │    ├── ChatAgentService
 │    ├── NewsService
 │    ├── VerifyAgentService
 │    ├── IntentAgentService
 │    ├── VectorSearchService
 │    ├── EmbeddingsService
 │    ├── GeminiLLMService
 │    ├── OllamaLLMService
 │    └── SessionService
 │
 ├── repository
 │
 ├── dto
 │
 ├── models
 │
 └── scheduler
```

---

## Architecture

```
            News API
                │
                ▼
      News Ingestion Service
                │
                ▼
           MongoDB Database
                │
                ▼
        Vector Search Service
                │
                ▼
      Google Gemini / Ollama
                │
                ▼
        REST API Responses
```

---

## Main Features

### News Ingestion

- Fetches latest news from external APIs
- Stores news in MongoDB
- Scheduled automatic updates

### Chat Agent

- Answers user questions
- Maintains conversation history
- Retrieves relevant news before generating responses

### Verification Agent

- Verifies claims against stored news
- Returns evidence with citations

### Intent Detection

Detects user intent such as:

- General chat
- News search
- Fact verification

---

## REST APIs

### Chat

```
POST /chat
```

Chat with the AI assistant.

---

### News

```
GET /news
```

Retrieve stored news articles.

---

### Verify

```
POST /verify
```

Verify a claim using stored news.

---

### Ingestion

```
POST /ingest
```

Trigger manual news ingestion.

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/news-agent.git
```

---

### Move into project

```bash
cd news-agent
```

---

### Install dependencies

```bash
mvn clean install
```

---

### Run application

```bash
mvn spring-boot:run
```

---

## Configuration

Configure the following values in your `application.properties`:

```properties
spring.data.mongodb.uri=YOUR_MONGODB_URI

gemini.api.key=YOUR_GEMINI_API_KEY

news.api.key=YOUR_NEWS_API_KEY

ollama.base.url=http://localhost:11434
```

---

## Future Improvements

- Web interface
- User authentication
- Streaming AI responses
- Better semantic embeddings
- Multi-language support
- News summarization
- Docker deployment

---

## Author

Developed as a Minor Project using Spring Boot, MongoDB, and Google Gemini AI.
