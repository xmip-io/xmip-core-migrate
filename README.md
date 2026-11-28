# xmip-core-migrate

Migration: moving an integration built on another platform onto Xmip. It
reads the other product's configuration — its bindings, its flows — and
writes Xmip artifacts from it, with a report of whatever has no equivalent
in Xmip. It does not emulate the other product's runtime and invents no
replacement for what it cannot carry over.

It is the estate's one home for migration: ADR-0058, amendment 2026-09-22,
the owner, *xmip-core-migrate is the home for migration code*. Mounted again
on 2026-11-28, the owner that day, *Mount the rest, they should have code*,
before any was written: the estate searched that day read no other product's
configuration anywhere (ADR-0058, amendment 2026-11-28). It mounts as a
Capability, where ADR-0058 had it until 2026-09-19.

## Build and test

```powershell
cargo test --package xmip-core-migrate
```

No dependency yet; it builds only inside the estate, as every module does
(ADR-0016, amendment 2026-11-27).
