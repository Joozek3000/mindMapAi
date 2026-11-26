# Mind Map AI

An early prototype of a mind mapping app where AI helps you build and expand maps.

**Status:** early prototype. The interactive canvas works; the AI features are planned but not built yet.

## What works now

- A canvas where you add, move, colour and connect nodes
- Maps saved in the browser between sessions

## Planned

- Expanding a node into related ideas with an LLM
- Building a map from an uploaded PDF or Word document
- Semantic grouping of nodes using local embeddings

## Tech

- **Frontend:** SvelteKit, TypeScript
- **Backend:** Fastify, TypeScript (skeleton so far)
- Planned: PostgreSQL with Drizzle, OpenAI API, Transformers.js for local embeddings

## Running it

```bash
pnpm install
pnpm --dir frontend install
pnpm --dir backend install
pnpm dev
```

Frontend runs on Vite's default port, backend on http://localhost:3000.
