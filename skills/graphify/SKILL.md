---
name: graphify
description: Build and use graphify knowledge graphs in pi. Use when the user wants to create, update, query, explain, or navigate a graphify graph for a codebase, document corpus, notes, papers, screenshots, or mixed project artifacts.
---

# graphify

Use graphify from pi to build and navigate a project knowledge graph.

## When to use

- The user wants a structural overview of a codebase or corpus
- The user mentions `graphify`, `GRAPH_REPORT.md`, `graph.json`, or `graphify-out/`
- The user wants to query relationships, shortest paths, or explain a concept from an existing graph
- The user wants to update an existing graph after code or docs changed

## Pi-specific behavior

This project includes a pi extension that makes graphify semi-always-on:
- if `graphify-out/GRAPH_REPORT.md` exists, pi is reminded to consult it before broad file search
- if `graphify-out/wiki/index.md` exists, prefer that when it is sufficient

When working on architecture/codebase questions in a project that already has graphify output, read these first:
1. `graphify-out/GRAPH_REPORT.md`
2. `graphify-out/wiki/index.md` if present
3. `graphify-out/graph.json` only when a deeper graph-level inspection is needed

## Quick commands

Use the graphify CLI directly from bash:

```bash
graphify .
graphify . --update
graphify . --cluster-only
graphify query "show the auth flow" --graph graphify-out/graph.json
graphify path "AuthModule" "Database" --graph graphify-out/graph.json
graphify explain "DigestAuth" --graph graphify-out/graph.json
```

If `graphify` is not installed:

```bash
python3 -m pip install graphifyy
```

## Standard workflow

### 1. Check whether a graph already exists

Look for:
- `graphify-out/GRAPH_REPORT.md`
- `graphify-out/graph.json`
- `graphify-out/wiki/index.md`

If present, read the report before searching raw files.

### 2. Build or update the graph

For a fresh build:

```bash
graphify .
```

For incremental updates:

```bash
graphify . --update
```

For reclustering only:

```bash
graphify . --cluster-only
```

### 3. Summarize the result for the user

After a build/update, read `graphify-out/GRAPH_REPORT.md` and summarize only:
- God Nodes
- Surprising Connections
- Suggested Questions

Do not dump the entire report unless the user asks.

### 4. Use graph queries for follow-up questions

Broad relation query:

```bash
graphify query "USER_QUESTION" --graph graphify-out/graph.json
```

Specific path:

```bash
graphify path "NODE_A" "NODE_B" --graph graphify-out/graph.json
```

Explain one node:

```bash
graphify explain "NODE" --graph graphify-out/graph.json
```

## Guidelines

- Prefer the graph report before raw grep/find exploration when graphify output exists
- Use `--update` instead of full rebuild when the graph already exists
- Keep user-facing summaries concise
- Cite graph artifacts clearly by path
- If graphify output does not exist yet, say so and offer to build it
- If the graph query output is incomplete, say that the graph lacks enough information instead of guessing

## Useful outputs

Typical outputs live in:

```text
graphify-out/
├── graph.html
├── GRAPH_REPORT.md
├── graph.json
└── wiki/
```

## Example response pattern

- “I found an existing graph at `graphify-out/`.”
- “I read `graphify-out/GRAPH_REPORT.md` first.”
- “Top god nodes are ...”
- “Most interesting follow-up question: ... Want me to trace it with `graphify query`?”
