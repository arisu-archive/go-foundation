# Contributing

## Setup

1. Install Go and [Task](https://taskfile.dev/).
2. Run `task doctor` to inspect active Go and pinned repository tools.
3. Run `task hooks:install` to install the Lefthook Git hooks.

## Before opening a change

1. Keep the foundation architecture-neutral: do not add business logic,
   transport/storage adapters, or framework-specific linter bans.
2. Keep tool versions pinned in `Taskfile.yml` (not duplicated in hooks or CI).
3. Run `task ci` (and `task vulncheck` when online) before opening a pull
   request.
4. Keep `Taskfile.yml` commands cross-platform across Linux, macOS, and Windows.

## Git hooks

`task hooks:install` enables Lefthook across five lifecycle stages:

- `pre-commit` (parallel): conflict/whitespace check, >1 MiB staged file guard, `gitleaks` staged secret scan, `.editorconfig` check, staged Go formatting, `go vet`, all linters (`task lint`), `go.mod` check, `.golangci.yml` / `lefthook.yml` schema validation, and `actionlint` / `pinact` workflow checks.
- `commit-msg`: Conventional Commits format check (for example, `feat: add task` or `fix(ci): pin workflow`).
- `pre-push` (parallel): full local CI gate (`build`, `fmt:check`, `vet`, `vet:cross`, `lint`, `mod:check`, `hooks:check`, `editorconfig:check`, `actions:lint`, `actions:pin:check`, `secrets:check`, `test:race`).
- `post-merge` / `post-checkout`: runs `go mod download` whenever `go.mod` or `go.sum` changes. A new worktree skips it, and Go downloads modules on demand.

`git commit` is refused while `task lint` finds something. The check runs when a
Go file, `go.mod`, `go.sum` or `.golangci.yml` is staged. It reads the whole
working tree, so unfinished work that you did not stage can also stop a commit.
Put that work aside with `git stash push --keep-index --include-untracked`,
commit, then run `git stash pop`. Merge commits and rebases skip `pre-commit`,
and `pre-push` checks them.
