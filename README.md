<!--
SPDX-FileCopyrightText: Copyright (c) 2026, NVIDIA CORPORATION & AFFILIATES.
All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Auto Ontology

[![#1 on the BEAVER leaderboard](https://img.shields.io/badge/BEAVER_leaderboard-%231-76b900)](https://beaverbench.github.io/#leaderboard)
[![#1 on the BIRD-Interact leaderboard](https://img.shields.io/badge/BIRD--Interact_leaderboard-%231-76b900)](https://bird-interact.github.io/)

Agents can retrieve documents and query databases, but reliability gates agentic analytics: a revenue metric answered faster is worth nothing if the number is wrong. Agents need context to answer accurately: what each business concept means, where it lives, how it connects, how to calculate it, where it comes from, and whether to trust it. An ontology holds that context: a shared, governed map from the concepts people ask about to the data behind them.

NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query history), reconciles definitions across systems, and serves it to any agent harness through MCP, CLI, and API. It complements the semantic models you already own, and [Apache Ossie](https://ossie.apache.org/) keeps it portable. Structured data analytics (text-to-SQL) is the first use case; the library will expand to unstructured data and more kinds of grounded agentic analysis.

The *Auto* in the name covers the first draft. Expert edits and certification remain essential, especially for business logic that schemas and metadata don't capture, such as how finance recognizes revenue or which customers count as active. Auto Ontology reduces the effort so experts spend their time on the judgment calls.

Judge an ontology by the lift it gives agent answers over the same agent without it: higher accuracy, with fewer tool calls and tokens. Measuring that lift takes evals, and good evals take domain expertise: the questions your users actually ask, with answers someone who knows the business has verified. On public benchmarks, Auto Ontology leads [BIRD-Interact](https://bird-interact.github.io/) and [BEAVER](https://beaverbench.github.io/#leaderboard), which test text-to-SQL accuracy in interactive flows with ambiguous user inputs and on large, messy databases.

It enables developers to:

- **Discover:** generate enterprise ontologies from metadata; connect existing ontologies and semantic models; build AI-ready knowledge graphs.
- **Ground:** give agents trusted business meaning for metrics, entities, and relationships; reconcile inconsistent definitions across systems.
- **Validate:** test a draft with real questions before experts certify it; check generated queries against the catalog and the definitions retrieval surfaced; return the SQL and steps with every answer.
- **Expose:** serve context to any agent harness through MCP, CLI, and API.
- **Learn:** fold certified corrections and usage back into the ontology, so shared context improves with use.

An ontology matters most when:

- questions are varied, open-ended, and ambiguous
- data spans many disparate sources with overlapping or conflicting
  definitions
- meanings must be reused and governed across runs, teams, and agents
- the model or its context budget can't hold the full documentation
- users ask in business terms and need routing to the right source and grain

With one well-modeled source and a fixed set of questions, direct SQL may be
enough.

## Quickstart

This runs Auto Ontology with Docker Compose against Wide World Importers,
Microsoft's sample sales database. You need Docker with Compose v2,
[uv](https://docs.astral.sh/uv/), and an NVIDIA API key (`nvapi-...`) from
[build.nvidia.com](https://build.nvidia.com).

1. Clone the repository and create `.env`:

   ```bash
   git clone https://github.com/NVIDIA/auto-ontology.git && cd auto-ontology
   cp .env.example .env
   ```

   Then set these values in `.env`:

   ```dotenv
   DEFAULT_MODELS_API_KEY=nvapi-...
   AUTH_SECRET=<a long random string, e.g. from openssl rand -base64 32>
   APP_URL=http://localhost:3000
   POSTGRES_PASSWORD=<a new password>
   CONNECTION_STRINGS=postgresql://postgres:<the same password>@postgres:5432/wideworldimporters
   AUTO_ONTOLOGY_ADMIN_PASSWORD=<a new password>
   PGADMIN_PASSWORD=<a new password>
   ```

   Compose publishes every service on the host: the web app (3000), backend
   (3001), ingestion service (3002), pgAdmin (5050), and Postgres. Run it on a
   trusted machine, and replace each default password before you start it.
   `.env.example` also sets an API key per model role: replace each
   `nvapi-your-api-key-here` with your key, or delete those lines so they fall
   back to `DEFAULT_MODELS_API_KEY`.

2. Start Postgres and load the sample database. The seed script lives in
   auto-ontology-eval; pass it the Postgres password you set:

   ```bash
   docker compose up -d --wait postgres
   git clone https://github.com/NVIDIA/auto-ontology-eval.git ../auto-ontology-eval
   (cd ../auto-ontology-eval && uv sync && cp .env.example .env && \
     POSTGRES_PASSWORD='<the same password>' \
     uv run python scripts/seed/seed_wwi.py --database-name wideworldimporters --drop)
   ```

3. Build and start the rest of the stack:

   ```bash
   docker compose up -d --build
   ```

4. Open <http://localhost:3000> and sign in with `AUTO_ONTOLOGY_ADMIN_EMAIL` and
   `AUTO_ONTOLOGY_ADMIN_PASSWORD` from `.env`. Go to **Settings → Semantic
   Compilation** and turn it on. Ingestion runs at startup; compilation starts
   immediately and reports **Semantic compilation is ready** when it finishes.

5. Ask a question in **Chat**:

   > What was revenue for the USB food flash drive - sushi roll in Pennsylvania
   > in June 2015?

   The agent resolves *revenue*, *product*, and *state* to terms in the
   ontology, follows their relationships to the joins it needs, and runs the
   query. The answer comes back with its SQL and the steps that produced it,
   so you can check the result against the source:

   ```text
   Answer:  Revenue for USB food flash drive - sushi roll in Pennsylvania in
            June 2015 was $588.80, from 3 invoice lines.

   SQL:     SELECT SUM(il.extendedprice) AS revenue, COUNT(*) AS invoice_lines
            FROM sales.invoicelines il
            JOIN sales.invoices i             ON il.invoiceid = i.invoiceid
            JOIN warehouse.stockitems si      ON il.stockitemid = si.stockitemid
            JOIN sales.customers c            ON i.customerid = c.customerid
            JOIN application.cities ct        ON c.deliverycityid = ct.cityid
            JOIN application.stateprovinces sp ON ct.stateprovinceid = sp.stateprovinceid
            WHERE si.stockitemname = 'USB food flash drive - sushi roll'
              AND sp.stateprovincename = 'Pennsylvania'
              AND i.invoicedate >= '2015-06-01' AND i.invoicedate < '2015-07-01'

   Steps:   Resolved terms: Invoice Line (revenue), Stock Item, State Province, Invoice
            Joined: invoice line -> invoice -> customer -> city -> state province
            Validated the filter values against the data, then executed
   ```

6. Ask something the data can't answer. Wide World Importers has no
   advertising data, so a question about ad spend has nothing to resolve
   against. An agent connected through [MCP](#mcp-server) checks answerability
   first and asks you to clarify:

   ```text
   You:    What was return on ad spend for the sushi roll flash drive in June 2015?
   Agent:  check_answerable -> coverage 0.5; no term covers "ad spend"
   Agent:  I can find revenue for that product, but this data has no
           advertising spend, so I can't compute return on ad spend. Do you
           want June 2015 revenue instead, or is ad spend tracked in another
           source I should connect?
   ```

If the UI loads without its left navigation after a restart, the browser is
holding a stale session cookie. Clear site data for `localhost:3000` and sign in
again. For other setup failures, see the
[setup skill's troubleshooting guide](./skills/nvidia-ontology-setup/references/troubleshooting.md).

## How it works

Auto Ontology works in two stages: it generates an ontology that people
certify, and the agent answers questions from it.

The ontology answers six questions, each with its own element:

| Question                 | Element       | In Auto Ontology                                                                                                 |
| ------------------------ | ------------- | ---------------------------------------------------------------------------------------------------------------- |
| What does it mean?       | Concept       | A term, such as *Customer* or *Invoice Line*, with a description and synonyms                                    |
| Where is it?             | Mapping       | Column attributes tie each term to the tables and columns that hold it                                           |
| What's connected?        | Relationship  | Joins between tables, including bridge tables: declared keys, plus inferred links confirmed against the data     |
| How do I calculate it?   | Metric        | SQL attributes: reviewed SQL under a term, such as a margin, reused so answers compute each measure the same way |
| Where does it come from? | Lineage       | Each term and attribute links to its source tables and columns, and each answer returns its SQL                  |
| Should I use it?         | Certification | Experts certify names, descriptions, and attributes, and certified elements are marked as reviewed               |

**Generate:** the ingestion service builds a first draft from the source
databases, and people refine it. Semantic compilation starts once you turn it
on in **Settings → Management**.

- **Catalog ingest:** read tables, columns, keys, views, and query history; tag
  PII if you turn on PII detection; embed tables and columns in pgvector.
- **Per table:** profile values with SQL. A model finds foreign key candidates
  and junction tables, writes column descriptions, and names the terms.
- **Across tables:** group copies of a schema into term families, and link
  foreign keys to the terms they reference, keeping an inferred link only when
  the data confirms it. A model attaches foreign key columns left unlinked,
  suggests SQL attributes from query history and for bridge tables, and
  describes each column attribute.
- **Output:** the ontology in Postgres with embeddings in pgvector, which you
  can import or export as Ossie YAML.
- **Certify:** test the draft with real questions in Chat, or with
  `check_answerable` and `ask_question` over MCP. Refine terms, descriptions,
  and SQL attributes in the UI or through the API, and certify them once
  they're correct. Edits are re-embedded and persisted.

The [Generate tool flow](./docs/architecture.md#generate-an-ontology) shows
which steps call a model and which are SQL or rules.

The result is a semantic graph you can explore in the UI. In this example, one
compilation of Wide World Importers produced 31 terms; selecting **Order** shows
its description, related terms, mapped columns, and SQL attributes:

<p>
<img src="./docs/assets/ontology-graph.png" alt="Semantic graph of the Wide World Importers ontology, with the Order term selected" width="800">
</p>

**Answer:** the reasoning model answers each question in a loop, choosing one
tool at a time:

- **`retrieve`:** search the semantic layer by meaning and by name for business
  concepts, column meanings, and named calculations. Results come back as
  tables and columns with their descriptions and stored values, definitions
  with their SQL, and join paths. The model searches again whenever something
  is missing.
- **`run_sql`:** look at stored values or test a draft. Before the query runs,
  table and column names are checked against the catalog, and tables against
  what `retrieve` showed.
- **`submit`:** give the final query and an explanation. The query is checked
  and run, and an error goes back to the model to fix. A question about the
  data itself, such as which tables exist or what a term means, is answered in
  words: `retrieve` looks it up with `purpose=information`, and `submit` returns
  the answer without SQL.
- **Result:** the answer comes back with its SQL and the steps it took, and a
  chart in Chat.

No tool calls a language model except `predict`, which answers predictive
questions when predictions are enabled; see [Predictions](#predictions). If
the model reaches its tool-call limit without an accepted query, the agent
reports that the question can't be answered from this data. The
[Answer tool flow](./docs/architecture.md#answer-a-question) shows the loop,
its tools, and its limits.

In Chat, each answer shows its SQL, and you can view the rows, download them as
CSV, or read them as a chart:

<p>
<img src="./docs/assets/qa-example.png" alt="Chat answering which products drive the most revenue and highest customer count, with the generated SQL and a revenue chart" width="550">
</p>

Auto Ontology is compatible with [Apache Ossie](https://ossie.apache.org/), the
open standard for exchanging semantic models. Ossie includes a
[converter for Auto Ontology](https://github.com/apache/ossie-converters/tree/main/nvidia),
which Auto Ontology uses to import and export model definitions as Ossie YAML.
Use **Settings → Import / Export**, or `POST /api/model/import` and
`POST /api/model/export`.

If an import returns HTTP 409 with `detail.code: model_import_conflict`, inspect
`detail.conflicts` for the proposed IDs, existing IDs, and object paths. Export
the target catalog and use its IDs for the matching objects, updating all
references in the incoming document as well. Same-name catalog objects are never
implicitly merged. Catalog and semantic identity conflicts are checked before
writes; integrity conflicts encountered during the import roll back the entire
transaction. If export omits an object, confirm that the reported path is the
intended match before binding the document to its single `existing_ids` value.
Do not apply that shortcut to `identity_path_mismatch`: inspect the existing
object's exported path first, then either correct the incoming object's parent
path and references or give a genuinely new object a distinct ID and path. When
the conflict is ambiguous or requires catalog repair, follow
`detail.resolution` instead.

The services behind both stages, and how clients reach them:

```mermaid
flowchart LR
  subgraph clients["Clients"]
    direction TB
    ui["Browser: web UI"]
    rest["Scripts: REST API with API tokens"]
    mcpc["MCP clients: Cursor, Claude Desktop, agents"]
  end
  mcp["MCP server: read-only tools (FastMCP, port 3003)"]
  fe["Web app, auth, API gateway (Next.js, port 3000)"]
  subgraph private["Private network"]
    direction TB
    be["Backend: text-to-SQL agent, catalog and ontology APIs (FastAPI, port 3001)"]
    ing["Ingestion and semantic compilation (FastAPI, port 3002)"]
    pg[("Postgres + pgvector: app data, catalog, ontology, embeddings")]
  end
  src[("Source databases: 11 connectors")]
  models["Model endpoints: NVIDIA NIM or OpenAI-compatible (reasoning, non-reasoning, embed, rerank)"]
  vault["Vault (optional): connection credentials"]
  kumo["KumoRFM (optional): predictions"]
  ui --> fe
  rest --> fe
  mcpc --> mcp
  mcp -- "public API" --> fe
  fe --> be
  fe -- "users, sessions, settings" --> pg
  be -- "trigger ingest and compile" --> ing
  be --> pg
  ing --> pg
  be -- "run SQL" --> src
  ing -- "read schema, sample values" --> src
  be --> models
  ing --> models
  be -.-> vault
  ing -.-> vault
  be -.-> kumo
```

| Component           | Technology                        | Role                                                                                 | Port |
| ------------------- | --------------------------------- | ------------------------------------------------------------------------------------ | ---- |
| Frontend            | Next.js, Better Auth, Prisma      | Web UI for chat, catalog, analytics, and settings; auth and RBAC; public API gateway | 3000 |
| Backend             | FastAPI (Python 3.12+), LangChain | Text-to-SQL agent, catalog, ontology APIs                                            | 3001 |
| Ingestion service   | FastAPI (Python 3.12+)            | Ingestion and semantic compilation                                                   | 3002 |
| MCP server          | FastMCP                           | Read-only agent tools over the public API                                            | 3003 |
| Postgres + pgvector | PostgreSQL 17                     | Catalog, ontology, app data, vector store                                            | 5432 |
| HashiCorp Vault     | Optional                          | Connection credential storage                                                        | n/a  |

Browser and API clients go through the web app on port 3000, and MCP clients
through the MCP server on port 3003, which calls the same public API. Keep
ports 3001 and 3002 on a private network: FastAPI trusts the user identity the
frontend forwards in the `x-auto-ontology-user-id` header, and the ingestion
service's endpoints (ingest, delete, reset, compile) have no authentication of
their own.

Full pipeline detail, with tool-flow diagrams for generating an ontology and
answering a question: [docs/architecture.md](./docs/architecture.md).

## Use it from your agent

### MCP server

The [MCP](https://modelcontextprotocol.io) server gives any MCP client read-only
tools over the ontology. Each user signs in through Auto Ontology, and every
call runs with that user's permissions.

| Job           | Tools                                                         |
| ------------- | ------------------------------------------------------------- |
| Readiness     | `check_readiness`: can this deployment answer anything at all |
| Terms         | `search_terms`, `get_term`, `get_term_columns`, `get_term_sql_attributes`, `get_sql_attribute`, `describe_table` |
| Answerability | `check_answerable`: does the ontology cover this question     |
| Questions     | `ask_question`: the answer, the SQL, and the rows             |

Run the server against your deployment:

```bash
AUTO_ONTOLOGY_API_URL=http://localhost:3000 \
  uvx --from "git+https://github.com/NVIDIA/auto-ontology.git#subdirectory=mcp" auto-ontology-mcp
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "auto-ontology": { "url": "http://localhost:3003/mcp" }
  }
}
```

Claude Desktop (`claude_desktop_config.json`), bridged with
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "auto-ontology": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:3003/mcp"]
    }
  }
}
```

Restart the client after editing its config, then sign in when it prompts.
Sign-in, configuration, and troubleshooting are in [docs/mcp.md](./docs/mcp.md).

### Agent skills

Three skills teach a coding agent to work with Auto Ontology. Start at
[AGENTS.md](./AGENTS.md).

| Skill                                                                | Covers                                               |
| -------------------------------------------------------------------- | ---------------------------------------------------- |
| [`nvidia-ontology-setup`](./skills/nvidia-ontology-setup/)           | Install, connect sources, compile, prove readiness   |
| [`nvidia-ontology-management`](./skills/nvidia-ontology-management/) | Inspect, model, certify, import/export, and publish  |
| [`nvidia-ontology-query`](./skills/nvidia-ontology-query/)           | Ask questions and validate the SQL, rows, and answer |

### REST API

Ask a question with `POST /api/chat/completions` on the web app's origin. Mint
an API token under the user menu → **API Tokens**. The response is a
server-sent event stream: a `result` event carries the answer, and
`data: [DONE]` ends the stream.

```bash
curl -N http://localhost:3000/api/chat/completions \
  -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question": "How many orders shipped last week?"}'
```

```python
import json
import os

import requests

response = requests.post(
    "http://localhost:3000/api/chat/completions",
    headers={"x-api-key": os.environ["AUTO_ONTOLOGY_API_TOKEN"]},
    json={"question": "How many orders shipped last week?"},
    stream=True,
    timeout=900,
)
response.raise_for_status()

for line in response.iter_lines(decode_unicode=True):
    if not line or not line.startswith("data:"):
        continue
    payload = line.removeprefix("data:").strip()
    if payload == "[DONE]":
        break
    event = json.loads(payload)
    if event["type"] == "result":
        print(event["answer"]["response"])
        print(event["answer"]["sql_code"])
    elif event["type"] == "error":
        raise RuntimeError(event["message"])
```

Event types, multi-turn conversations, and the gateway trust boundary are in
[docs/conversation-api.md](./docs/conversation-api.md). Every other operation is
in the [OpenAPI spec](./docs/openapi/auto-ontology-api.json).

## Connect your databases

Auto Ontology reads the schema, keys, views and sample values of each database
you connect, then builds an ontology (business terms, column meanings, join
paths, measures) on top of it. This section shows how to connect each supported
engine, with worked examples for a local Docker Compose setup. The reference for
URL schemes, scoping and credential storage is
[docs/connections.md](./docs/connections.md).

### Two ways to add a connection

| | `CONNECTION_STRINGS` (environment) | Connections (UI or API) |
| --- | --- | --- |
| Where | `.env` for Docker Compose, `--set connectionStrings=...` for Helm | **Settings → Connections**, or `POST /api/connections/test` then `POST /api/connections` (permission `connection:manage`) |
| Engines | All 11, including SQLite and DuckDB | All except SQLite and DuckDB (BigQuery: API only) |
| Schema and table filters | No | Yes: schema allowlist, `table_allow_regex`, `table_deny_regex` |
| Change takes effect | After restarting the backend and ingestion service | Immediately (an ingest is triggered) |

**Pick one per deployment.** When both are set, answering questions uses the UI
connections while ingestion uses `CONNECTION_STRINGS`, and the two disagree.

`CONNECTION_STRINGS` is a comma- or newline-separated list of URLs; the scheme
picks the connector. Percent-encode special characters in user names and
passwords (`@` → `%40`, `:` → `%3A`, `/` → `%2F`).

### Connection URLs by engine

| Engine | `CONNECTION_STRINGS` URL | UI / API fields (`type`) | Default port |
| --- | --- | --- | --- |
| PostgreSQL | `postgresql://USER:PASSWORD@HOST:5432/DATABASE` | `postgresql`: host, port, user, password, database | 5432 |
| MySQL | `mysql://USER:PASSWORD@HOST:3306/DATABASE` | `mysql`: host, port, user, password, database | 3306 |
| Snowflake (password) | `snowflake://USER:PASSWORD@ACCOUNT?warehouse=WH&database=DB` | `snowflake`: account, warehouse, user, password, database | — |
| Snowflake (key pair) | `snowflake://USER@ACCOUNT?warehouse=WH&database=DB&private_key=<URL-safe base64 PEM>` | `snowflake`: account, warehouse, user, private_key, private_key_passphrase (optional), database | — |
| Databricks | `databricks://token:ACCESS_TOKEN@HOST/CATALOG?http_path=/sql/1.0/warehouses/ID` | `databricks`: host, http_path, password (the access token), database (the catalog) | — |
| ClickHouse | `clickhouse://USER:PASSWORD@HOST:8123/DATABASE` (add `?http_scheme=https` for TLS, e.g. ClickHouse Cloud on 8443) | `clickhouse`: host, port, user and password (both optional), database, http_scheme | 8123 |
| Trino | `trino://USER[:PASSWORD]@HOST:8080/CATALOG?schema=SCHEMA` | `trino`: host, port, user, password (optional), database (the catalog), schema, http_scheme | 8080 |
| BigQuery | `bigquery://PROJECT?location=US&credentials=<URL-safe base64 JSON key>` or `...&credentials_file=/secrets/sa.json` | `bigquery` (API only): database (project), credentials_json | — |
| Apache Kyuubi | `kyuubi://USER:PASSWORD@HOST:10000/CATALOG?auth=token` | `kyuubi`: host, port, user, password, database, optional ssa_url and truststore | 10000 |
| HeavyDB | `heavydb://USER:PASSWORD@HOST:6274/DATABASE?protocol=binary` | `heavydb`: host, port, user, password, database, protocol | 6274 |
| DuckDB | `duckdb:///ABSOLUTE/PATH/file.duckdb` | not available | — |
| SQLite | `sqlite:////ABSOLUTE/PATH/file.sqlite` (four slashes: scheme + absolute path) | not available | — |

BigQuery has more options (cross-project datasets, billing caps, query
history); see [docs/connections.md](./docs/connections.md#bigquery).

### Give Auto Ontology a read-only account

Auto Ontology only reads from your databases: catalog queries, sample values,
join checks while building the ontology, and the `SELECT` statements it
generates to answer questions. Connect with a dedicated read-only user rather
than an admin account. For example:

```sql
-- PostgreSQL
CREATE ROLE ao_reader LOGIN PASSWORD '<strong password>';
GRANT CONNECT ON DATABASE sales TO ao_reader;
GRANT USAGE ON SCHEMA public TO ao_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO ao_reader;

-- MySQL
CREATE USER 'ao_reader'@'%' IDENTIFIED BY '<strong password>';
GRANT SELECT, SHOW VIEW ON sales.* TO 'ao_reader'@'%';
```

Without Vault, connection credentials are stored unencrypted in Auto Ontology's
Postgres database, which is one more reason to keep them read-only. To store
them in HashiCorp Vault instead, see [docs/connections.md](./docs/connections.md#vault).

### Reaching your database from Docker Compose

The backend and the ingestion service run in containers, so `localhost` in a
connection URL means the container itself, not your machine. Use the address
the containers can reach:

| Your database runs… | Host to use in the URL |
| --- | --- |
| In the same Compose project (e.g. the bundled `postgres` service) | The service name, e.g. `postgres:5432` |
| In another container on your machine | Join it to the Compose network (`docker network connect auto-ontology_default <container>`) and use the container name, or use `host.docker.internal` with its published port |
| Directly on your machine (not in Docker) | `host.docker.internal` (Docker Desktop on macOS and Windows; on Linux add `extra_hosts: ["host.docker.internal:host-gateway"]`) |
| On a remote server or a cloud service | Its normal host name; check that firewalls and allow-lists accept connections from where Auto Ontology runs |

File-based databases (SQLite, DuckDB) must be visible **inside** both
containers. Mount the folder read-only with a `docker-compose.override.yml`
next to `docker-compose.yml` (Compose picks it up automatically):

```yaml
services:
  auto-ontology:
    volumes:
      - /path/on/your/machine/data:/data:ro
  ingestion-service:
    volumes:
      - /path/on/your/machine/data:/data:ro
```

and use the path inside the container, e.g. `sqlite:////data/shop/shop.sqlite`.
With Helm, mount the files through a volume in your values instead.

### Worked example: three engines in one deployment

A local deployment connected to a Postgres database in the bundled `postgres`
service, a MySQL database running in a separate container called
`warehouse-mysql`, and two SQLite files:

```sh
# 1. Let the Auto Ontology containers reach the MySQL container by name
docker network connect auto-ontology_default warehouse-mysql

# 2. In .env (one line; never commit .env, it is git-ignored)
CONNECTION_STRINGS=postgresql://ao_reader:<password>@postgres:5432/sales,mysql://ao_reader:<password>@warehouse-mysql:3306/dw,sqlite:////data/shop/shop.sqlite,sqlite:////data/hr/hr.sqlite

# 3. Mount ./data read-only as shown above, then recreate the two services
docker compose up -d auto-ontology ingestion-service
```

The ingestion service ingests every connection at startup (and then every
`INGEST_INTERVAL_HOURS`, default 24). With semantic compilation enabled
(`SEMANTIC_COMPILATION_ENABLED=true`, or the toggle in Settings), it then
builds the ontology for each new database, which takes from a few minutes for a
small database to much longer for one with hundreds of tables.

### Adding a connection through the API

The same steps as the UI form, scriptable with an
[API token](./docs/authentication.md#api-tokens) of an admin account:

```sh
CONN='{"connection":{"type":"mysql","host":"warehouse-mysql","port":"3306","user":"ao_reader","password":"<password>","database":"dw","schemas":["dw"],"table_deny_regex":"^tmp_"}}'

# Test first: returns {"success": true, "schemas": [...]}
curl -s -X POST "$AUTO_ONTOLOGY_URL/api/connections/test" \
  -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" -H 'content-type: application/json' -d "$CONN"

# Then save it; ingestion starts on its own
curl -s -X POST "$AUTO_ONTOLOGY_URL/api/connections" \
  -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" -H 'content-type: application/json' -d "$CONN"
```

`PUT /api/connections/{database_name}` replaces a connection and
`DELETE /api/connections/{database_name}` removes it together with its
ingested catalog.

### Check that it worked

```sh
# Databases Auto Ontology has ingested, with the time of the last pull
curl -s -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" "$AUTO_ONTOLOGY_URL/api/datasources/dbs"

# Whether the ontology build is running and when it last succeeded
curl -s -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" "$AUTO_ONTOLOGY_URL/api/semantic-compilation/status"

# Ingestion and compilation progress, per database
docker logs -f auto-ontology-ingestion-service 2>&1 | grep -E "Data ingestion|Compilation complete|failed"
```

Common problems:

| Symptom | Likely cause |
| --- | --- |
| Database missing from `/api/datasources/dbs` after a restart | A typo in the URL, an unreachable host (`localhost` used from inside a container), or UI connections taking precedence over `CONNECTION_STRINGS`; the ingestion log names the failing connection |
| `connections: failed to open connector; skipping` in the log | Wrong credentials, a missing database, or a file path that does not exist inside the container |
| Database listed but no terms appear | The ontology build has not run yet, is still running, or its model calls fail; check `semantic-compilation/status` and look for `HTTP/1.1 5xx` in the log |
| SQLite or DuckDB file not found | The folder is not mounted into both containers, or the URL uses three slashes instead of four for an absolute path |

## Connectors, models, and predictions

### Sources

Auto Ontology connects to 12 engines:

- PostgreSQL
- MySQL
- Oracle
- Databricks
- Snowflake
- ClickHouse
- Trino
- Google BigQuery
- Apache Kyuubi
- HeavyDB
- Microsoft Fabric (Warehouse or Lakehouse SQL endpoint; optional install)
- DuckDB
- SQLite

Add connections under **Settings → Connections**, or list them in
`CONNECTION_STRINGS`. Step-by-step instructions and examples for each engine are in
[Connect your databases](#connect-your-databases). See [docs/connections.md](./docs/connections.md) for
URL schemes, scoping, and credential storage.

### Models

Auto Ontology uses four model roles. With an `nvapi-` key, each defaults to an
NVIDIA NIM on [build.nvidia.com](https://build.nvidia.com):

| Role            | Default model                           | What it does                                                                                                             |
| --------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `REASONING`     | `nvidia/nemotron-3.5-lightning-30b-a3b` | Runs the answering agent and `check_answerable`, builds the ontology, and detects PII                                    |
| `NON_REASONING` | `nvidia/nemotron-3.5-lightning-30b-a3b` | Rewrites follow-up questions, plans charts, writes PQL for predictions, and runs the quick steps of interactive analysis |
| `EMBED`         | `nvidia/nemotron-3.5-embed-1b`          | Indexes tables, columns, terms, and SQL attributes in pgvector, and matches each question to them                        |
| `RERANK`        | `nvidia/nemotron-3.5-rerank-8b`         | Picks the term that owns each bridge-table SQL attribute during compilation; not used to answer questions                |

To use self-hosted NIM or any OpenAI-compatible endpoint, set
`<ROLE>_ENDPOINT`, `<ROLE>_API_KEY`, and `<ROLE>_MODEL`. Any field you leave
unset falls back to `DEFAULT_MODELS_<FIELD>`, so the simplest setup fills in
`DEFAULT_MODELS_*` and overrides only what differs; `*_API_KEY` also falls back
to the legacy `NVIDIA_API_KEY`. Use models
that support structured output, and keep the embedding model the same for
ingestion and queries. [`.env.example`](./.env.example) documents every
variable.

### Predictions

Set `KUMO_RFM_API_URL` (and `KUMO_RFM_API_KEY` if your endpoint requires
one) to point the agent at KumoRFM, then turn predictions on with the
`kumo_prediction_enabled` feature flag, which is off by default: set
`KUMO_PREDICTION_ENABLED=true` or a `configurations` row, which takes
precedence. The URL alone does not enable predictions.
KumoRFM runs at the endpoint you set, outside Auto Ontology: to answer, the
agent sends it the rows of the tables its search turned up, up to
`KUMO_MAX_TABLES` (20 by default). A prediction that exceeds its table,
memory, or time budget is refused rather than truncated. Review what that
sends, and complete your organization's data review, before you enable it.

## Evaluate

[auto-ontology-eval](https://github.com/NVIDIA/auto-ontology-eval)
measures the accuracy lift: it asks one model a fixed question set with and
without the ontology on [NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) and
scores both. Run it on a public benchmark such as BIRD, or on
[your own questions and gold SQL](https://github.com/NVIDIA/auto-ontology-eval#evaluate-your-own-data).

## Contributing

We welcome contributions: bug fixes, connectors, documentation, and examples.
Please read the
[Contributing Guidelines](https://github.com/NVIDIA/auto-ontology/blob/main/CONTRIBUTING.md)
before submitting pull requests.

To integrate an agent platform, application, or storage provider with
Auto Ontology,
[open an integration request](https://github.com/NVIDIA/auto-ontology/issues/new?template=integration.yml).

## Reference

| Topic                                   | Doc                                                  |
| --------------------------------------- | ---------------------------------------------------- |
| Kubernetes deployment with Helm         | [DEPLOYMENT.md](./DEPLOYMENT.md)                     |
| Architecture and pipeline steps         | [docs/architecture.md](./docs/architecture.md)       |
| Connections, scoping, and Vault         | [docs/connections.md](./docs/connections.md)         |
| Authentication, SSO, and API tokens     | [docs/authentication.md](./docs/authentication.md)   |
| Conversation API                        | [docs/conversation-api.md](./docs/conversation-api.md) |
| MCP server                              | [docs/mcp.md](./docs/mcp.md)                         |
| REST API                                | [docs/openapi/auto-ontology-api.json](./docs/openapi/auto-ontology-api.json) |

## License

Auto Ontology is licensed under the [Apache License, Version 2.0](./LICENSE).
SPDX identifier: `Apache-2.0`.

Each NVIDIA-authored source file in this repository carries an SPDX header
of the form:

```text
SPDX-FileCopyrightText: Copyright (c) 2024-2026, NVIDIA CORPORATION & AFFILIATES.
All rights reserved.
SPDX-License-Identifier: Apache-2.0
```

Third-party open-source components used by Auto Ontology are enumerated, with their
upstream licenses and project URLs, in
[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md). Components added by the
container images are listed separately in
[`CONTAINER_THIRD_PARTY_NOTICES.md`](./CONTAINER_THIRD_PARTY_NOTICES.md).

## Notice and Disclaimer

NOTICE AND DISCLAIMER: This software automatically retrieves, accesses or
interacts with external materials. Those retrieved materials are not
distributed with this software and are governed solely by separate terms,
conditions and licenses. You are solely responsible for finding, reviewing and
complying with all applicable terms, conditions, and licenses, and for
verifying the security, integrity and suitability of any retrieved materials
for your specific use case. This software is provided "AS IS", without warranty
of any kind. The author makes no representations or warranties regarding any
retrieved materials, and assumes no liability for any losses, damages,
liabilities or legal consequences from your use or inability to use this
software or any retrieved materials. Use this software and the retrieved
materials at your own risk.

External materials Auto Ontology interacts with at run time:

- Model endpoints you configure, by default the NVIDIA API catalog
  (`integrate.api.nvidia.com`, `ai.api.nvidia.com`), under each provider's and
  model's terms.
- The KumoRFM service, only when `KUMO_RFM_API_URL` is set, under Kumo's terms.
- Your source databases, under your agreements for those systems.

## Security

Report security vulnerabilities as described in [SECURITY.md](./SECURITY.md).
