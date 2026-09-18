# Mandi Price Catalog Crawler — Low Level Design

## 1. Introduction

This document explains how we plan to use the `catalogcrawler` plugin to publish mandi (Agmarknet) market prices onto the network automatically. It covers what the crawler already does today, what changes, and how the pieces connect.

## 2. Objective

**Use the crawler to publish the mandi catalogue automatically, on its own schedule — no one runs a command by hand.**

Today, the crawler only pulls in catalogues other people have already published. We want it to also *build and publish* the mandi catalogue itself, once a day, using the same process that's already running.

## 3. Existing Logic — What the Crawler Does Today

The crawler already has a working flow. It doesn't build anything — it finds catalogues that already exist somewhere else, checks they're genuine, and hands them to the network.

```mermaid
flowchart LR
    A[dediregistry\nnetwork directory] -->|"who's on this network,\nwhere's their catalogue"| B[Crawler finds\nthe catalogue's location]
    B --> C[Fetches the\ncatalogue blob]
    C --> D[Checks the signature\nis genuine]
    D --> E[Pushes it to\nDiscovery]
```

**Step by step:**

1. **Ask the directory (dediregistry)** — the crawler asks the network's directory which sellers exist and where each one's catalogue file lives.
2. **Fetch the catalogue** — download that file (a "blob") from wherever it's hosted.
3. **Check the signature** — confirm the file was really signed by that seller, using the key the directory gave us. Nothing gets accepted unsigned.
4. **Push it to Discovery** — send the verified content onward so buyers can search it.

This whole flow only works on catalogues **someone else already built and published**. It has no way to create a catalogue itself — that's the gap this project fills.

## 4. Proposed System

### 4.1 Sunbird RC — the data we get

For the mandi job, the crawler needs to know who it's publishing as, and whether it's actually allowed to. That comes from **Sunbird RC**, a different network directory than the one used above:

```mermaid
flowchart LR
    A[Sunbird RC] --> B[Provider ID]
    A --> C[Capability ID]
    A --> D[Binding Key]
    A --> E[Schema]
```

| We ask for | We get back |
|---|---|
| Provider ID | Which seller this is (`agmarknet`) |
| Capability ID | What it's allowed to serve (`openagrinet:MandiPrice`) |
| Binding Key | Proof this provider is really tied to this capability |
| Schema | The shape the published data must match |

### 4.2 Map the capability, verify before publishing

Before the crawler runs the mandi job, it checks with Sunbird RC that this exact provider is really registered for this exact capability. If Sunbird RC doesn't confirm the binding, the job is refused — it never runs on a hunch.

```mermaid
flowchart TD
    A[Crawler about to run\nthe mandi job] --> B{Sunbird RC confirms\nprovider + capability bound?}
    B -- No --> C[Refuse. Do not run.]
    B -- Yes --> D[Go ahead]
```

### 4.3 The YAML — business logic for steps and calls

Once cleared to run, the crawler follows one file that spells out every step and every call it needs to make:

```yaml
metadata:
  capability: openagrinet:MandiPrice
  provider: agmarknet

schedule:
  at: "00:00"

upstream:
  auth:
    kind: tokenExchange          # how to log in to Agmarknet

pipeline:
  - { id: states,        uses: http.get, with: { mapping: mappings/master-states.yaml } }
  - { id: masterMarkets, uses: http.get, with: { mapping: mappings/master-markets.yaml } }
  - { id: stateRows,     uses: http.get, with: { mapping: mappings/market-commodity.yaml } }
  - { id: join,          uses: join,     with: { on: marketId } }
  - { id: quality,       uses: derive,   with: { field: coordinateQuality } }
  - { id: dedupe,        uses: dedupe,   with: { key: marketId } }

catalog:
  render: { mapping: mappings/catalog.yaml }

publish:
  url: ${inputs.publishUrl}/publish
  accept: [ACCEPTED]
```

This one file names: which calls to make, which mapping file turns each call's answer into something usable, and where the finished catalogue gets sent. Nothing about *how* to make an HTTP call or *how* to build the catalogue lives in this file — that logic already exists and is proven; the file just says *when* and *with what inputs* to use it.

### 4.4 Create a catalogue when triggered

When the crawler's clock reaches the time in `schedule.at`, it runs the file's steps in order: log in, fetch states, fetch markets, fetch prices per state, match everything up, check quality, remove duplicates, then build one catalogue file per state.

### 4.5 The crawler publishes the catalogue

Once built, the crawler sends each catalogue straight to the network's publish address — **not** the same address it uses for catalogues it crawls from elsewhere. This is a second way out of the crawler, alongside the existing push.

```mermaid
flowchart LR
    A[Catalogue built] --> B[POST to /publish]
    B --> C[provider-adapter]
    C -->|signs + forwards| D[Discovery]
```

### 4.6 What function serves this, and how it connects

| Piece | What it does | Connects to |
|---|---|---|
| Crawler's clock | Already ticking in the background | Starts the mandi job at `schedule.at` |
| Sunbird RC | Confirms the provider/capability binding | Checked before every run (§4.2) |
| The YAML file | Names the steps, mappings, and publish target | Read fresh each run — not baked into the crawler's code |
| Crawler's database | Already used for its normal crawl bookkeeping | Will also remember "did this job run today" |
| The publish step | Sends the built catalogue out | Goes to the provider-adapter's `/publish`, separate from the crawler's usual push to Discovery |

The mandi job and the crawler's existing crawl-and-push job run in the same process and share the same clock — but nothing else. One consumes catalogues built elsewhere; the other builds and sends its own.

## 5. Config in Use — `config/local-beckn-one-bpp.yaml`

This is the one file that turns the crawler, and the mandi job inside it, on. Everything the crawler needs is set here, once:

```yaml
plugins:
  registry:
    id: sunbirdRegistry                # confirms provider/capability binding
    config:
      url: http://registry:8081/api/v1

  crawler:
    id: catalogcrawler
    config:
      dbDsn: "postgres://user:pass@localhost:5432/catalogcrawler"
      discoveryPushUrl: "https://discovery.example.org/beckn/catalog/publish"

      # WHERE to look. No capability is named here — the crawler does not
      # keep its own list of jobs. It asks Sunbird RC which capabilities
      # this deployment is bound to, then looks under this one root for a
      # matching folder. HOW to match: each immediate subfolder holds one
      # YAML, and that YAML's own metadata.capability must equal the
      # capability Sunbird RC confirmed — see §6.
      pipelineRoot: "pipelines"

modules:
  - name: crawl
    path: /crawl/
    handler:
      type: catalogCrawl
      authDisabled: true
```

**What each part is doing:**

| Line | Job |
|---|---|
| `registry: sunbirdRegistry` | The directory the crawler asks to confirm mandi's binding (§4.2) |
| `crawler.config.dbDsn` | The database the crawler already keeps its own state in — now also remembers "did the mandi job run today" |
| `crawler.config.discoveryPushUrl` | Still required, for the crawler's *existing* crawl-and-push job. Untouched by mandi. |
| `pipelineRoot` | The one new line. Says *where* pipeline folders live — never *which* capability to run. That comes from Sunbird RC, at runtime (§6). |
| `modules: crawl` | Turns on `/crawl/trigger` and `/crawl/status` — a way to kick the crawler on demand, from outside |

**Why not a per-capability line?** A hand-typed `pipeline.openagrinet:MandiPrice: <path>` would duplicate what Sunbird RC already knows, and the two could quietly disagree — someone deregisters a capability in Sunbird RC and forgets to remove its config line, and the crawler keeps trying to run something it's no longer allowed to. Asking Sunbird RC first means there's exactly one place that decides "what are we allowed to publish," and config only has to say where to go looking for it.

## 6. What Actually Triggers It — the Real Function Chain

This traces the exact functions involved, from the adapter starting up to the mandi job actually running.

```mermaid
flowchart TD
    A["cmd/adapter/main.go\nrun()"] --> B["initCrawler()"]
    B --> R["mgr.Registry(ctx, cache, cfg.Registry)\nloads sunbirdRegistry"]
    R --> C["mgr.Crawler(ctx, registry, cfg.Crawler)\n(pkg/plugin/manager.go)"]
    C --> D["Provider.New(ctx, registry,\nmetadataLookup, config)\n(catalogcrawler.go)"]
    D --> E["reads config keys: pipelineRoot,\ndbDsn, discoveryPushUrl"]
    D -. holds onto registry for later use .-> SBR[("sunbirdRegistry\ninstance")]
    E --> F["Scheduler.Start(ctx)\n(scheduler.go)"]
    F --> G["Its usual ticks:\npollTick, syncTick, parkSweepTick\n— all untouched"]
    F --> H["NEW: pipelineTick — starts here"]

    H --> SBASK["Ask sunbirdRegistry:\nwhat capability is THIS\nprovider bound to?"]
    SBR -.-> SBASK
    SBASK --> GOTCAP["Got: openagrinet:MandiPrice\n+ its binding key"]
    GOTCAP --> FIND["Look under pipelineRoot for a\nsubfolder whose YAML's own\nmetadata.capability matches"]
    FIND --> FOUND{"Found a matching\nYAML on disk?"}
    FOUND -- No --> ORPHAN["Registered, but no YAML —\nreport it, do nothing"]
    FOUND -- Yes --> DUE{"schedule.at reached, and\nnot already run today?"}
    DUE -- No --> H
    DUE -- Yes --> J["Runs the mandi job\n(§4.3–4.5)"]
```

**In words:** the adapter's `run()` calls `initCrawler()`, which first loads the registry plugin (`mgr.Registry(...)`, configured as `sunbirdRegistry`) before it ever touches the crawler. That same `registry` value is passed into `mgr.Crawler(...)` and on into `Provider.New(...)` — so Sunbird RC isn't a separate side-channel, it's the exact registry object the crawler is holding the whole time. `Provider.New` reads `config/local-beckn-one-bpp.yaml`'s `crawler.config` block, including the new `pipelineRoot` line, and starts the `Scheduler`. Three of its ticks are the crawler's existing job, untouched. The new fourth tick, `pipelineTick`, **starts by asking Sunbird RC**, not by reading a config list — it finds out which capability this provider is bound to, and only then goes looking under `pipelineRoot` for the one YAML that says it serves that same capability. Registered with no matching YAML on disk is reported and skipped, never guessed at. Only once a match is found does the schedule check (§4.4) and the run itself happen.

## 7. Main Flow Logic — Full End-to-End Flow

Everything above, in one diagram: from the adapter starting up, through config, through the trigger chain, through the mandi job itself, to the catalogue landing on the network.

```mermaid
flowchart TD
    START(["Adapter starts:\ncmd/adapter/main.go run()"]) --> INIT["initCrawler()"]
    INIT --> CFGREAD["config/local-beckn-one-bpp.yaml\nplugins.crawler.config read here"]
    CFGREAD --> MGRC["mgr.Crawler(ctx, registry, cfg.Crawler)"]
    MGRC --> NEWC["Provider.New(ctx, registry,\nmetadataLookup, config)"]
    NEWC --> SCHED["Scheduler.Start(ctx)"]

    SCHED --> OLDTICKS["pollTick / syncTick / parkSweepTick\n(existing crawl-and-push job,\nuntouched)"]
    SCHED --> NEWTICK["pipelineTick — NEW"]

    NEWTICK --> ASKSB["Ask Sunbird RC:\nwhat capability is this\nprovider bound to?"]
    ASKSB --> GOTCAP["Confirmed: openagrinet:MandiPrice"]
    GOTCAP --> FINDYAML["Look under pipelineRoot for the\nfolder whose YAML matches\nthat capability"]

    FINDYAML --> FOUND{"Matching YAML found?"}
    FOUND -- No --> ORPHAN["Bound in Sunbird RC, but no\nYAML on disk — report, skip"]
    FOUND -- Yes --> DUE{"schedule.at reached, and\nnot already run today?"}
    DUE -- No --> SCHED
    DUE -- Yes --> LOAD["Load mandi-price-agmarket.yaml\n+ its mappings/"]

    LOAD --> AUTH["Log in to Agmarknet\n(token exchange)"]
    AUTH --> FETCH1["Fetch states"]
    FETCH1 --> FETCH2["Fetch all markets + locations"]
    FETCH2 --> FETCH3["Fetch prices, one state at a time"]
    FETCH3 --> JOIN["Match prices to locations"]
    JOIN --> QUALITY["Check each location's quality"]
    QUALITY --> DEDUPE["Remove duplicate markets"]
    DEDUPE --> BUILD["Group by state,\nbuild catalogue files"]
    BUILD --> PUB["POST each catalogue\nto provider-adapter /publish"]

    PUB --> VERDICT{"Accepted?"}
    VERDICT -- Yes --> DONE["Published"]
    VERDICT -- "No / Partial" --> FAIL["Reported as failed"]

    PUB -.signs + forwards.-> DISC["Discovery\n(now searchable)"]
```

**Reading it top to bottom:** the adapter starts and reads the config file, which builds the crawler and starts its clock. That clock now runs a fourth tick alongside its three existing ones. This new tick doesn't start by reading a config list of jobs — it starts by **asking Sunbird RC** what this provider is actually bound to. Only once that comes back does it go looking under `pipelineRoot` for the matching YAML; a capability confirmed but with no matching file on disk is reported and skipped, never guessed at. Only after a match is found does the schedule check happen, and only then does the pipeline itself run: log in, fetch, match, check, dedupe, build, and publish — ending either as a published catalogue on Discovery, or a reported failure, never a silent partial success.
