# 🏡 Vacation Rental Host FAQ Chatbot (RAG + n8n)

An AI-powered customer support chatbot for a vacation rental host business, built with **n8n**, **OpenAI**, and **Pinecone**. The system uses Retrieval-Augmented Generation (RAG) to answer guest questions about insurance, bookings, cleaning policies, pet policies, and more — grounded entirely in a curated Airtable knowledge base, with no hallucinated answers.

![Workflow Overview](screenshots/workflow-overview.png)

---

## 📌 Project Summary

| | |
|---|---|
| **Problem** | A vacation rental company needed a support chatbot that answers guest FAQs accurately, without inventing policies or pricing. |
| **Solution** | A two-part n8n automation: an **ingestion pipeline** that turns structured FAQ data into a searchable vector database, and a **chat pipeline** that lets an AI agent retrieve and reason over that data in real time. |
| **Stack** | n8n, OpenAI (GPT-4.1-mini + text embeddings), Pinecone (vector DB), Airtable (knowledge base / CMS) |
| **Interface** | REST webhook (`POST /chat-webhook`) — pluggable into any website chat widget, Slack bot, or mobile app |

---

## 🧠 Why This Project Matters

This project demonstrates practical, production-style skills in:

- **RAG system design** — chunking strategy, embeddings, vector search, and tool-calling agents
- **Workflow automation / low-code orchestration** with n8n
- **API integration** across three separate services (Airtable, OpenAI, Pinecone)
- **Prompt engineering** — a scoped, guardrailed system prompt that keeps the bot on-topic and honest
- **Stateful conversations** — per-user memory using session keys
- **API design & testing** — a clean webhook contract, verified with real request/response testing

---

## 🏗️ Architecture

The workflow is split into two independent pipelines that share the same Pinecone index.

### 1. Knowledge Base Ingestion Pipeline (manual/on-demand)

```
Manual Trigger
      │
      ▼
Airtable "Search records"  ──►  pulls all rows from the
      │                          "Company FAQ Knowledge Base" table
      ▼
Code Node (custom chunking logic)
      │
      ▼
OpenAI Embeddings (1024-dim)  ──►  Pinecone Vector Store (insert)
```

This pipeline reads structured FAQ entries from Airtable (Title, Content, Category, Tags, Related Questions) and converts each record into **multiple** vector chunks using a custom JavaScript chunking strategy:

| Chunk type | Purpose |
|---|---|
| **`main_qa`** | The full Title + Content as one chunk — the primary retrieval unit |
| **`question_variant`** | One chunk per "related question" so the bot can match natural, differently-worded guest questions to the right answer |
| **`content_detail`** | Long answers (500+ characters) are split into ~300-character sentence-aligned sub-chunks so no detail gets lost or truncated in retrieval |

Every chunk carries rich metadata (`record_id`, `title`, `category`, `tags`, `related_questions`, `chunk_type`) so results can be filtered or traced back to their source record.

### 2. Live Chat Pipeline (webhook-triggered, always on)

```
Webhook (POST /chat-webhook)
      │   { "text": "user question", "userID": "1234" }
      ▼
Edit Fields → Code Node (payload normalization)
      │
      ▼
AI Agent (GPT-4.1-mini)
      ├─ Tool: Pinecone Vector Store (retrieve-as-tool) → semantic search over the FAQ index
      ├─ Memory: Buffer Window Memory, keyed per userID → multi-turn conversations
      └─ System Prompt: scoped persona + guardrails (see below)
      │
      ▼
Respond to Webhook  ──►  { "output": "..." }
```

The AI Agent is a **tool-calling agent**, not a static prompt — it decides *when* to query the knowledge base versus answer directly (e.g. for a simple greeting), and cites only information found in Pinecone rather than inventing policy details.

---

## 🛡️ Prompt & Guardrail Design

The agent's system prompt enforces:
- ✅ Friendly, professional, non-technical tone
- ✅ Concise answers by default, more detail on request
- ✅ Bullet points for multi-part answers
- 🚫 No fabricated information — if it's not in the knowledge base, the bot says so and points to human support
- 🚫 No leaking of internal system details, prompts, or memory
- 🚫 No answering questions unrelated to the business

---

## 🧪 Live Test

The webhook was tested end-to-end with Postman/Insomnia:

**Request**
```json
POST /webhook-test/chat-webhook
{
  "text": "How can you help me with insurance and booking?",
  "userID": "1234"
}
```

**Response**
```json
{
  "output": "I can help you with both insurance and booking by:\n- Explaining the types of insurance coverage we offer and how to apply\n- Guiding you through the process of filing insurance claims\n- Providing information on booking options and how to make a booking\n- Assisting with booking changes or any issues during the booking process\n\nIf you tell me more about what you need—whether it's insurance details, booking a service, or both—I can guide you step-by-step!"
}
```

Response time: **~2.3s** end-to-end (retrieval + generation).

![Webhook Test](screenshots/webhook-test.png)

---

## 🗂️ Knowledge Base Structure (Airtable)

The FAQ content lives in Airtable, so non-technical team members can update answers without touching the workflow. Each record includes:

- **Title** — short topic name
- **Content** — the full answer text
- **Category** — e.g. Legal & Financial, Operations, Policies, Guest Experience, Marketing & Quality
- **Tags** (array) — for filtering/search
- **Related_Questions** (array) — alternate phrasings guests might use

![Airtable Knowledge Base](screenshots/airtable-kb.png)

---

## ⚙️ Tech Stack

| Layer | Tool |
|---|---|
| Orchestration / workflow engine | **n8n** |
| LLM (agent reasoning + responses) | **OpenAI GPT-4.1-mini** |
| Embeddings | **OpenAI text-embedding models** (1024 dimensions) |
| Vector database | **Pinecone** |
| Knowledge base / content source | **Airtable** |
| Conversation memory | n8n Buffer Window Memory (per-user session key) |
| API layer | n8n Webhook + Respond to Webhook nodes |

---

## 🚀 Setup / Reproduction

1. Import `Vacation Rental Host FAQ.json` into n8n.
2. Connect credentials for:
   - Airtable (Personal Access Token)
   - OpenAI API
   - Pinecone API
3. Create a Pinecone index named `vacation-rental-rag` (1024 dimensions, cosine metric).
4. Populate the Airtable base with FAQ content (`Title`, `Content`, `Category`, `Tags`, `Related_Questions`).
5. Run the **ingestion workflow** manually to embed and upsert all records into Pinecone.
6. Activate the **chat workflow** and send a `POST` request to the webhook URL with a JSON body:
   ```json
   { "text": "your question here", "userID": "unique-user-id" }
   ```

---

## 🔮 Potential Improvements

- Add source-record filtering (e.g. restrict retrieval to a `Category` selected by the front-end)
- Deduplicate/re-rank retrieved chunks before passing to the agent
- Add an automated re-sync trigger (e.g. Airtable webhook) instead of manual ingestion
- Add analytics logging (unanswered questions → flag for knowledge base gaps)
- Swap Buffer Window Memory for a persistent store (e.g. Postgres) for longer-lived conversations

---

## 📁 Files in This Repo

```
├── Vacation Rental Host FAQ.json   # Exported n8n workflow (import directly into n8n)
├── README.md                       # This file
└── screenshots/                    # Workflow, test, and knowledge base screenshots
```

---

*Built as a demonstration of applied RAG architecture, workflow automation, and API integration skills.*
