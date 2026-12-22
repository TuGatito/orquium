# Architecture Decision Records

ADR files record decisions that constrain implementation phases. Each record
states context, decision, alternatives and consequences. When an assumption
changes, add a new record or amend the existing one with a visible note.

| ADR | Status | Decision |
|---|---|---|
| [0001](0001-package-organization.md) | Accepted | Keep the core pure and isolate backend adapters in separate packages |
| [0002](0002-text-measurement.md) | Accepted | Measure text from backend-supplied metrics through pure UI integration code |
| [0003](0003-v1-versioning.md) | Accepted | Coordinate the v1 version line, pin package commits/locks, and gate publication on explicit approval |

F0 establishes records 0001–0002; F8 adds the v1 versioning/publication record
0003. Later major-line changes should add or amend an ADR before changing a
public contract.
