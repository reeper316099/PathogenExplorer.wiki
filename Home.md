# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md)
- [docs/README.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/README.md)

</details>



PathogenExplorer is a cross-platform desktop reference application for infectious organisms (bacteria, viruses, fungi, protozoa, and helminths) designed around the principle of strict factual provenance [README.md:1-10](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L1-L10) [CHANGELOG.md:63-64](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L63-L64). Built on a Wails v3 Go and TypeScript architecture, the application aggregates live data from five open sources (NCBI, Wikidata, Wikipedia, MedlinePlus, and BacDive) without making assumptions, attributing every displayed value to its origin [README.md:1-10](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L1-L10).

```mermaid
graph TD
    subgraph Desktop_Topology_Natural_Language_to_Code_Entity_Space["Desktop Topology (Natural Language to Code Entity Space)"]
    UI["Frontend UI (TypeScript/Wails)"] -->|21 Bound Methods| AppGo["app.go: Bound API Surface"]
    AppGo --> Resolve["internal/resolve: Taxon Resolution"]
    AppGo --> Fetch["internal/fetch: Caching & NetLayer"]
    Resolve --> Sources["internal/sources/*: NCBI, Wikidata, etc."]
    Fetch --> Disk["Disk Cache (200MB, SHA-256)"]
    end
```

Sources: [README.md:74-92](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L74-L92), [CHANGELOG.md:35-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L35-L36)
Sources: [README.md:74-92](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L74-L92), [CHANGELOG.md:35-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L35-L36)

## Architecture & Desktop Topology

The application relies on a Wails v3 desktop topology where an operating system web view hosts a strict Content Security Policy (CSP) TypeScript user interface [README.md:74-78](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L74-L78). The frontend communicates with the Go backend through a surface of 21 typed bound methods exposed via [app.go](https://github.com/reeper316099/PathogenExplorer/blob/main/app.go) [README.md:79-80](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L79-L80) [CHANGELOG.md:35-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L35-L36). 

The backend architecture orchestrates name resolution ([internal/resolve](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/resolve)), parallel data fetching with disk caching ([internal/fetch](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/fetch), [internal/cache](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/cache)), polite host-allowlist networking ([internal/netlayer](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/netlayer)), and profile merging with safety constraints ([internal/profile](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/profile), [internal/merge](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/merge), [internal/safety](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/safety)) [README.md:81-89](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L81-L89).

```mermaid
graph LR
    subgraph Data_Flow_Pipeline["Data Flow Pipeline"]
    Query["User Input"] --> Resolve["internal/resolve"]
    Resolve --> Fetch["internal/fetch & netlayer"]
    Fetch --> Merge["internal/merge & profile"]
    Merge --> UI["TypeScript Frontend"]
    end
```

Sources: [README.md:81-92](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L81-L92)
Sources: [README.md:81-92](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L81-L92)

## Key Features

- **Smart Search & Taxon Resolution:** Handles scientific names, common names, old synonyms, and NCBI taxon IDs with typo tolerance and strict disambiguation [README.md:43-47](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L43-L47).
- **Five-Tab Organism Profiles:** Structures information into Overview, Biology, Genome, Disease & spread, and Treatment & prevention tabs [README.md:48-54](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L48-L54).
- **Provenance & Coverage Meter:** Tracks source attribution, record IDs, timestamps, conflict retention, and profile completeness metering [README.md:55-58](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L55-L58).
- **Dashboard & Nested Folders:** Automatically saves opened organisms into `library.json` v2 with disk usage metrics, out-of-date warnings, and nested folder management up to 6 levels deep [README.md:63-67](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L63-L67) [CHANGELOG.md:33-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L33-L36).
- **Offline Capability:** Operates offline using a local disk cache with SHA-256 integrity and TTL tracking [README.md:68](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L68) [README.md:86](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L86).

Sources: [README.md:41-71](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L41-L71), [CHANGELOG.md:33-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L33-L36)

## Repository Layout

The codebase is organized into modular packages managing distinct domains:
- Backend services and bound methods reside in root files and the `internal/` package tree [README.md:95](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L95) [CHANGELOG.md:35-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L35-L36).
- Frontend assets, components, and state management are located within the frontend directory [README.md:76](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L76).
- Verification scripts, seed generators, and command-line utilities are housed in `tools/` and `data/` [README.md:28](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L28) [CHANGELOG.md:116](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L116).
- Platform packaging configurations are managed under `build/` [docs/README.md:22](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/README.md#L22).

Sources: [README.md:28](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L28), [README.md:76](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L76), [README.md:95](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L95), [CHANGELOG.md:35-116](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L35-L116), [docs/README.md:22](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/README.md#L22)

---

## Child Pages

For detailed information on specific subsystems and workflows, refer to the child documentation pages:

- **[Getting Started & Development Workflow](1.1-Getting-Started-Development-Workflow)** — Instructions for cloning, running tasks via Taskfile, executing `wails3 dev`, test suites, linters, and type checking.
- **[Design Decisions & Project History](1.2-Design-Decisions-Project-History)** — Chronological architectural decision records, constraint logs, changelogs, and release histories.
- **[User Guide & Screenshots](1.3-User-Guide-Screenshots)** — Comprehensive walkthrough of application views, search modes, profile tabs, comparison tools, and dashboard interfaces.

Sources: [docs/README.md:5-14](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/README.md#L5-L14)

---
