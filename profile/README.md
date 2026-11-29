# Studio PxG

**Independent Game Development Studio & Production Engineering — Honolulu, Hawaii**

Studio PxG builds deterministic tactical games alongside the 3D asset pipelines, Unity editor tooling, and distributed compute infrastructure behind them.

## Flagship IP & Core Pillars

| Pillar | Stack | Focus |
| :--- | :--- | :--- |
| **CARDFRONT (CARDCRAFT Engine)** | Unity 6, C#, URP / HLSL, UI Toolkit | Deterministic 5x5 tactical card battler with zero-GC simulation and stylized rendering |
| **CGS Asset Pipeline (`pxg-cgs`)** | Python, Blender 4.x, Headless QA | Automated 3D rigging, orthographic sprite-sheet rendering, and multi-gate visual verification |
| **LumenForge & Studio Tooling** | TypeScript, Rust, Unity Editor Tools | Game-dev orchestration, Unity ScriptableObjects management (`SoMU`), automated QA (`VECTOR`), and publishing (`protogen-rs`) |
| **Sovereign Compute Fabric** | Rust, Python, Distributed GPU | Local-first multi-GPU routing, headless CI/CD, and multi-VCS GitOps (GitLab, GitHub, Perforce, UVCS) |

## Engineering Standards

- **Zero-GC hot paths**: Allocation-free simulation loops, Burst/DOTS where applicable, and strict frame-budget discipline.
- **Deterministic verification**: Automated EditMode/PlayMode NUnit gates, headless Blender/VLM QA checks, and cleanroom IP hygiene.
- **Asset & repo discipline**: Git LFS / Perforce for binary assets, protected `main` branches, and explicit licensing on every repository.

---

*Studio PxG LLC*
