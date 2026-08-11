# YaooGo VoHive Fork Migration Design

## Goal

Prepare `github.com/YaooGo/vohive` as a maintainable, noncommercial fork of
the existing VoHive project, without breaking Go module resolution, build-time
version injection, or release-update behavior.

## Scope

- Change the project module path and every first-party import from
  `github.com/iniwex5/vohive` to `github.com/YaooGo/vohive`.
- Point first-party build, Docker, documentation, and update-release settings
  at the YaooGo repository.
- Preserve third-party dependency import paths, the upstream PolyForm license,
  its required notice, and the existing Git history.
- Add a short fork notice to the README so repository users can distinguish
  upstream attribution from current maintenance.

## Non-goals

- Replacing dependencies still published by `iniwex5`.
- Removing copyright, attribution, or license terms.
- Altering application features or deployment behavior beyond the repository
  destination used for self-updates.

## Verification

- Search the repository to confirm no first-party `iniwex5/vohive` reference
  remains outside the preserved upstream license notice.
- Run `go test ./...`.
- Confirm the new `origin` URL and push the migration branch to the target
  repository, then set the target's `main` branch only after the push succeeds.
