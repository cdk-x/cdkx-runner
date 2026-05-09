# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**cdkx-runner** is the execution runtime for [CDKx](https://github.com/cdkx/cdkx). It reads JSON stack manifests produced by CDKx, resolves a DAG of infrastructure resources, executes them in dependency order against the target cloud provider(s), manages state across runs, and streams real-time execution events.

```
cdkx (manifest generator)
    │  JSON stack manifest
    ▼
cdkx-runner (this repo)
    ├── parses & validates manifest
    ├── builds and resolves the DAG
    ├── dispatches to provider(s)
    ├── manages execution state
    └── streams events
```

Go version: **1.24**

## JIRA Project

- **jira project:** cdkx

## Commands

```bash
# Build
go build ./...
go run ./cmd/cdkx-runner

# Test
go test ./...
go test -race ./...
go test -run TestFoo ./internal/dag     # single test in a specific package
go test -cover -coverprofile=coverage.out ./...
go tool cover -html=coverage.out        # view coverage in browser

# Lint & vet
go vet ./...
golangci-lint run

# Format
gofmt -w .
goimports -w .

# Module hygiene
go mod tidy
go mod verify
```

## Planned Architecture

The codebase follows standard Go project layout. Key internal packages to build:

| Package | Responsibility |
|---|---|
| `cmd/cdkx-runner` | CLI entry point — parse flags, load manifest, wire dependencies |
| `internal/manifest` | Parse and validate the JSON stack manifest produced by CDKx |
| `internal/dag` | Build a dependency graph from manifest resources, resolve execution order (topological sort), detect cycles |
| `internal/executor` | Walk the DAG, dispatch resource operations concurrently where the graph allows, handle retries |
| `internal/provider` | Provider abstraction — interface + concrete implementations per cloud (AWS, GCP, Azure, local) |
| `internal/state` | Read/write execution state so runs are resumable and idempotent |
| `internal/event` | Event bus / stream — emit structured events for each resource lifecycle change |

### Core Design Decisions

**DAG execution**: Resources in the manifest carry dependency declarations. The `dag` package builds an adjacency list, does a topological sort, and the executor processes nodes level-by-level — nodes within the same level can run in parallel via goroutines coordinated with `errgroup`.

**Provider interface**: Each cloud backend implements a common interface (e.g., `Deploy(ctx, resource) error`, `Destroy(ctx, resource) error`, `Status(ctx, resource) (State, error)`). The executor only talks to this interface; provider-specific logic is isolated.

**State management**: State is keyed by `(stack-id, resource-id)`. It must be read before each operation (to detect drift / already-deployed resources) and written atomically after each successful operation.

**Event streaming**: Emit events at resource start, success, failure, and skip. Consumers (CLI output, CI integrations) subscribe to the event stream. Use channels, not callbacks.

**Context propagation**: Every operation accepts `context.Context` as its first argument for cancellation and timeout.

## Conventions

### Go skills (always invoke before writing code or tests)

This repo has two Go skills installed under `.agents/skills/`:

- **`golang-patterns`** — invoke with `/golang-patterns` when writing any new Go code. Covers idiomatic patterns: accept interfaces / return structs, functional options, error wrapping, concurrency with `errgroup`, avoiding goroutine leaks, package organization.
- **`golang-testing`** — invoke with `/golang-testing` when writing tests. Covers TDD workflow, table-driven tests with `t.Run` subtests, test helpers with `t.Helper()`, golden files, mocking via interfaces, benchmarks, and fuzz tests.

Always load the relevant skill before implementing — do not rely on general Go knowledge alone.

### Other conventions

- Wrap errors with `fmt.Errorf("operation context: %w", err)`.
- Test files live alongside the code they test (`foo_test.go` next to `foo.go`).
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) — use the `conventional-commits` skill.
- Suggested scopes: `manifest`, `dag`, `executor`, `provider`, `state`, `event`, `cmd`, `repo`.

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->
