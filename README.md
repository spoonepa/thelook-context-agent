# thelook-context-agent

Composed-contract reference architecture: an AI agent that routes across
multiple governed contracts — semantic layer, knowledge graph, and (later)
policy. Companion to Posts 2+ of the **Context Engineer** series on Medium.

The series argument, in one sentence: *the next wave of enterprise AI value
comes from contracts between agents and the enterprise, not better models;
each contract is registered, discoverable, executable, and governable.*

- **Post 1** — the metric contract (semantic layer). Companion repo:
  [`spoonepa/thelook-semantic-agent`](https://github.com/spoonepa/thelook-semantic-agent) ·
  [Medium](https://medium.com/@spoonepa/the-semantic-layer-is-the-first-real-contract-for-enterprise-ai-agents-6a897dd025af)
- **Post 2 (in progress)** — the entity contract (knowledge graph beside the semantic layer)
- **Post 3 (planned)** — the policy contract (row-level security + identity)

## Relationship to thelook-semantic-agent

This repo **consumes** the dbt Semantic Layer endpoint deployed from
`thelook-semantic-agent`. It does not contain the dbt project. To run this
repo you need:

1. A deployed Semantic Layer (follow the Post 1 repo's setup if you haven't already)
2. The `DBT_SL_HOST`, `DBT_SL_ENV_ID`, and `DBT_SL_TOKEN` from that deployment

The semantic layer is treated as a published contract with a stable interface;
this repo is one of its consumers.

## What's in here today

This is the **Post 1 baseline forked forward** — the same FastAPI agent,
LangGraph ReAct loop, eval harness, Dockerfile, and deploy scripts that
shipped with `v1.0-post1` of the semantic-layer repo. The `graph/`
directory is a placeholder; the entity contract gets built there.

```
agent/                    # FastAPI + LangGraph agent (3 tools today, 4+ later)
eval/                     # 20-case eval harness; cross-domain cases added in Phase 5
graph/                    # entity contract — schema, loader, agent tool (Phase 1-3)
deploy/                   # GCP bootstrap, Cloud Run deploy, GitHub trigger
cloudbuild.yaml           # CI/CD
Dockerfile                # single image for agent + eval Job
MILESTONE.md              # Phase 0-5 plan for Post 2
```

## What's coming

See [`MILESTONE.md`](MILESTONE.md) for the Post 2 build plan in five phases.
Substrate for the graph (Spanner Graph vs self-managed AGE vs other) is the
open decision; see the milestone doc for the analysis.

## Setup

Don't run `deploy/bootstrap.sh` yet — it's the unmodified Post 1 scaffold
and doesn't provision graph infra. It'll be extended in Phase 0–1 of the
milestone. For now, you can run the agent locally against the deployed
Semantic Layer from Repo 1:

```bash
python3 -m venv .venv
.venv/bin/pip install -r agent/requirements.txt

cp deploy/.env.example deploy/.env
# fill in DBT_SL_* values from your Repo 1 deployment

set -a; source deploy/.env; set +a
export DBT_SL_TOKEN=$(gcloud secrets versions access latest --secret=DBT_SL_TOKEN --project=$GCP_PROJECT)
PYTHONPATH=agent .venv/bin/python -c "
from metrics_agent import ask
print(ask('list the top 5 product categories by revenue')['messages'][-1].content)
"
```

That confirms the inherited semantic-layer path still works in this repo
before any graph code lands.
