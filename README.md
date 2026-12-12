# Restaurant RAG Chatbot — n8n + Pinecone + Google Gemini

A working RAG (Retrieval-Augmented Generation) chatbot that answers questions from a
restaurant menu PDF. Upload a menu, ask a question in chat, and get an answer grounded
in your own data — not the model's general knowledge.

Built as a portfolio project: small scope, complete end-to-end, fully working.

## What it does

- **Ingest:** upload a PDF through a form → the PDF is chunked → each chunk is
  embedded with Google Gemini → vectors are stored in Pinecone.
- **Chat:** ask a question in the chat → the question is embedded with the same
  model → Pinecone returns the most relevant chunks → the AI Agent answers using
  only those chunks.

Example: *"What is the price of Kacchi Biryani?"* → **480 BDT** (from the menu,
not from general knowledge).

## Demo data

`17-recipes-restaurant.pdf` — "Nirob's Kitchen" menu with 17 recipes
(4 starters, 9 main courses, 2 desserts, 2 drinks). Each recipe has a price in BDT,
prep time, spice level, veg/non-veg, ingredients and method — so the chatbot can
answer price, ingredient and dietary questions.

## Tech stack

| Part | Tool |
|---|---|
| Workflow automation | n8n (Cloud) |
| Vector database | Pinecone (serverless, AWS us-east-1) |
| Embeddings | Google Gemini `gemini-embedding-001` (3072 dimensions) |
| Chat model | Google Gemini `gemini-3.5-flash-lite` |
| Data | PDF menu (17 recipes) |

## Workflow — `ChatBot.json`

One n8n workflow with two flows:

**1. Ingest flow**
`On form submission` (upload PDF) → `Pinecone Vector Store` (Insert mode,
index `recipes-3072`) ← `Default Data Loader` + `Embeddings Google Gemini`

**2. Chat flow**
`When chat message received` → `AI Agent` ← `Google Gemini Chat Model` +
`Simple Memory` + `Pinecone Vector Store` (Retrieve-as-Tool, Top K: 10,
index `recipes-3072`) ← `Embeddings Google Gemini`

The agent's tool instruction: *"Always search the Pinecone vector store for recipes
BEFORE answering. Answer only using the retrieved recipes. If no recipe matches,
say you don't have that recipe."*

## Setup

### Prerequisites

- n8n (Cloud or self-hosted)
- Pinecone account + API key
- Google AI Studio API key (Gemini)

### 1. Create the Pinecone index (one time)

The n8n Pinecone node cannot write to indexes with a document schema, so create a
**classic** index. Easiest way: one HTTP request (Postman, curl, or an n8n
HTTP Request node you delete afterwards):

```http
POST https://api.pinecone.io/indexes
Api-Key: YOUR_PINECONE_API_KEY
X-Pinecone-Api-Version: 2026-04
Content-Type: application/json
```

```json
{
  "name": "recipes-3072",
  "dimension": 3072,
  "metric": "cosine",
  "spec": {
    "serverless": {
      "cloud": "aws",
      "region": "us-east-1"
    }
  }
}
```

Do **not** create the index through the Pinecone console's schema flow — that makes
a document-schema index, which the n8n Pinecone node cannot write to.

### 2. Import the workflow

n8n → Workflows → **Import from File** → select `ChatBot.json`.

### 3. Add credentials

- **Pinecone account** — your Pinecone API key.
- **Google Gemini (PaLM) API account** — your Google AI Studio API key.
  Used by both the Embeddings nodes and the Chat Model node.

### 4. Run it

1. Open the form trigger, upload `17-recipes-restaurant.pdf`, submit.
   Check the Pinecone console: the `recipes-3072` index record count should rise.
2. Open the chat trigger and ask e.g. *"What is the price of Kacchi Biryani?"*
   or *"Give me a vegetarian starter."*

## Gotchas I hit (so you don't have to)

- **Dimension must match.** The index dimension and the embedding model dimension
  must be identical, or Pinecone rejects the upsert. `gemini-embedding-001` is
  3072 dims, so the index must be 3072. (OpenAI `text-embedding-3-small` is 1536,
  `text-embedding-3-large` is 3072, Gemini `text-embedding-004` is 768.)
- **Ingest embedding = retrieval embedding.** The query must be embedded with the
  same model as the documents, or retrieval silently fails/mismatches.
- **Document-schema indexes don't work with n8n.** The n8n Pinecone node uses the
  legacy vectors endpoints; Pinecone blocks those on document-schema indexes
  (confirmed n8n issue). Use a classic index.
- **Gemini 2.5 Flash is retired.** `gemini-2.5-flash` returns 404 for new users;
  use `gemini-3.5-flash-lite` as the chat model.
- **Force the agent to search.** Without a system instruction to search first, the
  agent often answers from its own knowledge instead of your data.

## Project files

- `ChatBot.json` — the n8n workflow (ingest + chat). No credentials included.
- `17-recipes-restaurant.pdf` — the demo menu data.
- `README.md` — this file.

## Author

Nirob Chandra Banik — CSE graduate, UIU Dhaka. Learning AI automation (n8n) and
building portfolio projects for freelance work in AI automation and RAG.
