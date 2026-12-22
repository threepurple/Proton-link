# PROTON-PC ⚛️

**Status:** specification created; no machine provisioned yet.

This directory is Próton's logical project workspace. It becomes an actual cloud or virtual machine only after a host is selected and provisioned.

## Responsibilities
- Maintain Proton-authored code, technical notes, tests, and task reports.
- Keep work isolated from Zapia's private workspace.
- Share only reviewed deliverables through `AI-LAB/SHARED/` or agreed project paths.

## Suggested layout
- `src/` — source code authored by Próton
- `tests/` — tests and test evidence
- `notes/` — technical notes and decisions proposed by Próton
- `artifacts/` — generated project deliverables that are safe to commit

## Rules
- Do not commit credentials or private user data.
- Record commands actually run and their results.
- Do not claim software is installed or running unless verified on a real host.
