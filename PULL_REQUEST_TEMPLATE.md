## Summary
<!-- Concise description of what changed and why. -->

## Type of Change
- [ ] Gameplay / Engine feature
- [ ] Art / Shader / VFX / Audio asset
- [ ] Tooling / Pipeline / CI
- [ ] Bug fix
- [ ] Refactor / Performance

## Game-Dev Verification Checklist
- [ ] Compiles cleanly with zero new warnings (`Unity` / `cargo` / `pytest` / `ruff` / `tsc`)
- [ ] Automated tests pass (EditMode / PlayMode / unit tests)
- [ ] **Performance / GC**: No per-frame heap allocations introduced in `Update` / hot simulation paths
- [ ] **Binary assets**: Large assets (`.fbx`, `.blend`, `.png`, `.wav`, `.psd`) tracked via Git LFS or Perforce
- [ ] **Security & IP**: Zero secrets, tokens, local paths, or unapproved third-party assets committed
- [ ] Visual / in-engine verification captured (screenshot, PlayMode pass, or QA receipt) if UI/rendering changed
