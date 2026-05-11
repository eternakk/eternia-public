# Public Architecture Boundary

This repository is not the full Eternia platform. It is the public showcase layer.

## Public Surface

The public surface may include:

- product vision
- demo-only UI
- sanitized screenshots and videos
- public architecture summaries
- stable non-authoritative contracts

## Private Core

The private core contains:

- governor and law-review internals
- memory and private-source handling
- persisted world state and mutation paths
- provider and model-runtime lanes
- agent orchestration and operational runbooks
- infrastructure, telemetry, deployment, and security configuration

## Why The Split Exists

Eternia handles concepts that should not be casually exposed as public implementation detail: memory boundaries,
governed mutation, rollback posture, provider pipelines, and model-evaluation infrastructure.

The public repo should make the idea legible without publishing the machinery that protects it.

## Demo Non-Effects

The static demo cannot:

- call providers
- start local models
- read or write memory
- mutate world state
- execute law
- perform rollback
- publish raw private text
- attach beings or agents

It is a public illustration only.
