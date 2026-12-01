# Security & Data Policy

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md)
- [docs/SECURITY.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md)
- [docs/print-sample-plasmodium-falciparum.pdf](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/print-sample-plasmodium-falciparum.pdf)

</details>



## Purpose and Scope

PathogenExplorer is architected as an offline-capable, local-first desktop reference application with no central server, no user accounts, and no telemetry tracking [docs/SECURITY.md:1-3](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L1-L3). This page provides a high-level overview of the application's security posture, threat model, data governance, and clinical safety rules. 

For deep technical specifications, implementation details, and exhaustive validation rules, refer to the child pages:
- [Threat Model & Hardening](6.1-Threat-Model-Hardening) — Covers strict Content Security Policy (CSP), the HTTPS host allowlist, zero-telemetry posture, save-dialog-constrained file writes with a 5 MB cap, and strict Go argument validation.
- [Source Licensing & Clinical Safety Rules](6.2-Source-Licensing-Clinical-Safety-Rules) — Covers data source attribution, licensing terms for the five upstream providers, treatment-content prohibitions, and automated clinical safety audits.

Sources: [docs/SECURITY.md:1-9](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L1-L9), [README.md:1-10](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L1-L10)

---

## 1. Threat Model & Hardening Overview

The security architecture of PathogenExplorer is designed to protect the user's host machine, maintain absolute user privacy, enforce polite rate limits on public upstream servers, and prevent misleading clinical presentations. 

Network egress is strictly bottlenecked through a single networking layer ([internal/netlayer](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/netlayer)) that enforces an exact-host allowlist and rejects unknown endpoints [docs/SECURITY.md:10-26](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L10-L26). The user interface runs inside a sandboxed native web view governed by a rigid Content Security Policy (CSP) that blocks arbitrary external script execution and remote resource loading [docs/SECURITY.md:27-40](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L27-L40).

### Diagram: Network Gate & Allowlist Validation
```mermaid
graph TD
    UI["TypeScript UI (frontend/src)"] -->|"Wails Bound Call"| AppService["AppService (app.go)"]
    AppService -->|"Fetch Request"| Fetcher["fetch.Fetcher (internal/fetch)"]
    Fetcher -->|"HTTP Request"| NetLayer["netlayer.Client (internal/netlayer)"]
    
    subgraph NetLayer["internal/netlayer Enforcement"]
        NetLayer --> CheckHost["Check Exact Host Allowlist"]
        CheckHost -->|"Pass (5 hosts)"| CheckMethod["Enforce GET / POST Only"]
        CheckMethod --> CheckHeaders["Strip Cookies & Auth Headers"]
        CheckHeaders --> ApplyCaps["Enforce Size Caps (0.5-4 MB) & Rate Limits"]
    end
    
    ApplyCaps --> ExternalAPI["External APIs (NCBI, Wikidata, etc.)"]
```
Sources: [docs/SECURITY.md:10-26](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L10-L26), [docs/ARCHITECTURE.md:64-70](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L64-L70)

The communication bridge between the TypeScript frontend and the Go backend exposes precisely 21 Wails-bound methods [docs/SECURITY.md:41-57](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L41-L57). Every argument crossing this bridge undergoes rigorous validation in Go (e.g., bounds checking on taxon IDs via `model.NewTaxonID`, length limits on search queries, and structural validation of `EditLibrary` actions) [docs/SECURITY.md:44-55](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L44-L55). Errors are surfaced as typed `APIError` structures rather than raw stack traces [docs/SECURITY.md:56](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L56).

### Diagram: Bound Method Validation and Error Handling Architecture
```mermaid
graph TD
    Frontend["frontend/src/api/wailsBackend.ts"] -->|"Invoke 21 Bound Methods"| AppGo["main.AppService (app.go)"]
    
    subgraph Validation["Argument Validation Layer"]
        AppGo --> ValidateTaxon["model.NewTaxonID (1 to 10⁹)"]
        AppGo --> ValidateSearch["Query Length ≤ 400 Chars & No Control Chars"]
        AppGo --> ValidateLibrary["EditLibrary Tagged Union & Nesting ≤ 6 Levels"]
    end
    
    Validation -->|"Validation Failure"| ErrorReturn["Return Typed APIError {kind, message, retryAfterSec}"]
    Validation -->|"Validation Success"| BusinessLogic["Internal Package Routing"]
    
    ErrorReturn --> Frontend
    BusinessLogic --> Frontend
```
Sources: [docs/SECURITY.md:41-57](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L41-L57), [docs/ARCHITECTURE.md:16-19](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L16-L19)

File writes are restricted strictly to user-initiated native save dialogs, ensuring no silent or arbitrary disk modifications occur [docs/SECURITY.md:60](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L60). All exports are capped at 5 MB [docs/SECURITY.md:60](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L60), application data directories enforce strict permissions (`0600`/`0700`) [docs/SECURITY.md:62](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L62), and local cache corruption is automatically remediated via SHA-256 integrity checks [docs/SECURITY.md:66-68](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L66-L68).

For complete technical specifications on CSP headers, allowlist entries, validation rules, and file write mechanics, see [Threat Model & Hardening](6.1-Threat-Model-Hardening).

Sources: [docs/SECURITY.md:10-70](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L10-L70), [docs/ARCHITECTURE.md:62-86](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L62-L86)

---

## 2. Data Governance, Licensing & Clinical Safety Overview

PathogenExplorer aggregates biological, taxonomic, and epidemiological data from five primary, free, open-access public data sources: NCBI Taxonomy and Datasets, Wikidata SPARQL, Wikipedia REST API, MedlinePlus Connect, and the BacDive API [README.md:8](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L8). Identity resolution is strictly bound to NCBI taxon IDs; cross-references to other sources are programmatically joined via official cross-reference identifiers rather than fuzzy string matching [README.md:103](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L103).

### Data Source Governance Summary

| Source | Primary Role | Integration Package | Governance / Licensing Constraint |
|---|---|---|---|
| **NCBI** | Taxonomy, Lineage, Genomes | [internal/sources/ncbitax](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/sources/ncbitax), `ncbigenome` | Public domain / US Government work attribution |
| **Wikidata** | Organism Facts, Hosts, Associations | [internal/sources/wikidata](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/sources/wikidata) | CC0 1.0 Universal Public Domain Dedication |
| **Wikipedia** | Summaries via Sitelinks | [internal/sources/wikipedia](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/sources/wikipedia) | Creative Commons Attribution-ShareAlike |
| **MedlinePlus** | Clinical Overview & ICD-10 Links | [internal/sources/medlineplus](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/sources/medlineplus) | US NLM public health dataset terms |
| **BacDive** | Bacterial Morphology & Phenotypes | [internal/sources/bacdive](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/sources/bacdive) | DSMZ academic/open data terms |

Sources: [README.md:8](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L8), [docs/ARCHITECTURE.md:25](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/ARCHITECTURE.md#L25), [docs/SECURITY.md:93-98](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L93-L98)

To ensure rigorous clinical safety and prevent inappropriate medical utilization, the application applies strict content filters ([internal/safety](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/safety)) [docs/SECURITY.md:80-91](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L80-L91):
- **Treatment Prohibitions:** Treatment summaries are restricted to verbatim first sentences from approved public health sources, and are completely excluded if they contain numbers, dosages, durations, or administration schedules [docs/SECURITY.md:82-84](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L82-L84). 
- **Automated Audits:** Automated test suites scan internal profiles and test fixtures to verify that no prescriptive medical advice or unverified pharmacological dosage data is displayed [docs/SECURITY.md:88](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L88).
- **Exclusion of Biosafety Data:** Laboratory culture-collection numbers, growth media formulations, and specific biosafety containment levels are intentionally excluded from UI rendering to maintain focus on clinical reference data [docs/SECURITY.md:90-91](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L90-L91).

For complete details on data source attribution, licensing compliance, and clinical safety enforcement rules, see [Source Licensing & Clinical Safety Rules](6.2-Source-Licensing-Clinical-Safety-Rules).

Sources: [docs/SECURITY.md:80-91](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/SECURITY.md#L80-L91), [README.md:12](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L12)

---
