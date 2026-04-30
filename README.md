# cdkx-runner

[![Build](https://img.shields.io/github/actions/workflow/status/cdkx/cdkx-runner/ci.yml?branch=main&label=build)](https://github.com/cdkx/cdkx-runner/actions)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square)](LICENSE)
[![Go Version](https://img.shields.io/badge/go-1.24-00ADD8?logo=go)](https://go.dev)
[![CDKx](https://img.shields.io/badge/part%20of-CDKx-6366f1)](https://github.com/jumptothecloud/cdkx)

**cdkx-runner** is the execution runtime for [CDKx](https://github.com/jumptothecloud/cdkx). It reads JSON manifests produced by CDKx, evaluates and runs DAG-based infrastructure plans, coordinates providers, manages state, and streams execution events — across local, CI, and cloud environments.

---

## How it fits in CDKx

```
cdkx (manifest generator)
    │
    │  JSON stack manifest
    ▼
cdkx-runner (this repo)
    │
    ├── resolves DAG
    ├── coordinates cloud providers
    ├── manages state
    └── streams execution events
```

CDKx generates the infrastructure manifest describing which resources to deploy and how they relate. cdkx-runner takes that manifest and drives the actual deployment against the target cloud provider(s).

## Features

- DAG-based execution with dependency resolution
- Multi-provider support (local, CI, cloud)
- State management across runs
- Real-time execution event streaming
- JSON manifest driven — no proprietary DSL at runtime

## Getting Started

> Work in progress.

## License

[Apache 2.0](LICENSE)
