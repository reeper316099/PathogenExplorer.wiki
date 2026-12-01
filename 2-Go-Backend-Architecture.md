# Go Backend Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md)
- [app.go](https://github.com/reeper316099/PathogenExplorer/blob/main/app.go)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md)
- [docs/SECURITY.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md)
- [docs/print-sample-plasmodium-falciparum.pdf](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/print-sample-plasmodium-falciparum.pdf)

</details>



The Go backend of PathogenExplorer is a synchronous, context-aware data processing and retrieval engine built atop **Wails v3** [docs/ARCHITECTURE.md:3-5](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L3-L5). It operates entirely locally without an external database server, orchestrating live queries across five public APIs (`internal/sources/*`), enforcing strict safety and caching constraints ([internal/netlayer](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/netlayer), [internal/cache](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/cache)), and exposing a strictly typed bound-method surface via `AppService` in [app.go](https://github.com/reeper316099/PathogenExplorer/blob/main/app.go) [README.md:81-89](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L81-L89).

---

## Core Packages & Architecture Big Picture

The backend logic is partitioned into modular, single-responsibility packages under `internal/`. Networking is strictly isolated to [internal/netlayer](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/netlayer), which acts as the sole gatekeeper for all outgoing HTTPS requests [docs/SECURITY.md:10-25](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L10-L25).

```mermaid
graph TD
    Title["Architecture Layering and Package Flow"]
    sub5["AppService Boundary"]
    UI["Frontend UI (TypeScript)"] -->|GetProfile / Search| AppSvc["AppService (app.go)"]
    
    sub4["Orchestration Layer"]
    AppSvc --> Resolver["resolve.Resolver (internal/resolve)"]
    AppSvc --> Builder["profile.Builder (internal/profile)"]
    AppSvc --> Merger["merge.Profile (internal/merge)"]
    
    sub3["Fetch & Caching Layer"]
    Resolver --> Fetcher["fetch.Fetcher (internal/fetch)"]
    Builder --> Fetcher
    Fetcher --> Cache["cache.Cache (internal/cache)"]
    Fetcher --> NetLayer["netlayer.Client (internal/netlayer)"]
    
    sub2["Source Adapters"]
    NetLayer --> Sources["internal/sources/* (ncbitax, ncbigenome, wikidata, wikipedia, medlineplus, bacdive)"]
    
    sub1["External APIs"]
    Sources --> External["NCBI Datasets · Wikidata SPARQL · Wikipedia REST · MedlinePlus · BacDive API"]
```
*Sources: [docs/ARCHITECTURE.md:12-35](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L12-L35), [app.go:30-66](https://github.com/reeper316099/PathogenExplorer/blob/main/app.go#L30-L66)*

---

## Query Execution Pipeline (`resolve` → `fetch` → `sources` → `merge` → `profile`)

When a user interacts with the application (e.g., searching for a pathogen or loading its profile), the backend executes a highly coordinated, context-cancellable pipeline that guarantees identity consistency via NCBI Taxon IDs [docs/ARCHITECTURE.md:37-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L37-L61).

```mermaid
sequenceDiagram
    autonumber
    title Query Execution Pipeline Trace
    participant UI as "TypeScript UI"
    participant App as "AppService (app.go)"
    participant Res as "Resolver (internal/resolve)"
    participant Prof as "Builder (internal/profile)"
    participant Fetc as "Fetcher (internal/fetch)"
    participant Net as "netlayer (internal/netlayer)"
    participant Src as "Sources (internal/sources/*)"

    UI->>App: "GetProfile(taxonID)"
    App->>Prof: "Builder.Build(ctx, taxonID)"
    Prof->>Res: "Resolve ID / Names"
    Res->>Fetc: "Fetch NCBI Taxonomy Record"
    Fetc->>Net: "HTTP GET (Allowlisted)"
    Net->>Src: "NCBI Tax API"
    Src-->>Net: "Raw Payload"
    Net-->>Fetc: "Cached / Network Response"
    Fetc-->>Prof: "Decoded Record"
    
    Note over Prof: "Concurrent fetch of Genome, Wikidata, Wikipedia, MedlinePlus, BacDive"
    
    Prof->>Fetc: "Fetch Section Data Concurrently"
    Fetc->>Net: "HTTP Requests per Source"
    Net->>Src: "Query External Endpoints"
    Src-->>Net: "Responses"
    Net-->>Fetc: "Cached Payload + SHA-256 Check"
    Fetc-->>Prof: "Section Data"
    
    Note over Prof: "merge.Profile combines sections into a unified model with provenance"
    Prof-->>App: "model.Profile"
    App-->>UI: "JSON Payload (Zod Validated)"
```
*Sources: [docs/ARCHITECTURE.md:37-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L37-L61), [docs/SECURITY.md:10-25](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L10-L25)*

1. **Resolution ([internal/resolve](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/resolve), [internal/search](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/search))**: Maps raw user input (scientific names, synonyms, common names, or taxon IDs) to authoritative NCBI Taxon IDs without silently guessing ambiguity [README.md:43-47](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L43-L47).
2. **Fetching ([internal/fetch](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/fetch), [internal/cache](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/cache), [internal/netlayer](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/netlayer))**: Enforces disk caching (capped at 200 MB), SHA-256 integrity validation, rate limiting, and strict HTTPS host allowlisting [README.md:86-88](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L86-L88).
3. **Source Adaptation (`internal/sources/*`)**: Decodes wire formats from NCBI, Wikidata, Wikipedia, MedlinePlus, and BacDive into typed Go structs while logging schema drift via [internal/diag](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/diag) [docs/ARCHITECTURE.md:25-27](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L25-L27).
4. **Aggregation & Merging ([internal/profile](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/profile), [internal/merge](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/merge), [internal/model](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/model), [internal/safety](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/safety))**: Evaluates concurrent section loads, attaches full provenance (`Sourced[T]`), handles source conflicts, calculates coverage metrics, and applies clinical safety filters [docs/ARCHITECTURE.md:21-23](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L21-L23).

*Sources: [docs/ARCHITECTURE.md:62-86](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L62-L86), [docs/SECURITY.md:10-91](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L10-L91)*

---

## Bound-Method API & Service Surface ([app.go](https://github.com/reeper316099/PathogenExplorer/blob/main/app.go))

The backend exposes exactly 21 methods via the Wails bridge on the `AppService` receiver [app.go:30-49](https://github.com/reeper316099/PathogenExplorer/blob/main/app.go#L30-L49). Every input is validated, and errors are returned as typed `APIError` payloads (`kind`, `message`, `retryAfterSec`) which are verified in TypeScript via Zod schemas [app.go:94-102](https://github.com/reeper316099/PathogenExplorer/blob/main/app.go#L94-L102).

For detailed signatures, argument validation rules, and test coverage, see [Bound Method API (app.go)](2.1-Bound-Method-API-app-go).

*Sources: [app.go:30-132](https://github.com/reeper316099/PathogenExplorer/blob/main/app.go#L30-L132), [docs/SECURITY.md:41-56](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L41-L56)*

---

## Child Pages & Detailed Architecture

The backend architecture is further detailed across the following child pages:

- **[Bound Method API (app.go)](2.1-Bound-Method-API-app-go)** — The 21 Wails-bound Go methods: signatures, argument validation, `EditLibrary` tagged union, `GetDashboard`, `RefreshOrganism`, and their tests.
- **[Search & Taxon Resolution](2.2-Search-Taxon-Resolution)** — [internal/search](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/search), [internal/resolve](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/resolve), [internal/seed](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/seed), [internal/browse](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/browse): name/ID resolution, synonyms, typo tolerance, disambiguation, and the offline lineage browse tree.
- **[External Data Sources](2.3-External-Data-Sources)** — `internal/sources/*` adapters for NCBI taxonomy/genome, Wikidata SPARQL, Wikipedia REST, MedlinePlus, and BacDive; licensing and field mapping.
- **[Networking, Caching & Fetch Layer](2.4-Networking-Caching-Fetch-Layer)** — [internal/netlayer](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/netlayer) host allowlist, rate limiting, retries, dedup; [internal/fetch](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/fetch) and [internal/cache](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/cache) disk cache, tags sidecar, 200 MB cap, SHA-256 integrity, and TTL/staleness.
- **[Profile Aggregation, Merge & Safety Filters](2.5-Profile-Aggregation-Merge-Safety-Filters)** — [internal/profile](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/profile), [internal/merge](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/merge), [internal/model](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/model), [internal/safety](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/safety): provenance, conflict retention, coverage metering, treatment safety rules, and audit.
- **[Library, Settings & Platform Services](2.6-Library-Settings-Platform-Services)** — [internal/library](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/library) (`library.json` v2, folders-as-labels, migration), [internal/settings](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/settings), [internal/export](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/export), [internal/opener](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/opener), [internal/compare](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/compare), [internal/diag](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/diag), and [internal/version](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/version).

*Sources: [README.md:94-98](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L94-L98), [docs/ARCHITECTURE.md:62-86](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L62-L86)*

---
