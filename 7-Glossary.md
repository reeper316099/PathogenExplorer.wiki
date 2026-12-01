# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ALGORITHMS.md](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md)
- [CHANGELOG.md](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md)
- [docs/DECISIONS.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md)
- [docs/TESTING.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md)

</details>



## Purpose and scope

This glossary defines the domain and architecture terms used to describe PathogenExplorer. It focuses on organism identity, profile data, caching, testing, and packaging. The available codebase references here are the supplied documentation: where those documents name a package or symbol, the citation points to the documentation that identifies it. [README.md:72-98](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L72-L98) [ALGORITHMS.md:3-9](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L3-L9) [docs/TESTING.md:45-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L61)

Sources: [README.md:72-98](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L72-L98), [ALGORITHMS.md:3-9](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L3-L9), [docs/TESTING.md:45-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L61)

## Domain and profile terms

| Term | Definition |
|---|---|
| **Taxon ID** | NCBI Taxonomy’s numeric identifier for an organism group. PathogenExplorer uses this ID as the organism’s identity; names are search inputs, not keys. Other sources are joined through ID cross-references rather than name similarity. [README.md:102-103](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L102-L103) [ALGORITHMS.md:6-9](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L6-L9) [ALGORITHMS.md:32-40](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L32-L40) |
| **Taxon** | A named or classified organism group represented in taxonomy. A taxon can be a species, genus, or another rank; therefore, a taxon ID does not necessarily identify a species-level record. [README.md:104-106](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L104-L106) [ALGORITHMS.md:45-51](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L45-L51) |
| **Rank** | The taxonomic level assigned to a record, such as species or genus. PathogenExplorer displays the source’s rank rather than promoting an unranked organism to a rank it does not have. [README.md:104-106](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L104-L106) |
| **Lineage** | The chain of taxonomic ancestors associated with a taxon. Lineage is used in profiles and in the offline browse tree; curated-list membership can also be attributed to an ancestor and shown as membership “via” that ancestor. [README.md:49-50](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L49-L50) [ALGORITHMS.md:52-54](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L52-L54) [docs/DECISIONS.md:22-25](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L22-L25) |
| **Resolution** | The process of turning user input—an ID, name, synonym, or typo—into one or more candidate taxa. A result is unique only when exactly one distinct taxon matches exactly; fuzzy or otherwise non-exact matches remain ambiguous rather than being silently selected. [ALGORITHMS.md:6-29](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L6-L29) |
| **Merged taxon ID** | An old or retired NCBI taxon ID that NCBI redirects to a current ID. The application reports the requested and returned IDs so the redirection is visible. [ALGORITHMS.md:11-16](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L11-L16) |
| **Provenance** | The attribution attached to a value: its source, record ID, openable URL, fetch time, kind (curated, crowd-sourced, or derived), licence, and whether it came from cache or stale cache. Provenance lets users inspect where a profile fact came from. [ALGORITHMS.md:40-44](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L40-L44) |
| **Conflict** | A recorded disagreement between sources. Conflicting values are retained rather than silently choosing a winner; values that agree after normalization are not treated as conflicts. [ALGORITHMS.md:42-44](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L42-L44) |
| **At-rank / genus-level fact** | A value obtained from a related taxon at a different rank rather than from the organism’s own record. The nearest taxon with a value may be used, but the value is labeled with its rank; family and higher-rank values are not used. [README.md:104-106](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L104-L106) [ALGORITHMS.md:45-51](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L45-L51) |
| **Coverage meter** | A completeness measure: filled applicable fields divided by all applicable fields. Fields that do not apply to the organism’s group are excluded from both counts. [README.md:55-58](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L55-L58) [ALGORITHMS.md:81-96](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L81-L96) |
| **Not available** | The display meaning for a missing value. It does not establish that the fact is biologically absent; empty fields are represented as unavailable, and lists are not null. [README.md:8-10](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L8-L10) [ALGORITHMS.md:55-56](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L55-L56) |
| **Curated list membership** | Membership in a bundled list, treated as a fact about that list rather than inferred from taxonomy or pathogen status. Ancestor membership can be shown with “via”; lack of membership is also stated plainly. [README.md:60-61](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L60-L61) [README.md:111-113](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L111-L113) [ALGORITHMS.md:52-55](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L52-L55) |
| **Organelle exclusion** | A qualification on genome-size figures: NCBI Datasets’ total can omit organelle sequences. The application records the organelle count and labels the exclusion so the assembly length is not mistaken for total DNA content. [ALGORITHMS.md:60-72](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L60-L72) [docs/DECISIONS.md:26-27](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L26-L27) |

Sources: [README.md:49-58](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L49-L58), [README.md:102-115](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L102-L115), [ALGORITHMS.md:6-29](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L6-L29), [ALGORITHMS.md:32-56](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L32-L56), [ALGORITHMS.md:60-96](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L60-L96)

### From user-facing concepts to named backend entities

The diagram links the product vocabulary to the package and function names identified in the supplied algorithm documentation. The references establish package names and, for coverage, the `merge.Coverage` symbol; they do not provide implementation source line numbers. [ALGORITHMS.md:6-9](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L6-L9) [ALGORITHMS.md:32-40](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L32-L40) [ALGORITHMS.md:81-82](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L81-L82) [ALGORITHMS.md:108-110](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L108-L110)

**Diagram: Identity, aggregation, and coverage terminology**

```mermaid
flowchart LR
    Input["User query or taxon ID"] --> Resolve["internal/resolve"]
    Resolve --> Taxon["NCBI Taxonomy ID"]
    Taxon --> Sources["Source cross-references"]
    Sources --> Merge["internal/merge"]
    Merge --> Provenance["Provenance and conflicts"]
    Merge --> Coverage["merge.Coverage"]
    Coverage --> CoverageModel["internal/model/coverage.go"]
```

Sources: [ALGORITHMS.md:6-9](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L6-L9), [ALGORITHMS.md:32-44](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L32-L44), [ALGORITHMS.md:81-82](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L81-L82)

## Data, caching, and test terms

| Term | Definition |
|---|---|
| **Seed list v3** | The curated organism list whose schema stores NCBI lineages. Keeping lineages in the seed makes the browse tree buildable offline; the seed must be rebuilt when those lineages change. [docs/DECISIONS.md:22-25](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L22-L25) |
| **Fixture** | A recorded API response used by automated tests instead of a live network request. Fixture records include request and response metadata; recorded failures can be replayed as typed errors. [docs/TESTING.md:3-4](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L3-L4) [docs/TESTING.md:57-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L57-L61) |
| **Fixture replayer** | `testfix.Replayer`, the test implementation of a `sources.Getter` that serves recorded responses. It fails on a request with no fixture, preventing tests from silently reaching the network. [docs/TESTING.md:45-60](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L60) |
| **Fixture pipeline** | The flow from recorded API responses in `testdata/fixtures/api/*.json`, through Go tests using `testfix.Replayer`, to UI data generated by [tools/uidata](https://github.com/reeper316099/PathogenExplorer/blob/main/tools/uidata) and consumed by frontend tests. [docs/TESTING.md:45-55](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L55) |
| **Tags sidecar** | The separate cache index file `tags.json`, which records which saved organism used each cached response. Keeping tags out of each cache entry avoids rewriting a shared response just to update organism associations; a corrupt index can lose size accounting without losing cached data. [docs/DECISIONS.md:37-38](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L37-L38) [CHANGELOG.md:29-33](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L29-L33) |
| **Shared cache entry** | A cached response associated with more than one saved organism. Deleting an organism must not remove data still used by another saved organism. [CHANGELOG.md:22-24](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L22-L24) [docs/TESTING.md:65-70](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L65-L70) |
| **TTL / stale cache** | Cache-freshness concepts: sources have per-source TTLs, and cached data can be presented as stale when the source is unreachable or the data has aged. [README.md:86-88](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L86-L88) [CHANGELOG.md:14-17](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L14-L17) |
| **Fixture age report** | A test report that logs the age of recorded fixtures so developers can identify when they should be re-recorded as sources change. [docs/TESTING.md:57-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L57-L61) |

Sources: [docs/DECISIONS.md:22-25](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L22-L25), [docs/DECISIONS.md:37-38](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L37-L38), [CHANGELOG.md:14-17](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L14-L17), [CHANGELOG.md:22-33](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L22-L33), [docs/TESTING.md:3-4](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L3-L4), [docs/TESTING.md:45-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L61)

### From test terminology to named test entities

This diagram connects the testing concepts to the named fixture and utility entities. [docs/TESTING.md:45-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L61)

**Diagram: Recorded responses through the fixture pipeline**

```mermaid
flowchart LR
    APIs["Live APIs"] --> Record["tools/recordfixtures"]
    Record --> FixtureFiles["testdata/fixtures/api/*.json"]
    FixtureFiles --> Replayer["testfix.Replayer"]
    Replayer --> GoTests["Go tests"]
    FixtureFiles --> UIData["tools/uidata"]
    UIData --> FrontendData["frontend/tests/data/*.json"]
    FrontendData --> FixtureBackend["tests/fixtureBackend.ts"]
    FixtureBackend --> UITests["Vitest and Playwright"]
```

Sources: [docs/TESTING.md:45-61](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L61)

## Architecture and packaging terms

| Term | Definition |
|---|---|
| **`netlayer`** | The shared network layer described by the project documentation. It applies an HTTPS host allowlist, per-host rate limits, retry handling, response-size limits, request deduplication, and cancellation. The overview describes five allowed hosts. [README.md:86-91](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L86-L91) [CHANGELOG.md:107-112](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L107-L112) |
| **Host allowlist** | The network policy restricting outbound requests to the approved source hosts. The documented policy is HTTPS-only and covers five hosts. [README.md:86-91](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L86-L91) [CHANGELOG.md:107-112](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L107-L112) |
| **`library.json` v2** | The version-2 saved-organisms file. Version 1 is upgraded on load; the v2 library supports the dashboard’s saved organism list and folder organization. [docs/DECISIONS.md:37-40](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L37-L40) [CHANGELOG.md:31-35](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L31-L35) |
| **Folders-as-labels** | A library model in which folders label organisms rather than exclusively containing them: an organism can appear in multiple folders or none. [docs/DECISIONS.md:39-40](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L39-L40) [CHANGELOG.md:18-21](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L18-L21) |
| **`EditLibrary(op)`** | The single bound method used for library and folder changes. Its tagged-union argument identifies the requested operation, keeping the Wails-bound method surface smaller while allowing Go to validate each operation kind. [docs/DECISIONS.md:39-40](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L39-L40) [CHANGELOG.md:31-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L31-L36) |
| **Bound method** | A Go method exposed to the TypeScript UI through Wails bindings. The application overview describes 21 such methods; the 0.2.0 changelog identifies `GetDashboard`, `EditLibrary`, and `RefreshOrganism` as additions. [README.md:78-80](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L78-L80) [CHANGELOG.md:31-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L31-L36) |
| **Wails v3** | The desktop application framework used to connect the Go backend and TypeScript UI. The decision log records selection of Wails v3.1.0 and notes its binding generator support for Go generics. [README.md:75-89](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L75-L89) [docs/DECISIONS.md:8-9](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L8-L9) |
| **Strict CSP** | The content security policy described for the desktop web view. The UI is documented as loading nothing from the internet; data access is handled by the Go backend. [README.md:75-80](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L75-L80) [CHANGELOG.md:105-112](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L105-L112) |
| **`purego`** | Not defined in the supplied repository excerpts. No package path, configuration, or usage is available here to establish whether the term refers to a dependency, build mode, or another project-specific concept. |
| **`nfpm`** | Not defined in the supplied repository excerpts. The provided material names Linux `.deb`, `.rpm`, and `.tar.gz` artifacts, but does not identify the packaging tool or give an `nfpm` configuration path. [docs/DECISIONS.md:36-36](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L36) |
| **AppImage** | A Linux package format that the project decided not to ship. The decision cites its release-time downloads of moving linuxdeploy and AppImage runtime builds; the replacement release artifacts are `.deb`, `.rpm`, and `.tar.gz`. [docs/DECISIONS.md:36-36](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L36) [CHANGELOG.md:48-50](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L48-L50) |

Sources: [README.md:75-91](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L75-L91), [CHANGELOG.md:18-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L18-L36), [CHANGELOG.md:105-112](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L105-L112), [docs/DECISIONS.md:8-9](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L8-L9), [docs/DECISIONS.md:36-40](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L36-L40)

### From system vocabulary to named application entities

This diagram maps the documented desktop and data-flow terms to names used in the repository documentation. [README.md:75-92](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L75-L92) [CHANGELOG.md:31-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L31-L36)

**Diagram: Desktop request and library flow**

```mermaid
flowchart TB
    UI["TypeScript UI"] --> Bindings["21 bound Go methods"]
    Bindings --> Resolve["resolve"]
    Resolve --> Profile["profile"]
    Profile --> Fetch["fetch"]
    Fetch --> Cache["disk cache"]
    Fetch --> Netlayer["netlayer"]
    Netlayer --> Sources["NCBI Datasets, Wikidata SPARQL, Wikipedia REST, MedlinePlus Connect, BacDive"]
    UI --> Dashboard["GetDashboard"]
    UI --> LibraryEdit["EditLibrary(op)"]
    UI --> Refresh["RefreshOrganism"]
    LibraryEdit --> Library["library.json v2"]
    Cache --> Tags["tags.json sidecar"]
```

Sources: [README.md:75-92](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L75-L92), [CHANGELOG.md:29-36](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L29-L36), [docs/DECISIONS.md:37-40](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L37-L40)

## Source and safety vocabulary

| Term | Definition |
|---|---|
| **Source adapter** | An integration that obtains data from an external source. The documented sources are NCBI, Wikidata, Wikipedia, MedlinePlus, and BacDive; cross-source joins use identifiers such as NCBI taxon IDs rather than names. [README.md:8-10](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L8-L10) [ALGORITHMS.md:32-40](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L32-L40) |
| **Crowd-sourced** | A provenance kind used to label data contributed through crowd-sourced sources such as Wikidata. The app surfaces that label instead of silently editing the source’s claim. [README.md:55-56](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L55-L56) [README.md:109-110](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L109-L110) |
| **Derived value** | A value calculated from source data and identified as derived. The documented example is GC percentage calculated from `gc_count ÷ atgc_count`. [ALGORITHMS.md:67-68](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L67-L68) |
| **Treatment safety filter** | The filtering and presentation constraints for treatment-related content. The project documents attributed, safety-filtered summaries linked to public-health pages, and states that it does not provide doses, regimens, schedules, or drug lists. [README.md:53-54](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L53-L54) [CHANGELOG.md:97-103](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L97-L103) |
| **Link-out only** | A policy of linking to external CDC and WHO material rather than reproducing it in the application, based on the licensing constraints recorded in the decision log. [docs/DECISIONS.md:12-14](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L12-L14) |
| **“Never a silent winner”** | The data-handling principle that source disagreements remain visible as conflicts rather than being resolved invisibly by choosing one value. [README.md:55-56](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L55-L56) [ALGORITHMS.md:42-44](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L42-L44) |

Sources: [README.md:8-10](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L8-L10), [README.md:53-56](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L53-L56), [README.md:109-115](https://github.com/reeper316099/PathogenExplorer/blob/main/README.md#L109-L115), [ALGORITHMS.md:32-44](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L32-L44), [ALGORITHMS.md:67-68](https://github.com/reeper316099/PathogenExplorer/blob/main/ALGORITHMS.md#L67-L68), [CHANGELOG.md:97-103](https://github.com/reeper316099/PathogenExplorer/blob/main/CHANGELOG.md#L97-L103), [docs/DECISIONS.md:12-14](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md#L12-L14)
