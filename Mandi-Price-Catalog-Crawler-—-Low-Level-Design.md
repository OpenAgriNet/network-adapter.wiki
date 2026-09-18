# Mandi Price Catalog Crawler — Low Level Design

**Part 1** — the plan: folder structure, YAML/Logic/Mapper, Registry, Processing Flow, Polling Layer, Integrity Check.
**Part 2** — what we change inside `catalogcrawler`, why, what we reuse, how the daily trigger works.

## At a Glance

```mermaid
flowchart LR
    R[Sunbird RC<br/>provider + capability] --> P[Polling Layer]
    Y[mandi-price-agmarket.yaml<br/>+ mappings/] --> P
    P -->|schedule.at 00:00| E[Run Pipeline]
    E --> F[Fetch Agmarknet]
    F --> M[JSONata mappings]
    M --> C[Build catalogue]
    C --> PUB[POST /publish]
    PUB --> D[Discovery]
```

---

# Part 1 — Catalogue Publish Crawler (as planned)

## Objective

I want to use the crawler to automatically publish my catalogue for mandi — add these inside the crawler.

## Folder Structure

```text
MandiPrice/
│
├── cataloguepublish-agmarket/
│   └── <catalogue-publish implementation logic and code >
    │
    ├── mandi-price-agmarket.yaml
    │
    └── mappings/
       ├── master-states.yaml
       ├── master-markets.yaml
       ├── market-commodity.yaml
       └── catalog.yaml
```

## Components

### 1. YAML

Defines the complete catalogue pipeline: pipeline metadata · inputs and environment variables · upstream API config · authentication · **trigger schedule** · ordered processing steps · data transformations · validation and quality checks · catalogue grouping and rendering · output config · publishing config · reporting.

Basic reference, trimmed to the shape (full draft: `dev_docs/publish-pipeline.v1.yaml` — has far more than we need):

```yaml
apiVersion: publish.oan/v1alpha1
kind: CataloguePipeline

metadata:
  name: mandi-price
  capability: openagrinet:MandiPrice   # maps pipeline to provider/capability
  provider: agmarknet

schedule:
  at: "00:00"                          # midnight, every day
  timezone: Asia/Kolkata

inputs:
  baseUrl:    { env: MANDI_API_URI }
  publishUrl: { env: MANDI_PUBLISH_URL }

upstream:
  baseUrl: ${inputs.baseUrl}
  auth:
    kind: tokenExchange

pipeline:
  - id: states
    uses: http.get
    with:
      mapping: mappings/master-states.yaml
    out: states
  # ...remaining steps: masterMarkets, stateRows, join, quality, dedupe

catalog:
  groupBy: stateCode
  identity:
    catalogId: catalog:mandi-price:${slug}
  render:
    mapping: mappings/catalog.yaml

publish:
  url: ${inputs.publishUrl}/publish
  accept: [ACCEPTED]
```

Identifies the pipeline as `mandi-price`, associates it with `openagrinet:MandiPrice`, and `metadata.provider` maps it to the provider. `schedule.at: "00:00"` is mandi's own answer to "how often" — once a day, midnight.

### 2. Logic

The logic is the pipeline steps and their conditions. The YAML uses existing execution primitives — `http.get`, `join`, `derive`, `dedupe` — and introduces no arbitrary control flow: it selects and parameterizes tested primitives implemented by the execution engine.

**Auth is also in the YAML**, not a separate secret file. It lives under `upstream.auth` and every `http.get` against that upstream uses it automatically:

```yaml
upstream:
  baseUrl: ${inputs.baseUrl}
  auth:
    kind: tokenExchange              # the primitive that knows how to log in
    request:
      method: POST
      path: /v1/generate-dynamic-token-agmarknet
      body:
        access_name: ${inputs.tokenUser}
        password: ${inputs.tokenSecret}
    token:
      at: $.token                    # where in the response the token is
      carriedAs: query               # rides in the query string, not a header
      name: token
      reexchangeOn: [401, 403]       # re-login automatically on these statuses
```

`tokenUser`/`tokenSecret` are `secret: true` inputs, env-only (never a CLI flag) so credentials never reach shell history or `ps`. `kind: tokenExchange` is itself a primitive — same rule as the others: the YAML picks and parameterizes, it doesn't invent auth logic. An upstream needing API-key or OAuth would need its own `kind:` added to the engine.

### 3. Mapper

Mapper files hold the JSONata transformation logic. The YAML references them with the `mapping:` field:

```yaml
mapping: mappings/master-states.yaml      # upstream states  → state list
mapping: mappings/master-markets.yaml     # upstream markets → market master
mapping: mappings/market-commodity.yaml   # per-state rows   → market+commodity
mapping: mappings/catalog.yaml            # collection       → Beckn catalogue
```

JSONata expressions transform upstream payloads into the structures the next step needs. JSONata is already the dialect used by every mapping file in this repo.

### Relationship Between Components

```mermaid
flowchart LR
    A[MandiPrice] --> B[cataloguepublish]
    A --> C[mandi-price.yaml]
    C --> D[Pipeline Logic]
    C --> E[JSONata Mapping References]
    E --> F[mappings/]
    F --> G[Mapping Files]
    B --> C
```

The YAML connects pipeline steps to mapping files, resolved from `mappings/` at execution.

---

## Registry — Sunbird RC

The registry component is **Sunbird RC**. The system collects the required provider and capability metadata from it.

```mermaid
flowchart LR
    A[Sunbird RC Registry] --> B[Provider ID]
    A --> C[Capability ID]
    A --> D[Binding Key]
    A --> E[Schema]
    A --> F[Other Registry Metadata]
```

| Provider ID | Capability ID | Binding Key | Schema |
| --- | --- | --- | --- |
| To be collected from Sunbird RC | To be collected from Sunbird RC | To be collected from Sunbird RC | To be collected from Sunbird RC |

---

## Processing Flow

```mermaid
flowchart TD
    A[Collect from Registry] --> B[Build Source]
    B --> C[Polling Layer]
    C --> D[Check for Catalogue Match Logic]
    D --> E[Catalogue Publish]
    E --> F[Trigger Catalogue Notification]
    F --> G[Store in Blob]
    G --> H[Create Format]
    H --> I[Waiting / Data Waiting]
    I --> J[Verify / Vanity Request]
    J --> K[Publish]
    K --> L[To Distribution]
```

| # | Step | What happens |
|---|---|---|
| 1 | Collect from Registry | Retrieve provider and capability metadata from Sunbird RC — provider ID, capability ID, binding key, schema |
| 2 | Build Source | Identify and prepare the source implementation for the MandiPrice catalogue-publish workflow |
| 3 | Polling Layer | Discover the available catalogue-publish logic; check the required implementation exists |
| 4 | Check for Catalogue Match Logic | Verify the catalogue-matching logic is available for the MandiPrice capability |
| 5 | Catalogue Publish | Locate and execute the catalogue-publish workflow defined by the YAML pipeline |
| 6 | Trigger Catalogue Notification | Signal that catalogue processing/publication has started or completed |
| 7 | Store in Blob | Store the generated catalogue output or intermediate result, where applicable |
| 8 | Create Format | Generate the required catalogue format using the rendering and mapping logic |
| 9 | Waiting / Data Waiting | Wait for required data, processing result, or downstream response |
| 10 | Verify / Vanity Request | Verify the generated catalogue or issue the required verification request |
| 11 | Publish | Publish the validated catalogue through the configured publishing endpoint |
| 12 | To Distribution | Make the published catalogue available to the distribution / discovery layer |

---

## YAML-to-Mapping Connection

```mermaid
flowchart TD
    A[mandi-price.yaml] --> B[Pipeline Step]
    B --> C[uses: http.get]
    C --> D[mapping: mappings/master-states.yaml]

    A --> E[Pipeline Step]
    E --> F[uses: http.get]
    F --> G[mapping: mappings/master-markets.yaml]

    A --> H[Pipeline Step]
    H --> I[uses: http.get]
    I --> J[mapping: mappings/market-commodity.yaml]

    A --> K[Catalogue Render Step]
    K --> L[mapping: mappings/catalog.yaml]
```

### Example Pipeline Step

```yaml
- id: states
  when: ${inputs.states} = []
  uses: http.get
  with:
    path: /v1/fetch-agmarknet-master-data
    mapping: mappings/master-states.yaml
    local:
      token: "${auth.token}"
  else:
    const: ${inputs.states}
  out: states
```

Step named `states`. If no states are supplied it calls the upstream API; the response is transformed by `mappings/master-states.yaml`; the result is stored as `states`.

---

## Polling Layer

Discovers, validates, and executes the correct catalogue-publish implementation. Not just "does the folder exist" — it validates the complete relationship between the parent `MandiPrice` folder, the `cataloguepublish` implementation, the YAML pipeline, the JSONata logic, the mapping files, the registry metadata, and the execution primitives.

**Discovery:** locate `MandiPrice/` → check `cataloguepublish` exists → locate and parse the YAML → identify pipeline steps → resolve JSONata and mapping references → locate files under `mappings/` → identify required primitives → collect registry metadata → prepare for validation and execution.

### Integrity Check

| Component | Validation |
| --- | --- |
| Parent folder | `MandiPrice/` exists |
| Catalogue publish implementation | Required child folder or file exists |
| YAML file | Exists, is readable, and is valid YAML |
| Pipeline metadata | `apiVersion`, `kind`, and `metadata` are available |
| Pipeline steps | Every step has the required fields |
| `uses:` primitives | Every referenced primitive is supported |
| JSONata logic | Expressions are valid and resolvable |
| Mapping references | Every referenced mapping file exists |
| `mappings/` directory | Exists and is accessible |
| Registry metadata | Provider ID, capability ID, binding key, and schema are available |
| Inputs | Required inputs and environment variables are available |
| Authentication | Required credentials are configured |
| Output | Output directory and filename configuration are valid |
| Publish configuration | Publish URL and required settings are available |

### Integrity Validation Flow

```mermaid
flowchart TD
    A[Polling Layer] --> B{MandiPrice folder exists?}
    B -- No --> X[Report Missing Parent Folder]
    B -- Yes --> C{cataloguepublish exists?}
    C -- No --> Y[Report Missing Catalogue Publish Logic]
    C -- Yes --> D{YAML file exists?}
    D -- No --> Z[Report Missing YAML]
    D -- Yes --> E{YAML is valid?}
    E -- No --> W[Report YAML Validation Error]
    E -- Yes --> F{JSONata / Mapping References Resolve?}
    F -- No --> V[Report Missing or Invalid Mapping]
    F -- Yes --> G{Required Registry Metadata Available?}
    G -- No --> U[Report Missing Registry Metadata]
    G -- Yes --> H{Required Primitives Supported?}
    H -- No --> T[Report Unsupported Primitive]
    H -- Yes --> I[Validate Full Integrity]
    I -- Failed --> S[Report Integrity Error]
    I -- Passed --> J[Run Catalogue Publish]
    J --> K[Fetch Catalogue Data]
```

## Conceptual Summary

> **Sunbird RC provides the registry metadata. The polling layer discovers the MandiPrice parent folder and its catalogue-publish implementation. It reads the YAML pipeline, resolves the JSONata logic and mapping files under `mappings/`, validates the complete dependency and integrity structure, and then executes the supported primitives. The pipeline fetches and transforms the source data, creates the required catalogue format, stores or prepares the output, verifies it, publishes it, and sends it to the distribution layer.**

---

# Part 2 — What We're Changing In The Crawler, And Why

No new engine. What exists today, what we touch, what we reuse, how it runs daily.

## What the crawler does today

```mermaid
flowchart LR
    A[Every 30 sec: sync tick] --> B[Take next catalogue off the queue]
    B --> C[Download + check signature]
    C --> D[Send to Discovery]
```

The crawler already has a clock inside it. Every 30 seconds it asks "is there a catalogue waiting to go out?" and sends it. Already running — we reuse it, we don't build it.

## What we're changing

**One thing: where the last step sends the catalogue.**

Today it sends to Discovery (a `push`). We add a second version of that last step that sends to the adapter's publish endpoint (a `publish`), carrying the mandi catalogue payload.

```mermaid
flowchart LR
    A[Same clock<br/>same queue<br/>same fetch<br/>same verify] --> B{Last step}
    B --> C[Send to Discovery<br/>existing, unchanged]
    B --> D[Send to Publish endpoint<br/>NEW]
```

## Why

The mandi catalogue has to reach Discovery, and in this codebase that happens through `/publish` — not the crawler's current push. They're two different addresses with slightly different payload shapes: `/catalog/push` goes to Discovery directly, `/publish` goes to the adapter, which signs it and forwards it. Mandi's own working tool (`tools/publish/mandi_publish`) already publishes successfully through `/publish`, so we point the crawler's new step at the same place with the same proven payload shape.

## What we reuse

| Piece | Status |
|---|---|
| The clock — 30-second sync tick (`scheduler.go`) | Already exists, not touched |
| The queue — which catalogue goes next | Already exists, not touched |
| Download + signature check | Already exists, not touched |
| The payload — the resolved catalogue content | Same content, new address |

We only add the "send to publish endpoint" step. Everything before it stays as-is.

## How daily triggering works

The schedule lives **in the pipeline's own YAML** (`schedule.at: "00:00"`, Part 1 §1), not in a global crawler setting. "How often" is mandi's own decision, written beside the rest of mandi's pipeline — a second pipeline can say `schedule.at: "03:00"` and run at a different time without touching crawler config.

```mermaid
flowchart TD
    A[Crawler's existing clock ticks<br/>as it does today] --> B[Polling layer checks every pipeline YAML]
    B --> C{schedule.at reached<br/>and not already run today?}
    C -- No --> A
    C -- Yes, mandi-price 00:00 --> D[Trigger mandi-price pipeline]
    D --> E[Fetch, transform, build catalogue, publish]
```

This is the new logic added to the polling layer. The clock already ticks; what's new is that each tick asks every pipeline's YAML "is it your time yet?" instead of every pipeline sharing one fixed cadence. For mandi: midnight daily, fires once, and any later tick that day does nothing until the next midnight.

## One line summary

> The crawler's clock, queue, download, and verification stay exactly as they are. We add one new way for the last step to send the catalogue — to the publish endpoint instead of the push endpoint — and each pipeline's own YAML says when it should run, which the polling layer reads and acts on daily.
