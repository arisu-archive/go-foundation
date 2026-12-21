# Repository boundary

This is a foundation repository, not an application template.

## Stable baseline

The stable part is the developer workflow. Tool versions, formatting, linting,
tests, vetting, hooks, CI, and release metadata are kept generic so they can be
used by both service and SDK repositories.

## Deliberate exclusions

There is no prescribed domain model or package topology. In particular, this
repository does not choose DDD, HTTP, database, messaging, migrations, generated
clients, or a command-line application for downstream consumers.

The `internal/foundation` package is documentation-only. It is a visible signal
that the repository is healthy while leaving the consumer's public and private
API boundaries open.

## Consumer decisions

Each consumer chooses its own module packages, entrypoints, runtime adapters,
public API compatibility rules, and business-specific verification. Those
decisions belong in the consumer repository rather than in this baseline.
