# Contributing to Studio PxG Repositories

1. **Branching**: Branch from `main` using `feat/<scope>`, `fix/<scope>`, or `chore/<scope>`. Never force-push `main`.
2. **Commits**: Use concise conventional commits (`feat(combat): ...`, `fix(shader): ...`, `ci(unity): ...`).
3. **Code Quality**: Run the repository's linter and test suite before opening a PR. Keep hot gameplay loops zero-GC.
4. **Binary Assets**: Keep source art and large binaries in Git LFS or Perforce; never commit uncompressed build artifacts (`Library/`, `Temp/`, `Logs/`, `Builds/`).
5. **Security**: Never commit `.env` files, API keys, certificates, or credentials.
