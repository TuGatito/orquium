# Architecture Decision Records

ADR files record decisions that constrain implementation phases. Each record
states context, decision, alternatives and consequences. When an assumption
changes, add a new record or amend the existing one with a visible note.

| ADR | Status | Decision |
|---|---|---|
| [0001](0001-package-organization.md) | Accepted | Keep the core pure and isolate backend adapters in separate packages |
| [0002](0002-text-measurement.md) | Accepted | Measure text from backend-supplied metrics through pure UI integration code |

F0 establishes these two records. Later phases add records for decisions that
affect public contracts, for example a font-metrics API change, capability
tiers for 3D rendering or a change to the frame boundary.
