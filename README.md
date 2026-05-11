# n8n RAG Agent (Google Gemini + Supabase + Postgres Memory)

## Introduction
This project implements a Retrieval-Augmented Generation (RAG) agent inside **n8n**. It combines:
- **Google Gemini** (embeddings + chat)
- **Supabase Vector Store** for semantic search
- **Postgres Chat Memory** for persistent conversation history

The workflow supports:
- A chat-triggered agent that answers user messages using retrieved document context
- Document ingestion from **Google Drive** (PDF/binary files) into Supabase via Gemini embeddings

## Overview
The workflow enables:

- **Chat-triggered AI agent** that responds to user messages
- **Document ingestion** from **Google Drive** (via “Download file” node)
- **Vector storage in Supabase** for semantic retrieval
- **Embeddings generation** using Google Gemini
- **Persistent memory** in Postgres to maintain chat continuity

## Architecture

![RAG Architecture](../Artitecture%20/RAG.jpeg)

Workflow nodes (as defined in `RAG AGENT.json`):


| Node (name) | Purpose |
|---|---|
| **When clicking ‘Execute workflow’** (Manual Trigger) | Starts ingestion manually |
| **Download file** (Google Drive) | Downloads a file from Google Drive (PDF/binary) |
| **Default Data Loader** | Converts the binary file into documents suitable for embedding |
| **Supabase Vector Store** | Inserts embeddings into the Supabase `documents` table |
| **Embeddings Google Gemini** | Generates embeddings using `models/gemini-embedding-001` |
| **AI Agent1** | Orchestrates tool use + chat response |
| **When chat message received** (Chat Trigger) | Starts the agent on user messages |
| **Google Gemini Chat Model** | Produces the generative chat response |
| **Supabase Vector Store1** | Retrieval tool for the agent (retrieve-as-tool) |
| **Postgres Chat Memory** | Stores conversation history for continuity |

### Data flow

**Ingestion path (manual):**
1. Manual Trigger → **Download file**
2. **Default Data Loader** converts the downloaded binary to documents
3. **Embeddings Google Gemini** creates embeddings
4. **Supabase Vector Store** inserts vectors into Supabase (`documents` table)

**Chat path (runtime):**
1. **When chat message received** triggers the workflow
2. **AI Agent1** uses:
   - **Google Gemini Chat Model** for the response
   - **Supabase Vector Store1** as a retrieval tool
   - **Postgres Chat Memory** for conversation history

## Configuration

### 1 Google Drive credentials
- Configure OAuth2 credentials for the **Google Drive OAuth2 API** used by the **Download file** node.
- Update the `fileId` in the **Download file** node to the Drive file you want to ingest.

### 2 Supabase setup (Vector storage)
- Create a Supabase project.
- Ensure a table exists for vector storage named **`documents`**.
- Configure Supabase credentials in:
  - **Supabase Vector Store** (insert pipeline)
  - **Supabase Vector Store1** (retrieval-as-tool)

### 3 Google Gemini API credentials
- Configure Google Gemini credentials for:
  - **Embeddings Google Gemini** (embedding model: `models/gemini-embedding-001`)
  - **Google Gemini Chat Model** (chat model node)

### 4 Postgres setup (Chat memory)
- Create a Postgres database.
- Configure the **Postgres account** credentials in the **Postgres Chat Memory** node.
- Confirm the schema required by n8n’s Postgres chat memory integration is available.

## Usage

1. **Ingest documents** (manual)
   - Run the workflow using **When clicking ‘Execute workflow’**.
   - This downloads the configured Google Drive file and stores embeddings in Supabase.

2. **Chat with the agent**
   - Use the **When chat message received** trigger to send user messages to the workflow.
   - The agent retrieves relevant chunks from Supabase and responds with Gemini.

3. **Conversation continuity**
   - **Postgres Chat Memory** maintains chat history so the agent can reference earlier context.

## Future Improvements
- Support multiple vector stores (e.g., Pinecone, Weaviate)
- Add caching to speed up retrieval
- Add additional tools (web search, external APIs)
- Improve monitoring/logging for production readiness
- Add ingestion indexing controls (deduping, metadata, update strategy)

## License
This project is licensed under the **MIT License**.

> MIT License
> 
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
> 
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
> 
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

