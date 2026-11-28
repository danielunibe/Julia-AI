# Privacy and data-handling notes

**Status:** This is a technical summary of the current development architecture. It is not a formal privacy notice, terms of service, or legal statement. A user-facing legal privacy policy has not been approved.

## Product direction

Julia is designed local-first so people can organize and retrieve personal knowledge on their own device. Current development documentation describes SQLite as the persistence layer for the Tauri desktop runtime and IndexedDB for the browser runtime. Search indexes are derived from stored knowledge rather than being the source of truth.

## AI providers and connectivity

The development product includes a local-provider path. Its runtime and model distribution are still under validation, and no model bundle is approved for public distribution.

Optional remote-provider flows require user consent. When used, selected prompts or knowledge context may be sent to the chosen provider; that provider's own privacy and retention terms apply. Users should review provider details before enabling a remote connection.

Cloud synchronization is not available in the current product documentation. Do not assume that local-first means every workflow is offline or that every data path has completed privacy review.

## Public repository

This repository publishes product documentation and approved artwork. It does not contain Julia's private source code, user data, database files, or installers.

Before the first public software release, the product's data flows, third-party components, model licensing, and formal privacy materials must be reviewed and documented.

