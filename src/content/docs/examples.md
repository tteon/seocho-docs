---
title: Examples
description: Copyable SEOCHO examples from local graph memory to runtime APIs.
slug: examples
---

## Try the demo first

Follow the [offline quickstart](/docs/quickstart/) on **main** to run
`seocho demo` without a provider key or server. The final line should read
`Approval withdrawn | answer withheld`.

If you use NVIDIA Auto Ontology, the [optional host examples](https://github.com/tteon/seocho/blob/main/examples/auto_ontology/README.md)
show how to audit an Ossie import or run a reviewed metric.

## 1. Local Graph Memory

Examples 1 and 2 use the [local SDK](/sdk/getting-started/). Set
`NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD` and `MARA_API_KEY`. Use a
dedicated Neo4j or DozerDB instance. These calls write data and may incur
model charges. The examples use the `neo4j` database on that test instance.

```python
import os
from seocho import Seocho, Ontology, NodeDef, RelDef, Property

ontology = Ontology(
    name="accounts",
    nodes={
        "Company": NodeDef(properties={"name": Property(str, unique=True)}),
        "Product": NodeDef(properties={"name": Property(str, unique=True)}),
    },
    relationships={
        "PROVIDES": RelDef(source="Company", target="Product"),
    },
)

client = Seocho.local(
    ontology,
    graph=os.environ["NEO4J_URI"],
    neo4j_user=os.environ["NEO4J_USER"],
    neo4j_password=os.environ["NEO4J_PASSWORD"],
)
client.add("Beta provides risk analytics to ACME.", database="neo4j")

print(client.ask("What does Beta provide?", database="neo4j"))
```

## 2. Index Multiple Records

Continue with the same client and close it after the last query.

```python
client.add_batch([
    "Beta provides fraud detection.",
    "ACME provides payroll software.",
], database="neo4j")

print(client.ask("Which products does Beta provide?", database="neo4j", reasoning_mode=True))
client.close()
```

## 3. Use A Running Runtime

Examples 3 through 5 require a [running service](/docs/runtime_deployment/).
The ingest examples write data. Use a disposable workspace.

```python
from seocho import Seocho

client = Seocho(base_url="http://localhost:8001", workspace_id="default")

result = client.raw_ingest(
    [
        {"id": "doc-1", "content": "ACME acquired Beta in 2024."},
        {"id": "doc-2", "content": "Beta provides risk analytics to ACME."},
    ],
    target_database="accounts_graph",
)

print(result.status)
```

## 4. Query With Bounded Repair

```python
semantic = client.semantic(
    "What is ACME related to?",
    databases=["accounts_graph"],
    reasoning_mode=True,
    repair_budget=2,
)

print(semantic.response)
```

## 5. Direct Runtime API

```bash
curl -sS -X POST http://localhost:8001/platform/ingest/raw \
  -H "Content-Type: application/json" \
  -d '{
    "workspace_id": "default",
    "target_database": "accounts_graph",
    "records": [
      {"id": "doc-1", "content": "ACME acquired Beta in 2024."}
    ]
  }'
```

## Next

- [Quickstart](/docs/quickstart/)
- [Concept Guide](/learn/)
- [Bring Your Data](/docs/apply_your_data/)
- [Python SDK](/docs/python_sdk/)
- [SDK Examples](/sdk/examples/)
