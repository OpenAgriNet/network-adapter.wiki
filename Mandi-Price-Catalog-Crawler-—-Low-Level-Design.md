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
### Main Flow Logic — Full End-to-End Flow

Everything above, in one diagram: from the adapter starting up, through config, through the trigger chain, through the mandi job itself, to the catalogue landing on the network.

```mermaid
flowchart TD
    START(["Adapter starts:\ncmd/adapter/main.go run()"]) --> INIT["initCrawler()"]
    INIT --> CFGREAD["config/local-beckn-one-bpp.yaml\nplugins.crawler.config read here\n(no mandi-specific keys)"]
    CFGREAD --> MGRC["mgr.Crawler(ctx, registry, cfg.Crawler)"]
    MGRC --> NEWC["Provider.New(ctx, registry,\nmetadataLookup, config)"]
    NEWC --> SCHED["Scheduler.Start(ctx)"]

    SCHED --> OLDTICKS["pollTick / syncTick / parkSweepTick\n(existing crawl-and-push job,\nuntouched)"]
    SCHED --> NEWTICK["pipelineTick — NEW"]

    NEWTICK --> ASKSB["ProviderRecord(ctx, bindingKey)\non sunbirdRegistry"]
    ASKSB --> ACTS["record.Actions map:\nselect, publish"]
    ACTS --> FILTER{"publish action present?"}
    FILTER -- No --> ORPHAN["No publish pipeline for this\ncapability — nothing to run"]
    FILTER -- Yes --> READ["Read its Mappings field"]
    READ --> FINDYAML["pkg/plugin/implementation/MandiPrice/\ncataloguepublish-agmarket/mandi-price-agmarket.yaml"]

    FINDYAML --> DUE{"schedule.at reached, and\nnot already run today?"}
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

**Reading it top to bottom:** the adapter starts and reads the config file, which builds the crawler and starts its clock. That clock now runs a fourth tick alongside its three existing ones. This new tick doesn't read a config list of jobs — it calls `ProviderRecord(ctx, bindingKey)` on the same registry the crawler already holds, the exact method the network's `select` path already calls, and looks for a `"publish"` entry in the actions that comes back. That entry's `Mappings` field is the pipeline YAML's location, handed over by the registry, never derived or guessed. No `"publish"` action means no pipeline to run for that capability — a clean, unambiguous stop. Only once a path is in hand does the schedule check happen, and only then does the pipeline itself run: log in, fetch, match, check, dedupe, build, and publish — ending either as a published catalogue on Discovery, or a reported failure, never a silent partial success.


### 4.1 Sunbird RC — the data we get

For the mandi job, the crawler needs to know who it's publishing as, whether it's actually allowed to, and where its pipeline lives. All three come from **Sunbird RC**, a different network directory than the one used above.

**This is the real record, exactly as Sunbird RC answers it today** — one action, `select`, which is how the network already answers a live price lookup:

```json
{
    "totalCount": 1,
    "data": [
        {
            "bindingKey": "agmarknet|openagrinet:MandiPrice",
            "participantId": "agmarknet",
            "osUpdatedAt": "2026-09-15T10:44:49.073Z",
            "capabilityCode": "openagrinet:MandiPrice",
            "osCreatedAt": "2026-09-15T10:44:49.073Z",
            "actions": [
                {
                    "osUpdatedAt": "2026-09-15T10:44:49.073Z",
                    "method": "GET",
                    "osUpdatedBy": "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4",
                    "osid": "1-a2b8577c-d032-4e7c-b5f9-82d969f572cd",
                    "retryMax": 2,
                    "path": "/v1/fetch-agmarknet-vistaar",
                    "mappings": "https://raw.githubusercontent.com/OpenAgriNet/helmcharts/release-0.0.1/quick-start/config/mappings/agmarknet/mandi-price.select.yaml",
                    "osCreatedAt": "2026-09-15T10:44:49.073Z",
                    "timeoutMs": 15000,
                    "osCreatedBy": "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4",
                    "action": "select",
                    "status": "active"
                }
            ],
            "osUpdatedBy": "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4",
            "osCreatedBy": "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4",
            "osid": "1-8d35a40f-049f-4af4-81c5-b6760e2b1fee",
            "osOwner": [
                "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4"
            ],
            "status": "active"
        }
    ]
}
```

**Proposed — the same record, one new entry added to `actions`:**

```json
{
    "totalCount": 1,
    "data": [
        {
            "bindingKey": "agmarknet|openagrinet:MandiPrice",
            "participantId": "agmarknet",
            "osUpdatedAt": "2026-09-15T10:44:49.073Z",
            "capabilityCode": "openagrinet:MandiPrice",
            "osCreatedAt": "2026-09-15T10:44:49.073Z",
            "actions": [
                {
                    "osUpdatedAt": "2026-09-15T10:44:49.073Z",
                    "method": "GET",
                    "osUpdatedBy": "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4",
                    "osid": "1-a2b8577c-d032-4e7c-b5f9-82d969f572cd",
                    "retryMax": 2,
                    "path": "/v1/fetch-agmarknet-vistaar",
                    "mappings": "https://raw.githubusercontent.com/OpenAgriNet/helmcharts/release-0.0.1/quick-start/config/mappings/agmarknet/mandi-price.select.yaml",
                    "osCreatedAt": "2026-09-15T10:44:49.073Z",
                    "timeoutMs": 15000,
                    "osCreatedBy": "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4",
                    "action": "select",
                    "status": "active"
                },
                {
                    "action": "publish",
                    "mappings": "pkg/plugin/implementation/MandiPrice/cataloguepublish-agmarket/mandi-price-agmarket.yaml",
                    "status": "active"
                    // osid, osCreatedAt/By, osUpdatedAt/By: assigned by
                    // Sunbird RC the moment this entry is actually created —
                    // not invented here, since it doesn't exist yet.
                }
            ],
            "osUpdatedBy": "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4",
            "osCreatedBy": "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4",
            "osid": "1-8d35a40f-049f-4af4-81c5-b6760e2b1fee",
            "osOwner": [
                "e4516ac6-c7bb-4d98-907c-1f0cfc9164e4"
            ],
            "status": "active"
        }
    ]
}
```

`select`'s `mappings` field happens to be hosted on GitHub for that one — but nothing about the field requires that. It's carried verbatim, "this type does not interpret it" (§4.3 below). **For `publish`, we keep it local**: the value is the same real, already-existing repo path — `pkg/plugin/implementation/MandiPrice/cataloguepublish-agmarket/mandi-price-agmarket.yaml`. No convention to follow, no name to derive — the registry record just says where it is, in whatever form fits: a URL for `select` today, a local path for `publish`.

`select` also carries `method`, `path`, `timeoutMs`, `retryMax` — a live HTTP call the router uses per request. `publish` doesn't need those: nothing calls it per-request, so those fields are simply left out of its entry, exactly the way the model already allows (`ActionPlan`'s fields are all independent per action).

| We ask for | We get back |
|---|---|
| Provider ID | Which seller this is (`agmarknet`) |
| Capability ID | What it's allowed to serve (`openagrinet:MandiPrice`) |
| Binding Key | Proof this provider is really tied to this capability |
| Actions | Every action this provider serves — `select` for live lookups, `publish` for the catalogue pipeline, each with its own shape |

### 4.2 Map the capability, verify before publishing

Before the crawler runs the mandi job, it checks with Sunbird RC that this exact provider is really registered for this exact capability. If Sunbird RC doesn't confirm the binding, the job is refused — it never runs on a hunch.

```mermaid
flowchart TD
    A[Crawler about to run\nthe mandi job] --> B{Sunbird RC confirms\nprovider + capability bound?}
    B -- No --> C[Refuse. Do not run.]
    B -- Yes --> D[Go ahead]
```

### 4.3 Finding the YAML — filter the actions for `publish`

The registry record already lists every action this provider serves. The crawler doesn't need to guess a folder name from the capability string at all — it just looks for the one action named `publish`:

```mermaid
flowchart TD
    A["ProviderRecord for\nagmarknet | openagrinet:MandiPrice"] --> B["Its actions list:\nselect, publish"]
    B --> C{"Filter: action == publish"}
    C -- Not present --> D["No publish pipeline for\nthis capability — nothing to run"]
    C -- Found --> E["Read that action's\nmappings field"]
    E --> F["pkg/plugin/implementation/MandiPrice/\ncataloguepublish-agmarket/mandi-price-agmarket.yaml"]
```

This lands on the real, already-existing file at `pkg/plugin/implementation/MandiPrice/cataloguepublish-agmarket/mandi-price-agmarket.yaml` — but the crawler never assumed that path from the capability name. The registry told it directly.

**Why this is better than deriving the folder from the capability name:**

| | Deriving from the name | Filtering the actions |
|---|---|---|
| What decides the location | A naming convention (`openagrinet:MandiPrice` → `MandiPrice/`) that has to hold everywhere | The registry record itself — one field, one source of truth |
| If the convention breaks (folder renamed, capability doesn't match a folder 1:1) | Silent mismatch, or a guess that's wrong | Impossible — the path comes from data, not a guess |
| A capability with no publish pipeline | Ambiguous — is a missing folder an error, or just "not implemented yet"? | Clean — the `publish` action simply isn't in the list |
| Code needed in `sunbirdRegistry` | None | **Also none** — confirmed against the real code: `ProviderRecord.Actions` is already `map[string]ActionPlan`, generic over any action name. It doesn't know or care that `"publish"` is new. |

The `select` action already uses this exact same field (`mappings`) to point at a JSONata mapping file the network fetches. `publish` reuses the identical mechanism to point at a pipeline YAML instead — same field, same registry entity, a different kind of thing living behind it. `ActionPlan.Mappings`'s own doc comment already says as much: *"carried verbatim... this type does not interpret it."* Nothing here fights that contract.

**What this actually takes to build — the full change set:**

| Change | Where | Kind |
|---|---|---|
| Add one `"publish"` action entry to mandi's `ProviderSchema` record | Sunbird RC's data (the registry itself) | Data, not code |
| Call `ProviderRecord(ctx, bindingKey)` from `pipelineTick`, and filter `record.Actions["publish"]` | New code inside `catalogcrawler` | Small — one existing method, one map lookup |
| Read `Mappings` as a pipeline YAML path when the action is `"publish"` (as opposed to a fetchable mapping URL, its `select` use) | Same new code | A second, documented interpretation of an already-generic field |
| Anything in `sunbirdRegistry` itself | — | **Nothing.** Verified: the type it returns is already generic over action names. |

Three of those four rows are the crawler's own new logic. The registry side is a data entry, not a deployment of new code.

### 4.4 The YAML — business logic for steps and calls

Once found, the crawler reads the one file that spells out every step and every call it needs to make:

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

### 4.5 The Go code that runs the YAML

The YAML doesn't run itself. Something inside the crawler has to read `pipeline:`, take each step in order, and actually make the call it names. That's real Go code, added inside the crawler, split into two layers:

```mermaid
flowchart TD
    Y[pipeline: steps\nfrom the YAML] --> R["Shared runner\n(generic — same code for every capability)"]
    R -->|uses: http.get| G1["Log in, call the mapping's URL,\nrun the request/response through JSONata"]
    R -->|uses: join / dedupe| G2["Generic row matching\nand duplicate removal"]
    R -->|"uses: derive (mandi's own rule)"| C1["MandiPrice's own code:\ncoordinate quality verdicts"]
    R -->|"catalog build\n(mandi's own rule)"| C2["MandiPrice's own code:\n256-geometry chunking"]
```

**1. The shared runner — one core piece, used by every capability.** It knows how to carry out the four generic steps any pipeline YAML can use: `http.get` (log in if the YAML's `upstream.auth` says to, call the mapping's endpoint, run the JSONata mapping named in `with.mapping` on both the request and the response), `join`, and `dedupe`. This part doesn't know anything about mandi specifically — the same code runs a weather pipeline's `http.get` step exactly the same way.

**2. Mandi's own custom logic — lives in mandi's own plugin folder.** Some behaviour is too specific to one capability to write as a generic rule. This repo already has a place for exactly that: every capability plugin (`pkg/plugin/implementation/MandiPrice/`, `WeatherObservation/`, and the rest) has its own `prerequisites.go`, reserved — in its own words — for *"the work a mapping cannot express."* Mandi's own custom logic for the publish pipeline is:

| Custom logic | Why it can't just be a generic step |
|---|---|
| Judging a coordinate as `ok` / `missing` / `suspect` / `outOfBounds` | A specific rule order matters — checking "same value in both fields" (a copy-paste defect) has to run before the bounding-box check, or a bad coordinate gets the wrong verdict |
| Splitting a state's markets so no catalogue exceeds Discovery's 256-geometry limit | The limit is *cumulative per catalogue*, not a simple row count — a market with no usable coordinate costs nothing against the budget |

This logic isn't invented new. It's ported — copied faithfully, not rewritten — from the mandi tool (`tools/publish/mandi_publish`) that's already been run against real Agmarknet data and already has tests proving it right. The generic runner calls into it exactly the way it calls a generic step, so a pipeline author never has to know which parts are shared and which are mandi's own.

### 4.6 Create a catalogue when triggered

When the crawler's clock reaches the time in `schedule.at`, it runs the file's steps in order: log in, fetch states, fetch markets, fetch prices per state, match everything up, check quality, remove duplicates, then build one catalogue file per state.

### 4.7 The crawler publishes the catalogue

Once built, the crawler sends each catalogue straight to the network's publish address — **not** the same address it uses for catalogues it crawls from elsewhere. This is a second way out of the crawler, alongside the existing push.

```mermaid
flowchart LR
    A[Catalogue built] --> B[POST to /publish]
    B --> C[provider-adapter]
    C -->|signs + forwards| D[Discovery]
```

### 4.8 What function serves this, and how it connects

| Piece | What it does | Connects to |
|---|---|---|
| Crawler's clock | Already ticking in the background | Starts the mandi check each tick |
| Sunbird RC | Confirms the provider/capability binding, and IS the source of the capability name | Checked first, every tick (§4.2) |
| The `publish` action | Names the pipeline YAML directly, in the registry record's own `mappings` field | Filtered out of `ProviderRecord.Actions`, no guessing (§4.3) |
| The YAML file | Names the steps, mappings, and publish target | Found inside that plugin's own `cataloguepublish-*/` folder |
| Crawler's database | Already used for its normal crawl bookkeeping | Will also remember "did this job run today" |
| The publish step | Sends the built catalogue out | Goes to the provider-adapter's `/publish`, separate from the crawler's usual push to Discovery |

The mandi job and the crawler's existing crawl-and-push job run in the same process and share the same clock — but nothing else. One consumes catalogues built elsewhere; the other builds and sends its own.

## 5. Config in Use — `config/local-beckn-one-bpp.yaml`

This is the one file that turns the crawler, and the mandi job inside it, on. **No new config key is needed for the mandi job at all** — the crawler's existing block is enough, because "where to find the pipeline" is derived from the capability name, not configured:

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
| `registry: sunbirdRegistry` | The directory the crawler asks to confirm mandi's binding, and where the capability name itself comes from (§4.2) |
| `crawler.config.dbDsn` | The database the crawler already keeps its own state in — now also remembers "did the mandi job run today" |
| `crawler.config.discoveryPushUrl` | Still required, for the crawler's *existing* crawl-and-push job. Untouched by mandi. |
| `modules: crawl` | Turns on `/crawl/trigger` and `/crawl/status` — a way to kick the crawler on demand, from outside |

**Why no per-capability or "root folder" line?** Two reasons this was deliberately left out:

1. A hand-typed capability→path list would duplicate what Sunbird RC already knows, and the two could quietly disagree — someone deregisters a capability in Sunbird RC and forgets to remove its config line.
2. A separate "pipeline root" setting would duplicate what the plugin folder naming *already* tells you — `pkg/plugin/implementation/MandiPrice/` already exists, already serves this exact capability, and is not something anyone configures per deployment. Pointing at a second, different location for the same capability's publish logic would only invite the two to drift apart.

## 6. What Actually Triggers It — the Real Function Chain

This traces the exact functions involved, from the adapter starting up to the mandi job actually running.

```mermaid
flowchart TD
    A["cmd/adapter/main.go\nrun()"] --> B["initCrawler()"]
    B --> R["mgr.Registry(ctx, cache, cfg.Registry)\nloads sunbirdRegistry"]
    R --> C["mgr.Crawler(ctx, registry, cfg.Crawler)\n(pkg/plugin/manager.go)"]
    C --> D["Provider.New(ctx, registry,\nmetadataLookup, config)\n(catalogcrawler.go)"]
    D --> E["reads config keys: dbDsn, discoveryPushUrl\n— nothing mandi-specific"]
    D -. holds onto registry for later use .-> SBR[("sunbirdRegistry\ninstance")]
    E --> F["Scheduler.Start(ctx)\n(scheduler.go)"]
    F --> G["Its usual ticks:\npollTick, syncTick, parkSweepTick\n— all untouched"]
    F --> H["NEW: pipelineTick — starts here"]

    H --> SBASK["ProviderRecord(ctx, bindingKey)\non the held sunbirdRegistry"]
    SBR -.-> SBASK
    SBASK --> ACTS["record.Actions\n(map[string]ActionPlan)"]
    ACTS --> FILTER{"publish action present?"}
    FILTER -- No --> ORPHAN["No publish pipeline for this\ncapability — nothing to run"]
    FILTER -- Yes --> READ["Read that action's\nMappings field"]
    READ --> FIND["pkg/plugin/implementation/MandiPrice/\ncataloguepublish-agmarket/mandi-price-agmarket.yaml"]
    FIND --> DUE{"schedule.at reached, and\nnot already run today?"}
    DUE -- No --> H
    DUE -- Yes --> J["Runs the mandi job\n(§4.4–4.7)"]
```

**In words:** the adapter's `run()` calls `initCrawler()`, which first loads the registry plugin (`mgr.Registry(...)`, configured as `sunbirdRegistry`) before it ever touches the crawler. That same `registry` value is passed into `mgr.Crawler(...)` and on into `Provider.New(...)` — so Sunbird RC isn't a separate side-channel, it's the exact registry object the crawler is holding the whole time. `Provider.New` reads only the crawler's existing config keys (`dbDsn`, `discoveryPushUrl`) — nothing mandi-specific — and starts the `Scheduler`. Three of its ticks are the crawler's existing job, untouched. The new fourth tick, `pipelineTick`, calls `sunbirdRegistry`'s already-existing `ProviderRecord(ctx, bindingKey)` — the same method the `select` path already calls — and looks in the returned `Actions` map for the key `"publish"`. If it's there, its `Mappings` field is the pipeline YAML's path, no guessing involved. If it's absent, there's simply no publish pipeline for that capability. Only once a path is in hand does the schedule check happen, and only then does the run itself start.


