# ChatTube

> Chat with YouTube videos. Ask questions in plain language and get answers grounded in the video transcripts, with clickable **timestamps** that jump to the exact moment in the video.

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-6DB33F?logo=springboot)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas%20Vector%20Search-47A248?logo=mongodb)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?logo=google)

ChatTube is a full-stack **Retrieval-Augmented Generation (RAG)** application. You create a chat session, add one or more YouTube links to it, and ask questions. The backend fetches each video's transcript, splits it into chunks, embeds them with Google Gemini, and stores them in MongoDB Atlas. When you ask a question, the most relevant transcript chunks (and relevant past conversation) are retrieved with vector search and passed to Gemini, which answers using only that context and cites the video segments it used.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Data Model](#data-model)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Using the App](#using-the-app)
- [API Reference](#api-reference)
- [Configuration Reference](#configuration-reference)
- [Troubleshooting](#troubleshooting)
- [Challenges Faced](#challenges-faced)
- [Known Limitations](#known-limitations)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Features

- **Chat sessions**: group related videos into a session and ask questions across all of them at once.
- **Transcript RAG**: transcripts are chunked, embedded, and retrieved by semantic similarity for every question.
- **Timestamped answers**: each answer lists the video segments (`videoId`, `startTime`, `endTime`) it was based on. In the UI these appear as buttons that open the YouTube video at that exact second.
- **Conversation memory**: past questions *and* past answers are embedded and searched, so follow-ups like "What did I ask earlier?" or "Explain that last point again" work.
- **Smart source selection**: the prompt tells the model whether to answer from the transcript, the chat history, or both.
- **JWT authentication**: register and log in, then use a stateless bearer token for every API call. Passwords are hashed with BCrypt.
- **Per-user isolation**: every vector search is pre-filtered by `userId` and `chatSessionId`, and video/session endpoints check ownership.
- **Prompt-injection guard**: transcripts and chat history are treated as reference material only; only the current user's question is followed as an instruction.
- **Strict JSON output**: the model returns a fixed `{ response, timestamps }` schema that the backend deserializes directly.

---

## Tech Stack

| Layer       | Technology                                                                   |
| ----------- | ---------------------------------------------------------------------------- |
| Frontend    | React 19, Vite 8, React Router 6, Tailwind CSS 4                             |
| Backend     | Java 21, Spring Boot 4, Spring Security, Spring Data MongoDB, Lombok         |
| Auth        | JWT (`jjwt` 0.12), BCrypt password hashing                                   |
| Database    | MongoDB Atlas with Atlas Vector Search                                       |
| Embeddings  | Google Gemini `gemini-embedding-2` (768 dimensions) via `google-genai`       |
| LLM         | Google Gemini `gemini-3.5-flash-lite` via `google-genai`                     |
| Transcripts | [Supadata](https://supadata.ai) transcript API                               |
| Build tools | Maven (wrapper included), npm                                                |

---

## Architecture

```
┌─────────────────────┐        HTTP + JWT         ┌──────────────────────────────┐
│  React frontend     │ ────────────────────────► │  Spring Boot backend (:8080) │
│  (Vite, :5173)      │ ◄──────────────────────── │                              │
└─────────────────────┘      JSON responses       │  Controllers                 │
                                                  │   └─ Services                │
                                                  │       ├─ RAG (embed, search, │
                                                  │       │   generate)          │
                                                  │       └─ Repositories        │
                                                  └──────┬─────────┬─────────┬───┘
                                                         │         │         │
                                          ┌──────────────┘         │         └──────────────┐
                                          ▼                        ▼                        ▼
                                ┌──────────────────┐   ┌──────────────────────┐   ┌──────────────────┐
                                │  Supadata API    │   │  Google Gemini API   │   │  MongoDB Atlas   │
                                │  (transcripts)   │   │  (embeddings + LLM)  │   │  (+ Vector Search)│
                                └──────────────────┘   └──────────────────────┘   └──────────────────┘
```

---

## How It Works

```
                 ───────────────────── Ingestion ─────────────────────
YouTube links ─► Supadata transcript ─► chunk (50 segments) ─► Gemini embedding ─► MongoDB (video_chunks)

                 ────────────────────── Question ──────────────────────
Question ─► Gemini embedding ─┬─► vector search: video_chunks   ─┐
                              └─► vector search: ChatHistory    ─┴─► prompt ─► Gemini ─► { response, timestamps }
                                                                                              │
                                                              saved to ChatHistory (with embeddings)
```

### 1. Ingestion (adding videos)

1. The user submits one or more YouTube links to a chat session.
2. The backend extracts the 11-character YouTube video ID (standard, short `youtu.be`, and embed URLs are supported) and saves a `Video` document.
3. The transcript is fetched from Supadata. Each transcript segment has `text`, `offset`, and `duration` (in milliseconds).
4. Segments are grouped **50 at a time** into a chunk. Each chunk keeps its `startTime` (first segment's offset) and `endTime` (last segment's offset + duration).
5. Each chunk's text is embedded with `gemini-embedding-2` into a **768-dimension** vector and stored in the `video_chunks` collection along with `userId` and `chatSessionId`.

### 2. Retrieval (asking a question)

1. The question is embedded with the same embedding model.
2. `VideoChunkSimilaritySearch` runs `$vectorSearch` on `video_chunks` (index `vector_index`, `numCandidates: 50`, `limit: 10`), filtered by the user and session.
3. `ChatHistorySimilaritySearch` runs two `$vectorSearch` queries on `ChatHistory` (index `chat_vector_index`): one against past question embeddings and one against past answer embeddings, then merges the results.

### 3. Generation

1. The retrieved chunks and chat history are inserted into the template in `backend/src/main/resources/prompt.txt`.
2. Gemini (`gemini-3.5-flash-lite`) returns strict JSON with a `response` string and a `timestamps` list of the chunks it actually used.
3. The backend deserializes it into an `LLMResponse` object.

### 4. Memory

The question, the answer, both embeddings, and the timestamps are saved to `ChatHistory`, so later questions can draw on the conversation and the frontend can reload the full chat.

---

## Project Structure

```
ChatTube/
├── backend/                          # Spring Boot REST API
│   ├── pom.xml
│   ├── mvnw, mvnw.cmd                # Maven wrapper
│   └── src/main/
│       ├── java/com/chat/backend/
│       │   ├── BackendApplication.java
│       │   ├── RAG/
│       │   │   ├── EmbeddingService.java            # Gemini embeddings (768-d)
│       │   │   ├── LLMService.java                  # Loads prompt.txt, calls Gemini
│       │   │   ├── VideoChunkSimilaritySearch.java  # $vectorSearch on video_chunks
│       │   │   └── ChatHistorySimilaritySearch.java # $vectorSearch on ChatHistory
│       │   ├── controllers/      # UserController, ChatSessionController,
│       │   │                     # VideoLinksController, ChatController
│       │   ├── services/         # UserService, ChatSessionService,
│       │   │                     # VideoLinksService (ingestion), ChatService (RAG flow)
│       │   ├── entities/         # User, ChatSession, Video, VideoChunk, ChatHistory
│       │   ├── repositories/     # Spring Data MongoDB repositories
│       │   ├── filters/          # JWTAuthenticationFilter (login), JwtValidationFilter
│       │   ├── configs/          # SecurityConfig, CorsConfig
│       │   ├── utils/            # JWTUtil, JwtAuthenticationToken, JWTAuthenticationProvider
│       │   └── DTO/              # Request/response and search-result objects
│       └── resources/
│           ├── application.properties
│           └── prompt.txt        # RAG prompt template
└── frontend/                         # React + Vite single-page app
    ├── package.json
    └── src/
        ├── App.jsx               # Routes
        ├── ProtectedRoute.jsx    # Redirects to /login if the token is missing/invalid
        ├── Pages/                # Home, Login, Register, ChatSessions, Chat, SharedLayout
        └── Components/           # Navbar, Footer, Videos, CreateChatSession,
                                  # UserQuestion, RequestResponse
```

---

## Data Model

All data lives in the `YoutubeVideoRAG` MongoDB database.

| Collection     | Entity        | Key fields                                                                                                                   |
| -------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `user`         | `User`        | `username` (unique), `password` (BCrypt hash), `role`                                                                        |
| `chat_session` | `ChatSession` | `sessionName`, `user` (reference)                                                                                            |
| `Video`        | `Video`       | `youtubeVideoId`, `youtubeVideoUrl`, `user` (reference), `chatSession` (reference)                                           |
| `video_chunks` | `VideoChunk`  | `video` (reference), `chunkIndex`, `startTime`, `endTime` (ms), `text`, `embedding` (768-d), `userId`, `chatSessionId`       |
| `ChatHistory`  | `ChatHistory` | `userQuestion`, `userQuestionEmbedding`, `LLMResponse`, `LLMResponseEmbedding`, `timestamps`, `userId`, `chatSessionId`, `createdAt` |

---

## Prerequisites

- **Java 21** (no separate Maven install needed; the Maven wrapper is included)
- **Node.js 18+** and npm
- A **MongoDB Atlas** cluster (Vector Search is an Atlas feature, so a local MongoDB won't work)
- A **Google Gemini API key** from [Google AI Studio](https://aistudio.google.com/)
- A **Supadata API key** from [supadata.ai](https://supadata.ai)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ashay-patil/ChatTube.git
cd ChatTube
```

### 2. Set up MongoDB Atlas

1. Create a cluster and a database user.
2. Allow your IP address under **Network Access**.
3. Update the connection string in `backend/src/main/resources/application.properties` to point at your own cluster (the host part, `cluster0.xxxxx.mongodb.net`):

   ```properties
   spring.mongodb.uri=mongodb+srv://${DB_USER}:${DB_USER_PASSWORD}@<your-cluster-host>/YoutubeVideoRAG?appName=Cluster0
   spring.mongodb.database=YoutubeVideoRAG
   ```

4. Create the two Atlas Vector Search indexes below on the `YoutubeVideoRAG` database (Atlas UI → **Search & Vector Search** → **Create Index** → **JSON Editor**). The collections are created automatically the first time data is written, so you may need to add a video once, or create the collections manually, before creating the indexes.

**`vector_index`** on the `video_chunks` collection:

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 768,
      "similarity": "cosine"
    },
    { "type": "filter", "path": "userId" },
    { "type": "filter", "path": "chatSessionId" }
  ]
}
```

**`chat_vector_index`** on the `ChatHistory` collection:

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "userQuestionEmbedding",
      "numDimensions": 768,
      "similarity": "cosine"
    },
    {
      "type": "vector",
      "path": "LLMResponseEmbedding",
      "numDimensions": 768,
      "similarity": "cosine"
    },
    { "type": "filter", "path": "userId" },
    { "type": "filter", "path": "chatSessionId" }
  ]
}
```

### 3. Run the backend

Set the required environment variables (see [Configuration Reference](#configuration-reference)):

```bash
export DB_USER="your-atlas-username"
export DB_USER_PASSWORD="your-atlas-password"
export GEMINI_API_KEY="your-gemini-api-key"
export SUPADATA_API_KEY="your-supadata-api-key"
export SECRET_KEY="a-long-random-string-of-at-least-32-characters"
```

Then start the server:

```bash
cd backend
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

The API starts on `http://localhost:8080`.

> **Tip:** if you run from IntelliJ IDEA, add the same variables under **Run → Edit Configurations → Environment variables**.

### 4. Run the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The app runs on `http://localhost:5173`, which is the origin allowed by the backend's CORS configuration.

Other frontend scripts:

| Command           | Description                       |
| ----------------- | --------------------------------- |
| `npm run dev`     | Start the Vite dev server         |
| `npm run build`   | Build for production into `dist/` |
| `npm run preview` | Preview the production build      |
| `npm run lint`    | Run ESLint                        |

---

## Using the App

1. Open `http://localhost:5173` and **register** a new account, then **log in**.
2. Go to **Chat Sessions** and create a new session (for example, "Machine Learning Lectures").
3. Open the session and **add one or more YouTube links**. Wait for ingestion to finish; long videos take longer because every chunk is embedded.
4. **Ask a question** about the videos, for example *"What does the speaker say about gradient descent?"*
5. The answer appears with **Video References** buttons such as `03:15 - 05:40`. Click one to open the YouTube video at that timestamp in a new tab.
6. Ask follow-ups or questions about the conversation itself, such as *"What have I asked so far?"*

### Frontend routes

| Route                    | Page          | Protected |
| ------------------------ | ------------- | --------- |
| `/`                      | Home          | No        |
| `/register`              | Register      | No        |
| `/login`                 | Login         | No        |
| `/chat-sessions`         | Chat Sessions | Yes       |
| `/chat/:chatSessionId`   | Chat          | Yes       |

The JWT is stored in `localStorage` under the key `token` and sent as the `Authorization` header on every request.

---

## API Reference

Base URL: `http://localhost:8080`

All endpoints except `/auth/register` and `/generate-token` require an `Authorization: Bearer <token>` header.

| Method | Endpoint                                    | Description                                                        |
| ------ | ------------------------------------------- | ------------------------------------------------------------------ |
| `POST` | `/auth/register`                            | Register a new user                                                |
| `POST` | `/generate-token`                           | Log in; the JWT is returned in the `Authorization` response header |
| `GET`  | `/auth/get-profile`                         | Get the current user                                               |
| `POST` | `/chat-session/create-chat-session`         | Create a chat session                                              |
| `GET`  | `/chat-session/get-chat-sessions`           | List the user's chat sessions                                      |
| `POST` | `/api/upload-youtube-videos?chatSessionId=` | Add YouTube links to a session (transcribe, chunk, embed, store)   |
| `GET`  | `/api/get-videos?chatSessionId=`            | List videos in a session                                           |
| `GET`  | `/api/get-video?videoId=`                   | Get a single video                                                 |
| `POST` | `/api/ask-question?chatSessionId=`          | Ask a question; returns `{ response, timestamps }`                 |
| `GET`  | `/api/get-all-chats?chatSessionId=`         | Get the full chat history of a session, oldest first               |

### Example requests

**Register**

```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "secret123"}'
```

Returns `200 User Registered Successfully`, or `409` if the username already exists.

**Log in** (the token is in the response headers)

```bash
curl -i -X POST http://localhost:8080/generate-token \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "secret123"}'
# Authorization: Bearer eyJhbGciOi...
```

Tokens are valid for **800 minutes**.

**Create a chat session**

```bash
curl -X POST http://localhost:8080/chat-session/create-chat-session \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"sessionName": "ML Lectures"}'
```

**Add videos to a session**

```bash
curl -X POST "http://localhost:8080/api/upload-youtube-videos?chatSessionId=<sessionId>" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"youtubeLinks": ["https://www.youtube.com/watch?v=dQw4w9WgXcQ"]}'
```

**Ask a question**

```bash
curl -X POST "http://localhost:8080/api/ask-question?chatSessionId=<sessionId>" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '"What is the main topic of the video?"'
```

### Example answer payload

```json
{
  "response": "The speaker explains that ...",
  "timestamps": [
    { "videoId": "<video id>", "startTime": 12345, "endTime": 67890 }
  ]
}
```

`videoId` is the MongoDB ID of the `Video` document (use `/api/get-video` to get its YouTube URL). `startTime` and `endTime` are in **milliseconds**.

---

## Configuration Reference

### Environment variables (backend)

| Variable           | Required | Description                                                                 |
| ------------------ | -------- | --------------------------------------------------------------------------- |
| `DB_USER`          | Yes      | MongoDB Atlas username                                                      |
| `DB_USER_PASSWORD` | Yes      | MongoDB Atlas password                                                      |
| `GEMINI_API_KEY`   | Yes      | Google Gemini API key (embeddings and answer generation)                    |
| `SUPADATA_API_KEY` | Yes      | Supadata API key (transcript fetching)                                      |
| `SECRET_KEY`       | Yes      | Secret used to sign JWTs (HMAC-SHA; use a long random string, 32+ characters) |

Never commit real keys. `.env` files are already ignored by `backend/.gitignore`.

### Tunable values in code

| Setting                      | Value                   | Location                                              |
| ---------------------------- | ----------------------- | ----------------------------------------------------- |
| Segments per chunk           | 50                      | `services/VideoLinksService.java`                     |
| Embedding model / dimensions | `gemini-embedding-2` / 768 | `RAG/EmbeddingService.java`                        |
| Generation model             | `gemini-3.5-flash-lite` | `RAG/LLMService.java`                                 |
| Vector search candidates / limit | 50 / 10             | `RAG/VideoChunkSimilaritySearch.java`, `RAG/ChatHistorySimilaritySearch.java` |
| JWT expiry                   | 800 minutes             | `filters/JWTAuthenticationFilter.java`                |
| Allowed CORS origin          | `http://localhost:5173` | `configs/CorsConfig.java`                             |
| Frontend API base URL        | `http://localhost:8080` | Hard-coded in `fetch` calls under `frontend/src`      |
| Prompt template              | —                       | `backend/src/main/resources/prompt.txt`               |

If you change the embedding dimensions, update `numDimensions` in both Atlas indexes and re-ingest your videos.

---

## Troubleshooting

| Problem | Likely cause and fix |
| ------- | -------------------- |
| App fails to start with `Could not resolve placeholder 'GEMINI_API_KEY'` (or another variable) | The environment variable isn't set in the shell or IDE run configuration that starts the backend. |
| Can't connect to MongoDB | Check `DB_USER` / `DB_USER_PASSWORD`, the cluster host in `application.properties`, and that your IP is allowed in Atlas Network Access. |
| Questions return empty or generic answers | The Atlas vector indexes are missing, have the wrong name, or the wrong number of dimensions. Index names must be exactly `vector_index` and `chat_vector_index`. |
| `$vectorSearch` error about filter fields | `userId` and `chatSessionId` must be declared as `filter` fields in both indexes. |
| CORS errors in the browser | The frontend must run on `http://localhost:5173`, or you need to add your origin in `CorsConfig.java`. |
| Adding a video fails | The video may have no captions, the link may be invalid, or the Supadata key/quota may be exhausted. |
| Redirected to login repeatedly | The token has expired (800 minutes) or `SECRET_KEY` changed since it was issued. Log in again. |
| Timestamp buttons don't open | Allow pop-ups for `localhost:5173`. |

---

## Challenges Faced

**1. Getting reliable, structured output from the LLM**
The frontend needs both an answer and clickable timestamps, so the model has to return strict JSON. Free-form replies, Markdown fences, or extra fields would break parsing.
_Solution:_ `prompt.txt` defines an exact output schema (`response` and `timestamps`) with explicit rules for each case, and the backend deserializes the result straight into an `LLMResponse` object.

**2. Preventing hallucinated or irrelevant timestamps**
A high similarity score doesn't mean a retrieved chunk actually answers the question, and chat history has no timestamps at all.
_Solution:_ the prompt tells the model to ignore chunks that don't help, to list only the chunks it actually used, and never to generate timestamps from chat history.

**3. Deciding where an answer should come from**
Some questions are about the video, some are about the conversation ("What did I ask earlier?"), and some need both.
_Solution:_ the chat history is embedded and searched alongside the transcript chunks, and the prompt includes source-selection rules so the model picks chat history, transcript, or both.

**4. Searching past answers as well as past questions**
Matching only on the user's earlier questions misses follow-ups that relate to what the assistant said.
_Solution:_ each chat turn stores two embeddings (question and answer), and `ChatHistorySimilaritySearch` runs a vector search on each and merges the results.

**5. Chunking transcripts sensibly**
Transcript segments are only a few words long, which is too little context for good retrieval.
_Solution:_ segments are grouped 50 at a time into chunks, each keeping its start and end time so answers can link back to the exact moment in the video.

**6. Keeping each user's data isolated**
Vector search runs across a shared collection, so one user's chunks or chats must never leak into another's results.
_Solution:_ every `$vectorSearch` pre-filters on `userId` and `chatSessionId`, which also requires those fields to be declared as filter fields in the Atlas indexes.

**7. Prompt injection through transcripts**
Video transcripts are untrusted text and could contain instructions aimed at the AI.
_Solution:_ the prompt has a security rule that treats transcripts and chat history as reference material only, so only the current user question is followed.

**8. Custom stateless JWT authentication**
Spring Security's defaults are session-based, but this API is stateless and used by a separate frontend.
_Solution:_ custom filters handle login (`/generate-token`) and token validation, sessions are disabled, passwords are hashed with BCrypt, and CORS is configured for the frontend origin.

**9. Slow, synchronous ingestion**
Adding videos means fetching a transcript and generating an embedding for every chunk, all inside a single request, so long videos take a while.
_Current state:_ this works but blocks the request, which is why asynchronous ingestion is listed under Future Improvements.

---

## Known Limitations

- Ingestion is synchronous, so adding long videos can take a while and blocks the request.
- Only videos with transcripts available through Supadata can be added.
- The backend URL and CORS origin are hard-coded for local development.
- Errors are surfaced as generic server errors; there is no global exception handler yet.
- There are no automated tests beyond the default Spring context test.

---

## Future Improvements

- Stream responses instead of waiting for the full answer
- Process video ingestion asynchronously, with progress feedback
- Move the API base URL and CORS origin into environment configuration
- Add unit and integration tests for the ingestion and retrieval pipeline
- Dockerize the application (backend, frontend, and a `docker-compose` setup)
- Replace `System.out` with SLF4J logging
- Add a global exception handler with consistent error responses
- Support deleting videos and chat sessions

---

## Author

**Aditya Patil**

If you find this project useful, consider giving it a ⭐ on [GitHub](https://github.com/ashay-patil/ChatTube).
