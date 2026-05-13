# Public Architecture Boundary

This repository is not the full Eternia platform. It is the public showcase layer.

## Public Surface

The public surface may include:

- product vision
- demo-only UI
- sanitized screenshots and videos
- public architecture summaries
- stable non-authoritative contracts

The current public surface is intentionally small: a readable vision, this boundary note, a First Place demo, and static
website copy that explains what the product is for.

## Private Core

The private core contains:

- governor and law-review internals
- memory and private-source handling
- persisted world state and mutation paths
- provider and model-runtime lanes
- Model Lab retrieval, lexical-source, embedding, and provenance evaluation packets
- agent orchestration and operational runbooks
- infrastructure, telemetry, deployment, and security configuration

## Why The Split Exists

Eternia handles concepts that should not be casually exposed as public implementation detail: memory boundaries,
governed mutation, rollback posture, provider pipelines, and model-evaluation infrastructure.

The public repo should make the idea legible without publishing the machinery that protects it.

## Current Internal Direction

The private repo now contains a governed retrieval/provenance architecture lane. Its current order is:

```text
authoritative state queries -> typed provenance refs -> deterministic symbolic retrieval -> optional embeddings or reranker -> strict reviewed packet
```

That direction matters publicly because it explains the product posture: retrieval and model work should make
interpretation better, but it must stay reviewable, source-bound, and separate from world authority.

## Demo Non-Effects

The static demo cannot:

- call providers
- start local models
- create embeddings
- create vector stores
- read or write memory
- mutate world state
- execute law
- perform rollback
- create source caches or retrieval logs
- publish raw private text
- attach beings or agents

It is a public illustration only.
