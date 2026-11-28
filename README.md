<div align="center">
  <img src="assets/branding/julia-icon.png" width="88" alt="Julia AI orange planet icon" />
  <h1>Julia AI</h1>
  <p><strong>A local-first workspace for personal knowledge and contextual AI.</strong></p>
  <p><strong>Status:</strong> Pre-release development. The first official download is pending.</p>
  <p><a href="README.es.md">Leer en español</a> · <a href="https://github.com/danielunibe/Julia-AI/releases">Releases</a></p>
</div>

## About Julia AI

Julia is a desktop knowledge workspace in active development. It is designed to help people turn supported links, documents, notes, prompts, and code into an organized library they can search, review, and reuse with AI-assisted workflows.

The product is being built around a local-first approach: personal knowledge has a local data path, search indexes are derived from that knowledge, and AI actions use explicit capability and consent boundaries. Some workflows and platform paths remain under validation; local-first does not mean every optional provider or feature is fully offline.

Julia is intended for people who want a durable workspace for their own knowledge, including researchers, designers, developers, and other information-heavy roles. Its product direction combines source-aware retrieval, reversible organization, and contextual assistance in one desktop experience.

## Product Showcase

No application screenshots or recordings are included yet. Existing captures contain test overlays or user-profile imagery and are not suitable for public distribution. The next capture set must come from the real application with synthetic data and no personal information.

Planned captures are listed in [the asset inventory](assets/README.md): the home screen, Nimbo intake, Aster library, Júpiter relationship view, a source-grounded AI interaction, and Reader/Editor.

## Key Features

- **Capture and normalization:** Nimbo prepares supported links, text, code, prompts, and documents for review and library storage.
- **Personal knowledge library:** Aster supports organizing knowledge with categories, tags, collections, and reviewable changes.
- **Search and retrieval:** Julia can retrieve information from the local knowledge library; search indexes are derived from the stored records.
- **Knowledge relationships:** Luma can prepare discovery and relationship candidates; Orbio manages confirmed relationships, which can be explored through Júpiter. This area is still being validated.
- **Reading and editing:** Reader provides a read-only content view, while Editor supports block-based authoring. Persistence and availability vary by runtime.
- **AI workflows:** An AI gateway and local-provider path exist in development. A signed, approved model/runtime bundle is not yet available for public distribution.

These describe the development product, not a currently downloadable public build.

## Julia Ecosystem

| Area | Verified role in development | Public status |
| --- | --- | --- |
| Julia | Coordinates intent, context, permissions, workflows, and presentation across the application. | In development |
| Júpiter | Visualizes knowledge and confirmed relationships as an exploratory map. | Partial; validation continues |
| Nimbo | Captures, extracts, and normalizes supported information before review and ingestion. | In development |
| Aster | Organizes knowledge and proposes reviewable classification and collection changes. | In development |
| Luma | Supports local discovery, ranking, entity extraction, and relationship suggestions. | Suggestions only; validation continues |
| Orbio | Owns confirmation and persistence of knowledge-graph relationships. | Partial; validation continues |
| Calix | Manages user preferences, capabilities, and local/remote AI policy choices. | In development |
| Reader | Presents supported knowledge content in a read-only reading surface. | In development |
| Editor | Provides block-based document authoring and persistence workflows. | In development |
| Encarta | No separate runtime module or user-facing capability has been verified for public documentation. | Not announced |

Names and responsibilities above follow the current private development documentation. They do not imply that every surface is complete or included in a future release.

## How It Works

**Capture → Organize → Index → Ask → Relate → Reuse**

1. **Capture:** Add a supported link, text, code, prompt, or document.
2. **Organize:** Nimbo prepares a normalized candidate; the user can review it before it becomes part of the library.
3. **Index:** Julia builds derived search structures from stored knowledge.
4. **Ask:** Julia retrieves relevant context from the local library for search and supported AI workflows.
5. **Relate:** Luma may suggest connections; confirmed relationships are managed by Orbio and can appear in Júpiter.
6. **Reuse:** Read, edit, and revisit knowledge through the available Reader, Editor, and library surfaces.

Supported formats and workflow availability depend on the build. Source references are retained where the relevant flow supports them.

## Technical Overview

| Layer | Current development stack |
| --- | --- |
| Desktop shell | Tauri 2 |
| Interface | React 19 and Vite |
| Native services | Rust |
| Desktop persistence | SQLite |
| Browser-runtime persistence | IndexedDB |
| Search | Orama and native text-search projections; derived indexes are not the source of truth |
| AI | Gateway with local-provider and optional consent-based provider paths; public model/runtime distribution is pending |
| Windows packaging | NSIS/MSI build targets are configured; no installer is published |

Julia's source code remains in a separate private repository. This repository contains public-facing documentation and approved product artwork only.

## System Requirements

No public hardware minimums have been established. CPU, RAM, GPU/VRAM, and storage needs for local AI depend on the model and remain pending validation.

| Platform | Status | Notes |
| --- | --- | --- |
| Windows 11 x64 | Partially validated | Internal Windows desktop QA exists. Public installer, signing, and clean-install/update qualification remain open. |
| Windows 10 x64 | Pending validation | No public compatibility qualification |
| Windows ARM64 | Pending validation | No public compatibility qualification |
| macOS Apple Silicon | Pending validation | No public compatibility qualification |
| macOS Intel | Pending validation | No public compatibility qualification |
| Linux | Pending validation | No public compatibility qualification |

See [System Requirements](docs/system-requirements.md) for the hardware and connectivity status.

## Download & Installation

There is no official installer or public release yet. The first download is pending approval of a real distribution candidate.

When available, the Windows installer will be attached to a GitHub Release as a release asset, with its architecture, file size, SHA-256 checksum, signing status, requirements, and installation notes. Installers will not be committed to Git. Visit [Releases](https://github.com/danielunibe/Julia-AI/releases) for official downloads; do not use builds from the private development repository.

See [Installation](docs/installation.md) for the current status and future release process.

## Privacy & Security

Julia is designed local-first. The current development architecture uses SQLite for the Tauri desktop runtime and IndexedDB for the browser runtime; search indexes are derived from stored knowledge. Optional remote-provider requests require user consent and may send selected context to that provider. Cloud sync is not available in the current product documentation.

These are technical notes, not a formal privacy notice or a guarantee that every workflow operates offline. See [Privacy](PRIVACY.md) and [Security](SECURITY.md). A public software license and final binary-distribution terms have not been declared; this repository does not grant source-code access or a source-code license.

## Roadmap

See the [public roadmap](ROADMAP.md). It has no committed delivery dates.

## Known Limitations

- No official public installer, release version, or public download is available.
- Public signing, clean installation, update, rollback, and uninstall qualification remain pending.
- The local AI runtime/model package is not approved for public distribution; model-specific hardware requirements are not published.
- Platform compatibility outside the partially validated Windows 11 x64 development environment is pending.
- Full OCR for large or scanned PDFs, heavy media processing, video transcription, and cloud sync are not announced as available in the current project documentation.
- Some product surfaces and graph workflows are partial or still under validation.

## About the Creator

Julia was created by **Daniel Unibe**, who leads its product design and development. His public professional profile describes work on complex digital products, interaction systems, and human–AI experiences, with prototyping used to validate product behavior.

[GitHub profile](https://github.com/danielunibe) · [LinkedIn](https://www.linkedin.com/in/danielunibe/)

