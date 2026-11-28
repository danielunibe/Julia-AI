# Technical overview

Julia is a desktop knowledge application in private development. This summary describes the product boundaries without publishing implementation source.

## Application layers

- **Desktop shell:** Tauri 2 hosts the desktop interface and native services.
- **Interface:** React 19 and Vite provide the UI.
- **Native services:** Rust implements desktop capabilities and persistence paths.
- **Knowledge storage:** SQLite is used by the Tauri desktop runtime; the browser runtime uses IndexedDB.
- **Search:** Orama and native text-search structures are derived indexes. Stored knowledge remains the authority.
- **AI:** A shared gateway separates provider access from application workflows. Local and optional remote paths are subject to model/runtime availability and user consent.

## Conceptual flow

Supported input
→ Nimbo capture and normalization
→ reviewable knowledge record
→ platform storage
→ derived search index
→ Julia retrieval and contextual workflows
→ optional confirmed relationships and reuse

Source capture, normalization, indexing, AI, and graph workflows are not equally complete across all runtimes. This overview is not a guarantee that a particular format or feature is included in a public build.

## Source and licensing

The product source remains private and is not included here. No public source-code license or final binary redistribution terms have been declared. See [Privacy](../PRIVACY.md), [Security](../SECURITY.md), and the [release template](../.github/RELEASE_TEMPLATE.md).

