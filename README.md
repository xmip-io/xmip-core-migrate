# xmip-core-migrate

Migration: moving an integration built on another platform, such as
BizTalk or MuleSoft, onto Xmip. This repository is the estate's one home for
that code (the owner, 2026-09-22: *xmip-core-migrate is the home for
migration code*; ADR-0058, amendment 2026-09-22).

No code exists yet. The crate holds no function: it reads no other
product's configuration and writes no Xmip artifact. It is mounted ahead of
its code (the owner, 2026-11-28: *Mount the rest, they should have code*;
ADR-0058, amendment 2026-11-28).

## Build and test

```powershell
cargo test --package xmip-core-migrate
```

No dependency yet; it builds only inside the estate, as every module does
(ADR-0016, amendment 2026-11-27).
