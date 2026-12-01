# Frontend (TypeScript UI)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [frontend/package-lock.json](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/package-lock.json)
- [frontend/package.json](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/package.json)
- [frontend/src/router.ts](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/router.ts)
- [frontend/src/ui/shell.ts](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/ui/shell.ts)

</details>



## Purpose and Scope

PathogenExplorer's frontend is a vanilla TypeScript single-page application built with Vite [frontend/package.json:1-36](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/package.json#L1-L36) and rendered inside the Wails v3 desktop webview container. It provides a responsive interface for searching taxa, inspecting aggregated biological profiles, comparing organisms, managing saved libraries, and browsing taxonomic hierarchies. 

The frontend codebase resides in [frontend/src](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src) and is partitioned into API bindings, schema validation, routing logic, core shell components, specialized views, and styling tokens. For detailed breakdowns of each subsystem, refer to the child pages:
- [Backend Bridge & Schemas](3.1-Backend-Bridge-Schemas)
- [App Shell, Router & Styling](3.2-App-Shell-Router-Styling)
- [Views: Search, Profile Tabs, Compare & Browse](3.3-Views-Search-Profile-Tabs-Compare-Browse)
- [My Organisms Dashboard](3.4-My-Organisms-Dashboard)

---

## Architecture & System Overview

The frontend architecture separates network communication, state management, routing, and UI rendering. The hash-based router [frontend/src/router.ts:1-92](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/router.ts#L1-L92) controls view selection and syncs state with browser history. The application shell [frontend/src/ui/shell.ts:1-178](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/ui/shell.ts#L1-L178) holds long-lived persistent UI components like the top bar, left navigation rail, status bar, and workspace container.

```mermaid
---
title: Frontend Architecture Overview
---
graph TD
    User["User Interaction"] --> Router["router.ts"]
    Router --> Shell["shell.ts"]
    Shell --> DashboardView["dashboardView.ts"]
    Shell --> SearchView["searchView.ts"]
    Shell --> ProfileView["profileView.ts"]
    Shell --> CompareView["compareView.ts"]
    Shell --> BrowseView["browseView.ts"]
    Shell --> AboutView["aboutView.ts"]
    
    DashboardView --> Backend["wailsBackend.ts"]
    SearchView --> Backend
    ProfileView --> Backend
    CompareView --> Backend
    BrowseView --> Backend
    
    Backend --> Schemas["schemas.ts"]
    Schemas --> Zod["Zod Validation"]
```
Sources: [frontend/src/router.ts:1-93](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/router.ts#L1-L93), [frontend/src/ui/shell.ts:1-178](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/ui/shell.ts#L1-L178)

---

## Bridging Natural Language Space to Code Entity Space

To facilitate codebase navigation, the following diagram maps conceptual frontend layers and system names to their concrete TypeScript files and modules.

```mermaid
---
title: Natural Language to Code Entity Mapping
---
graph LR
    subgraph "Natural Language Concepts"
        NC1["App Shell & Layout Frame"]
        NC2["Hash-based URL Router"]
        NC3["Backend RPC Bridge & Zod Schemas"]
        NC4["My Organisms Dashboard"]
        NC5["Taxon Profile Inspection"]
    end
    
    subgraph "Code Entity Space"
        CE1["frontend/src/ui/shell.ts"]
        CE2["frontend/src/router.ts"]
        CE3["frontend/src/api/wailsBackend.ts"]
        CE4["frontend/src/ui/dashboardView.ts"]
        CE5["frontend/src/ui/profileView.ts"]
    end
    
    NC1 --> CE1
    NC2 --> CE2
    NC3 --> CE3
    NC4 --> CE4
    NC5 --> CE5
```
Sources: [frontend/src/ui/shell.ts:1-178](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/ui/shell.ts#L1-L178), [frontend/src/router.ts:1-93](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/router.ts#L1-L93)

---

## Subsystem Overviews

### Backend Bridge & Schemas

The frontend interacts with the Go backend through a strict TypeScript interface defined in `backend.ts` and implemented via Wails v3 bindings in `wailsBackend.ts`. All incoming payloads from Go are validated at runtime using Zod schemas (`schemas.ts`) to ensure type safety and guard against malformed data structures.

For details, see [Backend Bridge & Schemas](3.1-Backend-Bridge-Schemas).

Sources: [frontend/package.json:1-36](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/package.json#L1-L36)

### App Shell, Router & Styling

The application container (`Shell`) manages the top search bar, theme switching (dark/light/system), sidebar rail, and workspace mounting [frontend/src/ui/shell.ts:1-178](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/ui/shell.ts#L1-L178). Navigation is driven by hash changes mapped through `router.ts` [frontend/src/router.ts:1-92](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/router.ts#L1-L92). Styling utilizes CSS custom properties organized around design tokens and supports a dedicated print stylesheet.

For details, see [App Shell, Router & Styling](3.2-App-Shell-Router-Styling).

Sources: [frontend/src/ui/shell.ts:1-178](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/ui/shell.ts#L1-L178), [frontend/src/router.ts:1-93](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/router.ts#L1-L93)

### Views: Search, Profile Tabs, Compare & Browse

Specialized views render specific functional areas: `searchView` handles queries and filters; `profileView` renders the five organism tabs (`overview`, `genome`, `biology`, `disease`, `treatment`) along with the coverage meter and sources drawer; `compareView` provides side-by-side organism comparison; `browseView` offers taxonomic tree exploration; and `printView`/`aboutView` handle reports and documentation.

For details, see [Views: Search, Profile Tabs, Compare & Browse](3.3-Views-Search-Profile-Tabs-Compare-Browse).

Sources: [frontend/src/ui/shell.ts:1-178](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/ui/shell.ts#L1-L178)

### My Organisms Dashboard

The dashboard model and view (`dashboardModel.ts`, `dashboardView.ts`) manage the primary user library, supporting cards, hierarchical folders up to six levels deep, drag-and-drop organization, cache refreshing, safe deletion, and library migration from v0.1.x formats.

For details, see [My Organisms Dashboard](3.4-My-Organisms-Dashboard).

Sources: [frontend/src/ui/shell.ts:1-178](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/src/ui/shell.ts#L1-L178)

---
