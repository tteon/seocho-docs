---
title: SDK Overview
description: The practical entry point for SEOCHO's ontology-first Python SDK.
slug: sdk
---

Your Python app can connect to a graph server with `Seocho.local`, supply its
own backends or call an existing SEOCHO service over HTTP.

## Pick A Mode

| Mode | Constructor | Use when |
|---|---|---|
| Local SDK | `Seocho.local(ontology, graph=uri)` | your Python app connects to a test graph |
| Explicit backend | `Seocho(ontology=..., graph_store=..., llm=...)` | you want Neo4j or DozerDB control |
| Remote runtime | `Seocho(base_url="http://localhost:8001")` | another process owns the runtime |

## Install

For a first run without a graph server or key, try the [offline demo](/docs/quickstart/).

The live examples use a dedicated Neo4j or DozerDB server. Set `NEO4J_URI`
(for example, `bolt://localhost:7687`), `NEO4J_USER`, `NEO4J_PASSWORD` and `MARA_API_KEY` in your
environment. Indexing writes data and model calls can incur charges.

From [SEOCHO main](https://github.com/tteon/seocho) in a POSIX shell, run

```bash
uv sync --locked --python 3.12 --extra local
source .venv/bin/activate
```

An application that only talks to a running SEOCHO service can use
`uv pip install seocho` and `Seocho(base_url=...)` instead.

## Minimal Example

```python
import os
from seocho import Seocho, Ontology, NodeDef, RelDef, Property

ontology = Ontology(
    name="work",
    nodes={
        "Person": NodeDef(properties={"name": Property(str, unique=True)}),
        "Company": NodeDef(properties={"name": Property(str, unique=True)}),
    },
    relationships={
        "WORKS_AT": RelDef(source="Person", target="Company"),
    },
)

client = Seocho.local(
    ontology,
    graph=os.environ["NEO4J_URI"],
    neo4j_user=os.environ["NEO4J_USER"],
    neo4j_password=os.environ["NEO4J_PASSWORD"],
)
try:
    client.add("Marie Curie worked at the University of Paris.", database="neo4j")
    print(client.ask("Where did Marie Curie work?", database="neo4j"))
finally:
    client.close()
```

## What The Ontology Controls

| Stage | What happens |
|---|---|
| Extraction | tells the model which facts should become graph nodes and edges |
| Graph writes | keeps generated facts shaped by constraints and provenance |
| Querying | gives retrieval and Cypher generation the same schema context |
| Repair | keeps retries bounded when the first query is too weak |
| Runtime | produces artifacts that other agents can consume through HTTP |

## API You Will Use First

| API | What it is for |
|---|---|
| `client.add(text)` | index one text item |
| `client.add_batch(items)` | index multiple text items |
| `client.index_directory(path)` | index files from disk |
| `client.ask(question)` | ask the semantic graph path |
| `client.ask(..., reasoning_mode=True)` | allow bounded repair |
| `client.session(name)` | keep context across a sequence of operations |

## Next

- [Getting Started](/sdk/getting-started/) for a step-by-step walkthrough.
- [Ontology Guide](/sdk/ontology-guide/) for schema design and artifacts.
- [API Reference](/sdk/api-reference/) for full method detail.
- [Concept Guide](/learn/) for the project map.
- [Files and Artifacts](/docs/files_and_artifacts/) for generated state.
