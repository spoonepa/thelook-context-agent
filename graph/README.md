# graph/ — the entity contract

This directory holds everything for Post 2's knowledge-graph extension.
Currently a placeholder; see [`../MILESTONE.md`](../MILESTONE.md) for the
build plan.

Expected layout when complete:

```
graph/
  SCHEMA.md              # node + edge model with a small diagram
  schema.{sql,gql,cypher}  # DDL for the chosen substrate
  load_from_bq.py        # BigQuery → graph loader
  competes_with.yaml     # hand-authored synthetic edges
  graph_client.py        # thin client used by the agent's 4th tool
```

Substrate decision is open — see Phase 0 of `MILESTONE.md`.
