# Post 2 milestone — the entity contract

Adds a knowledge graph alongside the semantic layer so the agent can answer
cross-domain questions like *"revenue for products in categories that compete
with our top three brands"* — entity resolution (graph) → metric query (SL).

The semantic layer answers *how do we measure X*. The graph answers *what is X
and what's it connected to*. They're peers, not stacked.

## Open decision: graph substrate

Three viable paths on GCP. Pick before starting Phase 2.

| Option | Pros | Cons | Cost |
|---|---|---|---|
| **Spanner Graph** | GCP-native, GA, GQL + relational, the answer enterprise architects expect in 2026 | Higher cost floor, more concepts to learn | ~$15–30 for build period; ~$80/mo if left running |
| **Self-managed AGE on Compute Engine** | "Postgres + Cypher" story, full control, ~$5/mo | You manage the DB; setup-time eats into build budget — though that becomes content for the "what broke" section | ~$5/mo |
| **Neo4j Aura free tier** | Fastest to a working graph, mature Cypher tooling, zero ops | Not GCP-native — breaks the series' through-line | $0 |

**Default recommendation: Spanner Graph** for series consistency (the
through-line is "GCP-native reference architecture for the context engineer";
Aura breaks it). Pick Aura only if shipping speed beats positioning.

## Phases

### Phase 0 — repo scaffold (DONE)

- [x] Fork forward from `thelook-semantic-agent` `v1.0-post1`
- [x] Copy agent, eval, deploy scripts, Dockerfile, CI config
- [x] Initial README + .env.example with placeholders for graph substrate
- [x] `graph/` placeholder directory

### Phase 1 — graph schema (half a day)

- [ ] Decide substrate (see table above)
- [ ] Node types: Product, Category, Brand
- [ ] Edge types:
  - `Product BELONGS_TO Category` (from warehouse)
  - `Product MADE_BY Brand` (from warehouse)
  - `Brand COMPETES_WITH Brand` (hand-authored — the whole point)
- [ ] Schema diagram in `graph/SCHEMA.md`
- [ ] DDL or schema-create script in `graph/schema.{sql,gql,cypher}`

### Phase 2 — loader (half a day)

- [ ] BigQuery → graph loader in `graph/load_from_bq.py`
  - Pulls distinct products, categories, brands from `bigquery-public-data.thelook_ecommerce`
  - Writes nodes + warehouse-derived edges
- [ ] Hand-authored `competes_with` edges in `graph/competes_with.yaml` (8–10 brands)
- [ ] Idempotent — re-runnable without duplicates

### Phase 3 — agent tool (half a day)

- [ ] Add `graph_search` (or split into `list_entity_types` + `graph_query`) in `agent/graph_client.py`
- [ ] Wire into `metrics_agent.py` as a 4th tool
- [ ] Tool returns entity names/ids that become filter values for `query_metric`
- [ ] **Be explicit about return shape** — `list_entity_types` returns labels + property names + counts, NOT instance data, or context blows up

### Phase 4 — orchestration (a full weekend — the long pole)

- [ ] System prompt: routing rule for graph-first vs SL-first decisions
- [ ] Handle overlap: graph has Category nodes, SL has `product_category` dimension — agent must not confuse them
- [ ] Iterate against the eval; expect 4–6 prompt revisions

### Phase 5 — cross-domain eval (half a day)

- [ ] 5–6 new cases in `eval/eval_cases.py`:
  - **2–3 cross-domain** cases requiring graph → SL composition
    - Canonical: *"revenue for products in categories that compete with our top 3 brands"*
  - **1–2 graph-only** cases (no metric query expected)
  - **2 "anti-cases"** — pure metric questions where the agent should NOT touch the graph
- [ ] Anti-cases are essential — they're how you prove the agent routes correctly,
  not just that it can use both tools
- [ ] Score in post: e.g. *"24/26 baseline, with the failures clustering in [...]"*

## Estimate

Two focused weekends plus a few evenings on Phase 4. Faster than Post 1's
build because the harness already exists; the new work is the graph
substrate, the loader, the 4th tool, and the orchestration prompt.

## Anti-scope

These will tempt you. Resist:

- Adding a 4th node type (User, Order, etc.) — minimal graph is enough to
  prove composition
- Adding a 2nd synthetic edge (`SUBSTITUTE_FOR`, `OFTEN_BOUGHT_WITH`) — same reason
- Migrating to a graph framework (e.g. LangChain GraphRAG) — that's a
  different architectural claim and dilutes the contract framing
- Building the policy contract early — that's Post 3

The post is about the *pattern* (composed contracts), not the *size of the graph*.
