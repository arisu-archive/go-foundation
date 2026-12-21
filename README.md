# go-foundation

`go-foundation` is an architecture-neutral starting point for Go repositories.
It settles formatting, strict linting, vetting, Git hooks, CI, and release
automation before a repository chooses its application or SDK layout.

## What belongs here

- A Go module with a pinned `toolchain` directive and a documentation-only
  `internal/foundation` package.
- Strict, architecture-neutral `.golangci.yml` (65 linters including `modernize`,
  `usetesting`, `exptostd`, `recvcheck`, `iface`; `gci` + `gofumpt`; and
  deprecated-module guards).
- A cross-platform `Taskfile.yml` (Linux, macOS, Windows) that serves as the
  single source of truth for pinned pure-Go tools (`golangci-lint`, `lefthook`,
  `govulncheck`, `actionlint`, `gitleaks`, `editorconfig-checker`, `pinact`)
  via `go run ...@version`.
- GitHub Actions CI (`go-version-file: go.mod`, 3-OS matrix, concurrency
  cancellation, separate `vulncheck` job), Lefthook hooks, Renovate, and
  Go-compatible Release Please configuration (`vX.Y.Z` root tags).

## What does not belong here

This repository intentionally omits business logic, DDD module layouts, HTTP
servers, CLIs, databases, migrations, and framework-specific linter rules
(such as `depguard` service layers or test-framework bans). Consumers add those
when their architecture is chosen. For a full service template, see
`go-service-starter`.

## Local workflow

Install [Go](https://go.dev/) and [Task](https://taskfile.dev/). All other
repository tools (`golangci-lint`, `lefthook`, `govulncheck`, `actionlint`,
`gitleaks`, `editorconfig-checker`, `pinact`) are pinned in `Taskfile.yml` and
invoked through `go run ...@version` using the toolchain declared in `go.mod`.

```sh
task doctor              # Print Go and pinned tool versions
task hooks:install       # Install Lefthook hooks (pre-commit, commit-msg, pre-push, post-merge, post-checkout)
task fmt                 # Format Go files (gci + gofumpt)
task lint                # Verify .golangci.yml and lint default + integration builds
task vet                 # Run go vet (default + integration)
task editorconfig:check  # Check .editorconfig compliance across the repo
task actions:lint        # Lint .github/workflows with actionlint
task actions:pin:check   # Verify GitHub Actions are pinned to matching commit SHAs
task secrets:check       # Scan repository files for leaked secrets with gitleaks
task test:race           # Run unit tests with -race and -shuffle=on
task ci                  # Run the full local CI verification suite
task vulncheck           # Run govulncheck against reachable packages
```

To use a pre-installed binary instead of `go run`:

```sh
task lint GOLANGCI_LINT=golangci-lint
```

## Governance checklist for new repositories

When creating a repository from this template:

1. Update the module path in `go.mod`, `.golangci.yml` (`gci` / `gofumpt`), and
   `release-please-config.json`.
2. Confirm `LICENSE` and `SECURITY.md` match your distribution and disclosure
   policy.
3. Run `task hooks:install` and `task ci`.
