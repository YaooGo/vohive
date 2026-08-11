# YaooGo VoHive Fork Migration Implementation Plan

> **For Codex:** Execute this plan task-by-task, verifying each migration
> boundary before publishing.

**Goal:** Move the maintained fork to `github.com/YaooGo/vohive` while
preserving upstream-required legal attribution.

**Architecture:** The Go module identity is the single source of truth for
first-party imports and linker variables. Build, Docker, updater, and README
metadata are then aligned with that identity. External dependency paths are
not changed.

**Tech Stack:** Go 1.26, Docker, GitHub Releases, Git.

---

### Task 1: Change the first-party module identity

**Files:**
- Modify: `go.mod`
- Modify: all Go source and test files importing
  `github.com/iniwex5/vohive/...`
- Modify: `Makefile`, `Dockerfile.github`

1. Replace only the `github.com/iniwex5/vohive` prefix with
   `github.com/YaooGo/vohive`.
2. Leave dependencies such as `github.com/iniwex5/vowifi-go` unchanged.
3. Run `gofmt` on modified Go files and `go test ./...`.

### Task 2: Align fork-facing metadata

**Files:**
- Modify: `README.md`, `DOCKERHUB.md`, `internal/updater/updater.go`

1. Add a concise, accurate fork-maintenance note to the README.
2. Change documentation and update-release lookups to `YaooGo/vohive`.
3. Preserve `LICENSE` and its required upstream notice unchanged.
4. Run a targeted repository search for stale first-party references.

### Task 3: Publish safely

**Files:**
- Modify: Git remote configuration only

1. Review the diff and run the complete Go test suite.
2. Commit with the repository's Lore commit format.
3. Change `origin` to `https://github.com/YaooGo/vohive.git` and push the
   verified migration branch.
4. Push the same verified commit to `origin/main` only if the remote accepts
   the fast-forward update.
