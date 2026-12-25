![unFAIRweb.app — Monterey Edition](branding/wordmark.svg)

# unFAIRweb.app

**The Web. Nothing else.**

**Status: Pre-alpha — Engineering Preview. No browser release available.**

An independent browser project based on Ungoogled Chromium, intended to extend the useful life of Intel-based Macs. The name pays homage to the original WorldWideWeb browser developed on NeXT hardware at CERN. Powered by Chromium. Designed with redNeXT.

## Goals

- macOS Monterey 12.0, Intel x86_64.
- Minimal local new-tab page, Brave Search by default and Startpage as an alternative.
- Preserve sandboxing and certificate verification; minimize unnecessary background connections.
- Validate Metal and WebGPU with targeted compatibility fixes, not blanket security bypasses.
- Reproducible builds using MacPorts.

## Engineering status

Initial baseline: Chromium 150.0.7871.46 and [Ungoogled Chromium macOS 150.0.7871.46-1.1](https://github.com/ungoogled-software/ungoogled-chromium-macos/releases/tag/150.0.7871.46-1.1). Source extraction and a Clang 22 smoke test succeeded locally. The installed SDK is 13.1; upstream requires at least 15.0. The independent browser build is not yet validated. Security maintenance beyond upstream support is not guaranteed.

## Project family

- [Chromium](https://www.chromium.org/) and [Ungoogled Chromium](https://github.com/ungoogled-software/ungoogled-chromium): engine and upstream privacy modifications.
- [redNeXT](https://github.com/pbsxr/redNEXT): visual language.
- [Check-Control UI](https://github.com/pbsxr/check-control-ui): status semantics.
- [thREDline](https://github.com/pbsxr/thREDline): navigation concept, subject to evaluation.

See [Roadmap](ROADMAP.md), [Security](SECURITY.md) and [Third-party notices](THIRD_PARTY_NOTICES.md).

Publish coherent milestones, not intermediate build logs. Original project contributions are BSD-3-Clause licensed. Upstream licenses remain applicable. No affiliation with Google, Apple or CERN is implied.
