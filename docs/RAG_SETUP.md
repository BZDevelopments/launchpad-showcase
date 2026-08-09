# Knowledge Base & RAG Setup

The Knowledge Base is part of the `ai` module. It lets users upload text documents and ask questions against them in the chat interface. The answers are grounded in the document content rather than just the model's training data.

This feature is only active when both of these are set to `true` in `site-config.ts`:

```ts
features: {
  modules: { ai: true },
  ai: { knowledgeBase: true }
}
```

---

## Prerequisites

### pgvector extension

Before running `npm run db:push`, enable the pgvector extension on your database:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

Run this once in your database's SQL editor. Neon, Supabase, and Railway all support pgvector without any additional steps or configuration.

If you run `db:push` without enabling the extension first, you'll get an error about the `vector` type not being recognized.

### OpenAI API key

Embeddings always use OpenAI's `text-embedding-3-small`, regardless of which chat provider you've selected. You need `OPENAI_API_KEY` set even if your `ai.defaultProvider` is `anthropic` or `google`.

---

## How it works

**Upload** — A user creates a Knowledge Base and uploads one or more `.txt` or `.md` files through the dashboard. The file contents are sent to `/api/ai/rag/upload`.

**Chunking** — `src/engine/ai/chunking.ts` splits the text into overlapping chunks of approximately 500 words each. The overlap ensures that sentences near chunk boundaries appear in both chunks, so context isn't lost at the splits.

**Embedding** — The chunks are embedded in a single batched call using `embedMany()`. Each chunk becomes a 1536-dimensional vector using `text-embedding-3-small`.

**Storage** — The chunks and their embedding vectors are stored in the `document_chunks` table. That table has an HNSW index for approximate nearest-neighbor cosine similarity search.

**Search at query time** — When a user sends a message in the chat interface with a Knowledge Base selected, the message is embedded and the top 5 most similar chunks are retrieved via cosine search scoped to that Knowledge Base.

**Grounded response** — The retrieved chunks are injected into the system prompt before the chat response streams. The model answers based on that context.

---

## Supported file types

The upload endpoint currently accepts plain text: `.txt` and `.md`. This keeps the dependency footprint minimal — PDF parsing adds a non-trivial dependency and most use cases don't need it.

To add PDF support yourself: install a text extractor such as `unpdf`, extract the text client-side or in a separate server endpoint, and send the resulting string to `/api/ai/rag/upload` in the same format as a text file. Everything downstream (chunking, embedding, storage, search) is unchanged.

---

## Changing the embedding model

If you want to use a different embedding model (e.g. `text-embedding-3-large` for higher-quality retrieval at higher cost):

1. Update the model string in `generateEmbedding()` and `generateEmbeddings()` inside `src/engine/ai/index.ts`
2. Update the `dimensions` value on the `embedding` column in `src/engine/db/schema/index.ts` to match the new model's output dimensions
3. Run `npm run db:push` to update the column
4. Re-embed all existing documents — vectors from different embedding models aren't comparable, so existing chunks will return irrelevant results until re-embedded

There's no automated re-embedding tool included. For a small number of documents, deleting and re-uploading is the straightforward path.

---

## Troubleshooting

**"Extension vector does not exist"** — You haven't run `CREATE EXTENSION IF NOT EXISTS vector;` on your database yet.

**Chat answers don't reference the document** — Check that the Knowledge Base status shows "Ready" with a chunk count greater than zero. If the upload succeeded but embedding failed, the status will stay at "Processing" or show an error. Check server logs for the specific error from the OpenAI embeddings API.

**Very slow uploads** — Large documents create many chunks, and each batch of chunks requires an API call. For very large documents, the upload endpoint may take 10–30 seconds. This is expected behavior.

**"Knowledge Base not found" errors in chat** — Make sure the Knowledge Base ID being passed to the chat API matches a Knowledge Base that belongs to the same user account.
