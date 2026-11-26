---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
---
# Modern Go (1.26 / 1.27)

> Patch on top of skill `go` (spf13), which is current through Go 1.25.
> Only what the skill does not yet cover.

## Go 1.27

- **Generic methods** — methods can declare their own type parameters.
  Interface methods still cannot.
- **`encoding/json/v2` is stable.** Use it for new code. Defaults differ from v1:
  rejects invalid UTF-8 and duplicate keys; matches field names case-sensitively;
  marshals nil slices and maps as `[]` and `{}`, not `null`; errors on
  `time.Duration` unless an option sets a format. Check these when you move from v1.
  To keep one v1 behavior, pass an option. Do not stay on v1 for it.
- Custom types: implement `MarshalJSONTo` / `UnmarshalJSONFrom`, not
  `MarshalJSON` / `UnmarshalJSON`. They stream and pass options down.
  Use `encoding/json/jsontext` for token-level work.
- **`uuid` is in the standard library.** Drop `github.com/google/uuid`.
- `strings.CutLast` / `bytes.CutLast` — split at the last separator.
- `net/http/httptest.NewTestServer` — in-memory server, no real socket.
- `net/url.URL.Clone` and `Values.Clone` — deep copy.
- `crypto/mldsa` (ML-DSA, FIPS 204) and ML-DSA in `crypto/tls`, `crypto/x509`.
- `goroutineleak` pprof profile is now general. Endpoint:
  `/debug/pprof/goroutineleak`. Finds goroutines blocked forever.
- `go doc` accepts `package@version`.
- **macOS 13 Ventura is the minimum.** Check this before you build for Darwin.

## Go 1.26

- **`new(expression)`** — makes a pointer to a computed value.
  ```go
  p := new(yearsSince(born))   // no temp variable needed
  ```
- **`errors.AsType[T]`** — typed `errors.As`, no output pointer.
  ```go
  if pe, ok := errors.AsType[*fs.PathError](err); ok { ... }
  ```
- `log/slog.NewMultiHandler` — send one record to several handlers.
- `bytes.Buffer.Peek`, `testing.T.ArtifactDir()`, `reflect` iterator methods.
- `crypto/hpke` — RFC 9180 hybrid public key encryption.
- **Green Tea GC is on by default.** 10–40% less GC overhead. No code change.
- New scheduler metrics: `/sched/goroutines`, `/sched/threads:threads`.

## Tooling

- **`go fix` is the modernizer.** It rewrites old code to current idioms.
  Run it before a manual refactor:
  ```bash
  go fix -diff ./...   # preview
  go fix ./...         # apply
  ```
- `go mod init` now writes a go.mod one minor version *below* the toolchain.
  Set the line by hand if you need 1.27 features.
- `cmd/doc` is gone. Use `go doc`.

## Safe file paths: `os.Root` (Go 1.24)

The skill does not cover this. Any path built from untrusted input must go
through `os.Root`. It cannot escape the directory, even through symlinks.

```go
root, err := os.OpenRoot("/srv/uploads")
if err != nil {
    return err
}
defer root.Close()

f, err := root.Open(userSuppliedName)  // "../../etc/passwd" fails here
```

Never use `filepath.Join(base, userInput)` as your only defence.
