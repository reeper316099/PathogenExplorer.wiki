# Build, Packaging & Release

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/release.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml)
- [Taskfile.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml)
- [build/config.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/build/config.yml)
- [docs/PHASE8-REPORT.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/PHASE8-REPORT.md)

</details>



## Purpose and scope

This page outlines how PathogenExplorer’s Wails application is configured, how the platform-specific build tasks fit together, and how CI and release automation produce distributable packages. It is a parent overview; platform packaging, workflow details, and end-user installation instructions are covered in the child pages. [build/config.yml:1-14](https://github.com/reeper316099/PathogenExplorer/blob/main/build/config.yml#L1-L14) [Taskfile.yml:1-28](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml#L1-L28) [.github/workflows/release.yml:1-29](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L1-L29)

Sources: [build/config.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/build/config.yml), [Taskfile.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml), [.github/workflows/release.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml)

## Build configuration and task routing

[build/config.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/build/config.yml) contains the application metadata used to generate build assets, including the product name, identifier, description, copyright, and version. The root [Taskfile.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml) includes shared and OS-specific taskfiles; its `build` and `package` tasks dispatch to the taskfile selected by `GOOS`, which defaults to the host OS. The root taskfile also exposes development, verification, and server-mode tasks. [build/config.yml:1-14](https://github.com/reeper316099/PathogenExplorer/blob/main/build/config.yml#L1-L14) [Taskfile.yml:3-33](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml#L3-L33)

Sources: [build/config.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/build/config.yml), [Taskfile.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml)

**Build and package task routing**

```mermaid
flowchart TD
    Root["Taskfile.yml"]
    Config["build/config.yml"]
    Root -->|"metadata"| Config
    Root -->|"build/package via GOOS"| Dispatch["Platform task dispatch"]
    Dispatch --> Common["build/Taskfile.yml"]
    Dispatch --> Linux["build/linux/Taskfile.yml"]
    Dispatch --> Darwin["build/darwin/Taskfile.yml"]
    Dispatch --> Windows["build/windows/Taskfile.yml"]
```

Sources: [Taskfile.yml:3-28](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml#L3-L28)

## Platform packaging

Platform packaging is split among the Linux, macOS, and Windows taskfiles included by the root taskfile. The release workflow invokes these platform tasks to create OS-specific deliverables, then stages them as workflow artifacts. The release automation also verifies selected package properties before upload. For details, see [Platform Build Targets](5.1-Platform-Build-Targets). [Taskfile.yml:13-17](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml#L13-L17) [.github/workflows/release.yml:55-81](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L55-L81) [.github/workflows/release.yml:83-125](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L83-L125)

Sources: [Taskfile.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml), [.github/workflows/release.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml)

**Release job: platform packaging to artifacts**

```mermaid
flowchart LR
    Release["release.yml build job"]
    Mac["darwin:package:universal"]
    MacDMG["darwin:create:dmg"]
    Win["windows:package"]
    LinuxDeb["linux:create:deb"]
    LinuxRpm["linux:create:rpm"]
    Dist["dist/*"]
    Upload["upload-artifact"]
    Release --> Mac --> MacDMG --> Dist
    Release --> Win --> Dist
    Release --> LinuxDeb --> Dist
    Release --> LinuxRpm --> Dist
    Dist --> Upload
```

Sources: [.github/workflows/release.yml:21-29](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L21-L29), [.github/workflows/release.yml:55-65](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L55-L65), [.github/workflows/release.yml:83-110](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L83-L110), [.github/workflows/release.yml:127-136](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L127-L136)

## CI and release automation

The release workflow runs for pushed `v*` tags and supports manual runs that build packages without publishing. For tag builds, it checks that the tag version matches [build/config.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/build/config.yml), [frontend/package.json](https://github.com/reeper316099/PathogenExplorer/blob/main/frontend/package.json), and [internal/version/version.go](https://github.com/reeper316099/PathogenExplorer/blob/main/internal/version/version.go); it runs Go race tests before packaging. Once all platform builds succeed, the publish job downloads their artifacts, creates `SHA256SUMS`, and creates or updates the GitHub Release. For details, see [CI and Release Workflows](5.2-CI-and-Release-Workflows). [.github/workflows/release.yml:5-9](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L5-L9) [.github/workflows/release.yml:35-53](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L35-L53) [.github/workflows/release.yml:138-171](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L138-L171)

Sources: [.github/workflows/release.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml)

**Version check and publication path**

```mermaid
flowchart TD
    Tag["Pushed v* tag"]
    Check["Check version matches tag"]
    Config["build/config.yml"]
    Package["frontend/package.json"]
    GoVersion["internal/version/version.go"]
    Tests["go test -race -count=1 ./..."]
    Builds["Package (ubuntu-24.04, windows-2025, macos-15)"]
    Artifacts["packages-* artifacts"]
    Checksums["sha256sum * > SHA256SUMS"]
    Publish["Create or update GitHub Release"]
    Tag --> Check
    Check --> Config
    Check --> Package
    Check --> GoVersion
    Check --> Tests --> Builds --> Artifacts --> Checksums --> Publish
```

Sources: [.github/workflows/release.yml:21-53](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L21-L53), [.github/workflows/release.yml:127-161](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L127-L161)

The root taskfile provides local `lint`, `typecheck`, and `test` tasks. The `test` task runs `go vet`, Go tests with the race detector, and frontend unit tests; `lint` combines Go and frontend checks. [Taskfile.yml:72-100](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml#L72-L100)

Sources: [Taskfile.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml)

## Installation and distribution

Release artifacts are intended for end users, but build output and installation requirements vary by platform. The release workflow documents Linux runtime dependencies for its `.tar.gz` package and produces platform-specific installers or archives; the installation guide covers downloads, unsigned-build warnings, and application data locations. For details, see [Installation & Distribution](5.3-Installation-Distribution). [.github/workflows/release.yml:83-125](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L83-L125) [docs/PHASE8-REPORT.md:12-15](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/PHASE8-REPORT.md#L12-L15)

Sources: [.github/workflows/release.yml](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml), [docs/PHASE8-REPORT.md](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/PHASE8-REPORT.md)

## Child pages

- [Platform Build Targets](5.1-Platform-Build-Targets) — Platform taskfiles and package formats.
- [CI and Release Workflows](5.2-CI-and-Release-Workflows) — CI checks, version synchronization, tag-based releases, and checksums.
- [Installation & Distribution](5.3-Installation-Distribution) — End-user installation and platform-specific runtime considerations.

Sources: [Taskfile.yml:13-17](https://github.com/reeper316099/PathogenExplorer/blob/main/Taskfile.yml#L13-L17), [.github/workflows/release.yml:1-9](https://github.com/reeper316099/PathogenExplorer/blob/main/.github/workflows/release.yml#L1-L9), [docs/PHASE8-REPORT.md:12-15](https://github.com/reeper316099/PathogenExplorer/blob/main/docs/PHASE8-REPORT.md#L12-L15)

---
