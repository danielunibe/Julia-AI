# System requirements

## Compatibility

Compatibility is based on evidence for the current development product. Tauri's ability to target a platform is not, by itself, proof of compatibility.

| Platform | Status | Evidence and limits |
| --- | --- | --- |
| Windows 11 x64 | Partially validated | Internal Tauri desktop QA has run on Windows 11 x64. Public signing, installer qualification, and clean install/update/rollback/uninstall checks remain open. |
| Windows 10 x64 | Pending validation | No release qualification is recorded. |
| Windows ARM64 | Pending validation | No release qualification is recorded. |
| macOS Apple Silicon | Pending validation | No release qualification is recorded. |
| macOS Intel | Pending validation | No release qualification is recorded. |
| Linux | Pending validation | No release qualification is recorded. |

No platform is currently supported by a public Julia installer.

## Hardware

| Use | CPU and memory | GPU and VRAM | Storage |
| --- | --- | --- | --- |
| Julia desktop application | Minimum not yet measured or published | No verified baseline | Installer and application size not yet published |
| Local AI | Depends on the selected model and runtime; minimum not yet published | Depends on model and runtime; no supported GPU baseline is published | Model and runtime storage needs depend on the approved package |

The project has not selected and approved a public model/runtime bundle. Do not treat internal test hardware or model benchmarks as minimum requirements.

## Connectivity and dependencies

- Optional remote AI providers require an internet connection and explicit user consent.
- The local-first product direction does not guarantee that all workflows work offline.
- Windows packaging is configured for NSIS/MSI and a WebView2 bootstrapper, but install behavior has not been qualified for a public release.
- Dependencies, model licenses, and third-party notices will be listed with the authorized release.

