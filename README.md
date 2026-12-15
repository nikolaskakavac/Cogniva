# Cogniva

Cogniva is a web application for working with your own documents. You upload a PDF or DOCX file, the system processes its text, and you can then ask questions about it and get answers with cited sources, or generate a summary. It is a practical example of connecting a classic information system with large language models through RAG (Retrieval-Augmented Generation).

The user interface is in Serbian; class names, methods, API endpoints and other technical parts of the code are in English.

## How it works

### Document processing

```text
Upload → text extraction → chunking → embedding generation → storage in PostgreSQL/pgvector
```

PdfPig reads text from PDF files page by page. Open XML SDK reads paragraphs, headings, lists and tables from DOCX files. The extracted text is normalized and split into smaller chunks, so that search later returns only the relevant parts.

An embedding is generated for every chunk and stored in a pgvector column, so the system compares the meaning of texts, not only their exact words. A document moves through the statuses `Uploaded`, `Processing`, `Ready` or `Failed`.

### Asking questions

```text
Question → question embedding → semantic search → relevant chunks → language model → answer with sources
```

The language model never receives the whole document, only the chunks that semantic search found relevant. Answers stay tied to the selected documents, and each answer shows its sources: document name, page and the relevant passage.

### AI summaries

Shorter documents, up to a configurable limit, are summarized in a single model call. Longer documents are grouped into larger sections, each section gets a partial summary, and the partial results are combined into the final summary (map-reduce). This needs far fewer AI calls than summarizing every chunk separately.

## Tech stack

- **Backend:** ASP.NET Core (.NET 8), Entity Framework Core, PostgreSQL, pgvector, JWT authentication, Swagger / OpenAPI
- **Frontend:** React, TypeScript, Vite, React Router, Axios
- **AI:** Ollama with local models, RAG, embeddings, semantic search
- **Documents:** PdfPig (PDF), Open XML SDK (DOCX)
- **Other:** Docker and Docker Compose, xUnit

## Features

- Registration, login and JWT authentication
- PDF and DOCX upload, listing and deletion
- Text extraction, chunking and embedding generation
- Semantic search with pgvector
- Conversations over one or more documents, with saved history
- Source citations for every answer
- AI document summaries
- Retry of a failed AI answer
- Dashboard with a basic overview

Each user can access only their own documents and conversations.

## Project structure

```text
Cogniva/
├── backend/
│   ├── Cogniva.Api/          ASP.NET Core API: models, services, migrations, AI integration
│   ├── Cogniva.Api.Tests/    xUnit tests
│   └── Cogniva.sln
├── frontend/                 React + TypeScript client
├── docker-compose.yml
└── README.md
```

## Running locally

### Prerequisites

- .NET 8 SDK
- Node.js 20 or newer, and pnpm
- PostgreSQL, or Docker with Docker Compose
- Ollama

### PostgreSQL and pgvector

From the project root:

```bash
docker compose up -d postgres
```

PostgreSQL runs on port `5432`. The default development database is `cogniva`, with user `cogniva` and password `cogniva_dev`. Data is kept in a Docker volume. `docker compose down` stops the container; `docker compose down -v` also deletes the data volume.

### Backend

Set the database connection and the JWT secret before the first run:

```bash
dotnet user-secrets set "Database:ConnectionString" "Host=localhost;Port=5432;Database=cogniva;Username=cogniva;Password=cogniva_dev" --project backend/Cogniva.Api
dotnet user-secrets set "Jwt:Secret" "a-local-development-secret-of-at-least-32-characters" --project backend/Cogniva.Api
```

Then restore packages, apply migrations and start the API:

```bash
dotnet restore backend/Cogniva.sln --configfile NuGet.Config
dotnet ef database update --project backend/Cogniva.Api --startup-project backend/Cogniva.Api
dotnet run --project backend/Cogniva.Api
```

The API runs on `http://localhost:5080` by default.

- Health check: `http://localhost:5080/api/health`
- Swagger: `http://localhost:5080/swagger`

### Frontend

```bash
cd frontend
pnpm install
pnpm dev
```

The frontend runs on `http://localhost:5173`. Check the production build with `pnpm build`.

## Ollama and models

The local configuration uses three models:

- `embeddinggemma` creates vector representations of documents and questions
- `qwen3:4b-instruct` generates answers in conversations
- `qwen3:1.7b` generates document summaries

```bash
ollama pull embeddinggemma
ollama pull qwen3:4b-instruct
ollama pull qwen3:1.7b
```

The smaller model is used for summaries because it runs faster on a machine without GPU acceleration. If no separate summary model is set, the chat model is used.

Example configuration:

```bash
dotnet user-secrets set "AI:Provider" "OpenAICompatible" --project backend/Cogniva.Api
dotnet user-secrets set "AI:BaseUrl" "http://localhost:11434/v1/" --project backend/Cogniva.Api
dotnet user-secrets set "AI:EmbeddingModel" "embeddinggemma" --project backend/Cogniva.Api
dotnet user-secrets set "AI:EmbeddingDimensions" "768" --project backend/Cogniva.Api
dotnet user-secrets set "AI:ChatModel" "qwen3:4b-instruct" --project backend/Cogniva.Api
dotnet user-secrets set "AI:SummaryModel" "qwen3:1.7b" --project backend/Cogniva.Api
```

Ollama needs no API key. For a remote OpenAI-compatible service, set the key through `AI:ApiKey`; it is never exposed to the frontend. Changing `ChatModel` or `SummaryModel` needs no reprocessing; changing `EmbeddingModel` or the number of dimensions requires reprocessing documents, because the stored vectors change.

Uploaded files are stored locally in `backend/Cogniva.Api/Storage/uploads`. Only PDF and DOCX files up to 20 MB are accepted.

## Configuration

`.env.example` lists the variables needed for local work, and Docker Compose reads a root `.env` file if present. The frontend uses:

```text
VITE_API_BASE_URL=http://localhost:5080
```

The backend reads configuration from `appsettings.json`, `appsettings.Development.json`, environment variables and .NET User Secrets. Secrets are never stored in source code.

## API

```http
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me

GET    /api/documents
GET    /api/documents/{id}
POST   /api/documents/upload
POST   /api/documents/{id}/process
POST   /api/documents/{id}/summarize
DELETE /api/documents/{id}

POST   /api/conversations
GET    /api/conversations
GET    /api/conversations/{id}
POST   /api/conversations/{id}/messages
POST   /api/conversations/{id}/messages/{messageId}/retry

GET    /api/dashboard
```

The full API can be explored and tested in Swagger while the backend is running.

## Tests

The backend has xUnit tests in `backend/Cogniva.Api.Tests` covering text extraction and chunking, the embedding and LLM clients, the RAG flow and context preparation, direct and map-reduce summaries, and retrying a failed AI answer.

```bash
dotnet test backend/Cogniva.sln
```

## Limitations

- No OCR, so scanned PDFs without a text layer are not supported
- AI processing runs synchronously
- Local models can be slow without GPU acceleration
- Uploaded files are stored on local disk
- No organizations, teams or billing

## Possible improvements

- OCR for scanned documents
- Background processing for documents and AI requests
- Cloud file storage
- Streaming AI answers
- Organizations, teams, roles and permissions
- Support for cloud LLM providers
