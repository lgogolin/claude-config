---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
---
# Modern Go (1.26 / 1.27) — Patch

> Patch on top of skill `go` (spf13), which covers Go through 1.27.
> Only what the skill does not cover. Source: go.dev/doc/go1.26, go.dev/doc/go1.27.

## Tooling

- **`go fix` is the modernizer** (1.26). It rewrites code to current idioms.
  Run it before a manual refactor: `go fix ./...`
- **`go mod init` writes `go 1.(N-1).0`** (1.26). A 1.27 toolchain writes
  `go 1.26.0`. Set the line by hand to use 1.27 features.
- **Go 1.27 needs macOS 13 Ventura or later.**

## Changes That Break A Build Or Change A Diff

- Removed GODEBUG settings (`asynctimerchan`, `gotypesalias`, `tls10server`, ...)
  accept only their final default. An old value in `go.mod` or `//go:debug`
  fails the build (1.27).
- `gofmt` alignment changed. Old code can get whitespace-only diffs (1.27).
- `go vet` reports `%w` with a pointer to an error type (`*E`) (1.27).
- `go mod tidy` merges `require` blocks into at most two (1.27).
- `net/url.Parse` rejects colons in the host, e.g. `http://h:80:80/` (1.26).
- Crypto `GenerateKey`, `Sign` and similar ignore the `random` parameter (1.26).
  Tests that pass a fixed reader for repeatable output now get random output.
