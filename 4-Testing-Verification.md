# Testing & Verification

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/DECISIONS.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/DECISIONS.md)
- [docs/PHASE9-REPORT.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/PHASE9-REPORT.md)
- [docs/TESTING.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md)

</details>



## Purpose and Scope

The PathogenExplorer testing strategy ensures complete coverage of both the Go backend (`internal/`) and the TypeScript frontend ([frontend/src](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src)) without relying on live external network calls during standard automated test runs [docs/TESTING.md:1-5](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L1-L5). Automated tests use recorded API responses ("fixtures") to guarantee deterministic execution, speed, and offline reliability [docs/TESTING.md:3-5](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L3-L5). Concurrently, specialized developer tools and manual release protocols cover live network smoke tests and UI verifications [docs/TESTING.md:16-21](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L16-L21).

This page provides a high-level overview of the testing layers. For implementation details, consult the child pages linked below:
- **[Fixture Pipeline & testdata](4.1-Fixture-Pipeline-testdata)** — [internal/testfix](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/testfix) replayer, recorded fixtures ([testdata/fixtures/api](https://github.com/reeper316099/PathogenExplorer/blob/main/testdata/fixtures/api)), [tools/recordfixtures](https://github.com/reeper316099/PathogenExplorer/blob/main/tools/recordfixtures), and task configurations.
- **[Frontend Tests & E2E](4.2-Frontend-Tests-E2E)** — Vitest suites in [frontend/tests](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/tests), test doubles (`fixtureBackend.ts`), Playwright flows, and lint configurations.
- **[Developer Tools (tools/)](4.3-Developer-Tools-tools)** — Command-line utilities (`buildseed`, `livesmoke`, `spotcheck`, `uidata`, `recordfixtures`) and their execution contexts.
- **[Manual Release Checklist](4.4-Manual-Release-Checklist)** — Live network QA protocol required prior to publishing releases [docs/PHASE9-REPORT.md:69-70](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/PHASE9-REPORT.md#L69-L70).

### Testing Architecture Overview

```mermaid
graph TD
    sub5["Go Backend Packages"]
    sub5 -->|Tested via race detector| B["internal/netlayer"]
    sub5 -->|Tested via race detector| C["internal/cache"]
    sub5 -->|Tested via race detector| D["internal/merge"]
    
    sub6["Frontend Testing"]
    sub6 -->|Unit & Contract Tests| E["frontend/src/api"]
    sub6 -->|E2E Test Double| F["frontend/tests/fixtureBackend.ts"]
    
    sub7["CLI Verification Tools"]
    sub7 -->|API Drift Detection| G["tools/livesmoke"]
    sub7 -->|Independent Validation| H["tools/spotcheck"]
```
*Sources: [docs/TESTING.md:10-21](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L10-L21), [docs/TESTING.md:67-73](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L67-L73)*

---

## Testing Layers and Strategy

PathogenExplorer organizes testing across multiple layers, ranging from Go race-detector unit tests to headless browser execution via Playwright and continuous integration (CI) matrices [docs/TESTING.md:10-31](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L10-L31). 

### 1. Backend Go Tests & Race Detection
Go packages are validated using standard testing frameworks combined with the race detector (`go test -race`) [docs/TESTING.md:10](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L10). These tests cover networking bounds in [internal/netlayer](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/netlayer), data integrity and LRU caching in [internal/cache](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/cache), organism profile merging rules in [internal/merge](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/merge), and safety filters [docs/TESTING.md:67](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L67). Property-based tests (`rapid`) verify normalization invariants and ranking independence [docs/TESTING.md:68](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L68).

Sources: [docs/TESTING.md:10-10](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L10), [docs/TESTING.md:67-68](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L67-L68)

### 2. Fixture Replay Pipeline
To isolate automated tests from flaky external services (NCBI, Wikidata, Wikipedia, MedlinePlus, BacDive), all HTTP interactions are replayed from stored JSON records using a custom replayer (`internal/testfix.Replayer`) [docs/TESTING.md:3-5](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L3-L5), [docs/TESTING.md:45-62](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L62). 

Title: Fixture Pipeline and Replay Architecture
```mermaid
graph TD
    A["Live External APIs"] -->|tools/recordfixtures| B["testdata/fixtures/api/*.json"]
    B -->|internal/testfix.Replayer| C["Go Unit & Integration Tests"]
    B -->|tools/uidata| D["frontend/tests/data/*.json"]
    D -->|frontend/tests/fixtureBackend.ts| E["Vitest & Playwright UI Tests"]
```
*Sources: [docs/TESTING.md:45-55](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L55)*

For details on fixture storage, recording scripts, and testdata generation, see [Fixture Pipeline & testdata](4.1-Fixture-Pipeline-testdata).
Sources: [docs/TESTING.md:45-62](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L45-L62)

### 3. Frontend Unit Tests & E2E
Frontend validation relies on Vitest suites located in [frontend/tests](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/tests), verifying UI components, Zod schema validation against Go payloads, and treatment safety rules [docs/TESTING.md:13](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L13), [docs/TESTING.md:71](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L71). Playwright executes end-to-end user flows in headless Chromium by leveraging test doubles (`fixtureBackend.ts`) to simulate backend responses [docs/TESTING.md:14](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L14), [docs/TESTING.md:54](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L54).

For details on component tests, test doubles, and Playwright specifications, see [Frontend Tests & E2E](4.2-Frontend-Tests-E2E).
Sources: [docs/TESTING.md:13-15](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L13-L15), [docs/TESTING.md:54-73](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L54-L73)

### 4. Developer Tools & Verification Utilities
The `tools/` directory contains standalone command-line utilities designed for specialized maintenance tasks [docs/TESTING.md:16-21](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L16-L21). These include [tools/buildseed](https://github.com/reeper316099/PathogenExplorer/blob/main/tools/buildseed) for regenerating NCBI lineages, [tools/livesmoke](https://github.com/reeper316099/PathogenExplorer/blob/main/tools/livesmoke) for checking API contract stability, and [tools/spotcheck](https://github.com/reeper316099/PathogenExplorer/blob/main/tools/spotcheck) for auditing data against independent sources [docs/TESTING.md:17-19](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L17-L19).

For details on CLI utilities and execution triggers, see [Developer Tools (tools/)](4.3-Developer-Tools-tools).
Sources: [docs/TESTING.md:16-21](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L16-L21)

### 5. Manual Release Checklist
While automated suites run on every commit across Linux, Windows, and macOS via GitHub Actions [docs/TESTING.md:25-36](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/TESTING.md#L25-L36), a final manual click-through QA protocol (`MANUAL-CHECKLIST.md`) must be executed against live network endpoints before tagging a production release [docs/PHASE9-REPORT.md:69-70](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/PHASE9-REPORT.md#L69-L70).

For details on the release verification steps, see [Manual Release Checklist](4.4-Manual-Release-Checklist).
Sources: [docs/PHASE9-REPORT.md:69-70](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/PHASE9-REPORT.md#L69-L70)

---
