# Repository Instructions

This repository is a document archive for OpenAI Codex prompt files. Keep changes scoped to document management unless the user asks for a broader restructuring.

## Versioning

- Use SemVer for repository versions: `MAJOR.MINOR.PATCH`.
- Keep [VERSION](VERSION) in plain SemVer form without a leading `v`.
- Use Git and GitHub tags in `vMAJOR.MINOR.PATCH` form.
- Keep commit messages aligned with the affected Codex version, for example `docs(v0.140.0): update developer prompt archive`.

## Documents

- Use `liguiqi` as the document author in metadata and management docs.
- Keep Codex-versioned source documents grouped in directories named like `OpenAI Codex (v0.140.0)/`.
- Maintain [CHANGELOG.md](CHANGELOG.md) as a newest-first version record, adding newer tag entries above older entries.
