<html><head></head><body><h1>Mandi Price Catalog Crawler — LLD (Compact)</h1>
<pre><code class="language-mermaid">flowchart LR
    R[Sunbird RC: capability bound] --&gt; P[Polling Layer]
    Y[mandi-price-agmarket.yaml + mappings/] --&gt; P
    P --&gt;|schedule.at 00:00, not run today| E[Run Pipeline]
    E --&gt; F[Fetch Agmarknet] --&gt; M[JSONata mappings] --&gt; C[Build catalogue]
    C --&gt; PUB[POST /publish → provider-adapter :9200] --&gt;|signs+forwards| D[Discovery]
</code></pre>
<p>Runs <em>inside</em> the crawler process, on a <strong>separate path</strong> from the crawler's existing crawl-fetch-verify-push flow (untouched).</p>
<hr>
<h2>Part 1 — Catalogue Publish Pipeline</h2>
<h3>Folder structure</h3>
<pre><code class="language-text">MandiPrice/cataloguepublish-agmarket/
├── mandi-price-agmarket.yaml
└── mappings/
    ├── master-states.yaml
    ├── master-markets.yaml
    ├── market-commodity.yaml
    └── catalog.yaml
</code></pre>
<h3>Components</h3>
<ul>
<li><strong>YAML</strong> — pipeline metadata, inputs/env, upstream auth, <code>schedule.at</code>, ordered steps, catalogue grouping/render, publish config. Key fields: <code>metadata.capability</code> (e.g. <code>openagrinet:MandiPrice</code>), <code>schedule.at: "00:00"</code> (Asia/Kolkata).</li>
<li><strong>Logic</strong> — steps use existing primitives only (<code>http.get</code>, <code>join</code>, <code>derive</code>, <code>dedupe</code>); no arbitrary control flow. Auth lives under <code>upstream.auth</code> (e.g. <code>kind: tokenExchange</code>, token re-exchanged on 401/403); credentials are <code>secret: true</code>, env-only.</li>
<li><strong>Mapper</strong> — JSONata files under <code>mappings/</code>, referenced via each step's <code>mapping:</code> field.</li>
</ul>
<h3>Registry — Sunbird RC</h3>
<p>Supplies Provider ID, Capability ID, Binding Key, Schema (all currently "to be collected").</p>
<h3>Processing flow (12 steps, condensed)</h3>
<p>Collect from Registry → Build Source → Polling Layer discovers pipeline → Check catalogue-match logic → Execute publish workflow → Notify → Store output → Render format → Wait on data/response → Verify → Publish → Push to Distribution.</p>
<h3>Polling Layer</h3>
<p>Validates the full chain: parent folder → <code>cataloguepublish</code> impl → YAML parse → step/primitive resolution → mapping files exist → registry metadata → ready to execute.</p>
<p><strong>Multiple pipelines</strong> — each capability is declared explicitly in config, one key = one YAML path:</p>
<pre><code class="language-yaml">plugins.crawler.config:
  pipeline.openagrinet:MandiPrice: "MandiPrice/cataloguepublish-agmarket/mandi-price-agmarket.yaml"
  pipeline.openagrinet:WeatherObservation: "WeatherObservation/.../weather-observation-mausamgram.yaml"
</code></pre>
<ul>
<li>Config key's capability must <strong>match</strong> the YAML's <code>metadata.capability</code> (checked at startup — mismatch = Integrity error).</li>
<li>Each pipeline keeps its <strong>own</strong> <code>schedule.at</code>; nothing about an existing pipeline changes when a new one is added.</li>
<li>Why config, not folder-scanning: reviewable in one place; a folder on disk is inert until wired up.</li>
<li>Adding capability #2 = one config line + one new folder. Nothing else touched.</li>
</ul>
<p><strong>Safety invariants:</strong> one YAML per folder (unambiguous) · <code>metadata.capability</code> unique across all pipelines · independent schedules per pipeline · one bad pipeline's Integrity failure doesn't block others (checked per-pipeline).</p>
<p><strong>Where packages live:</strong> mounted, git-synced path — not baked into the image (needs rebuild to change) and not fetched over HTTP at runtime (a pipeline YAML is executable — auth/upstream — not catalog data, so remote fetch = new trust boundary). Matches the existing <code>otelsetup</code> git-url pattern.</p>
<p><strong>Restart safety:</strong> new migration <code>0008_pipeline_runs.sql</code> — one row per <code>(capability, run_date)</code>, checked before firing, written on run start. Same Postgres connection (<code>dbDsn</code>) the crawler already uses; same problem class the crawler already solved for its queue.</p>
<p><strong>Registry gate:</strong> before firing, polling layer confirms SunbirdRC actually binds this deployment's <code>participantId</code> to the pipeline's capability (<code>bindingKey = "&lt;participantId&gt;|&lt;capabilityCode&gt;"</code>, existing <code>ProviderRecordLookup</code> shape). Hard gate, not a warning — a deregistered capability must stop publishing even if its folder is still on disk.</p>
<h3>Integrity Check (validated in order)</h3>
<p>Parent folder exists → publish impl exists → YAML exists/valid → metadata present → steps valid → primitives supported → JSONata/mappings resolve → mappings dir accessible → registry metadata present → inputs/env present → auth configured → output config valid → publish config valid. Any failure reports an error for <strong>that pipeline only</strong>; others still run.</p>
<hr>
<h2>Part 2 — What Changes In The Crawler</h2>
<p><strong>Confirmed new:</strong> zero existing matches for <code>CataloguePipeline</code> in the codebase. We reuse the crawler's <em>clock and process</em>, not its data path.</p>
<h3>Two paths, not one</h3>

  | Existing crawl path | New mandi path
-- | -- | --
Trigger | sync tick | schedule.at 00:00
Steps | dequeue → download from remote index URL → verify signature → push to Discovery | fetch Agmarknet → transform → build catalogue → POST /publish
Shares with the other | process + clock only | process + clock only


<p><strong>One-liner:</strong> the crawler donates process, clock, DB and registry handle to a new pipeline runner that reads self-describing YAML packages from a mounted folder, gates each on the registry, runs each on its own daily schedule, and publishes straight to the provider-adapter's <code>/publish</code> — leaving the crawler's crawl-fetch-verify-push path untouched.</p></body></html>