# Local AI

## Current status

The private development product includes an AI gateway and a local-provider path. Local inference has been exercised in internal QA, but no model/runtime bundle has been selected and approved for public distribution.

The release path remains dependent on an approved runtime artifact, model redistribution terms, checksums, signing, and installation qualification. This repository does not distribute model files, sidecars, or credentials.

## Hardware and model choice

Requirements depend on the selected model and runtime. Julia has not published supported CPU, RAM, GPU, VRAM, or storage minimums. Internal test hardware and performance measurements are not user-facing system requirements.

## Remote providers

Optional remote-provider paths require explicit user consent and an internet connection. Selected prompts or knowledge context may be sent to the chosen provider, whose privacy and retention policies apply. Review those terms before enabling a provider.

## Availability

Until a release states otherwise, do not assume that local AI is bundled, available offline, or compatible with a particular model or GPU. Check the [release notes](https://github.com/danielunibe/Julia-AI/releases) for approved model/runtime details.

