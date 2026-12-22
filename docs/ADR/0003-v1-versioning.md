# ADR 0003 — v1 versioning and compatibility

## Context

F8 closes the v1 line after F0–F7 established the pure core, optional headless
and kit packages, and separate raylib/Tesela adapters. The project needs a
clear versioning policy, compatibility criteria and publication gate without
silently breaking the neutral contracts or contaminating the pure core.

## Decision

1. Root core and optional pure packages use coordinated semantic versions
   starting at `1.0.0` for the v1 line; adapters remain separately versioned
   and pin core commits/versions with locks.
2. Within v1, public names/signatures, neutral command meanings, ordering keys
   and frame-order stages are backward-compatible; additions are minor and
   fixes are patch. Breaking contract changes require a new major version.
3. Deprecated APIs remain documented for at least one minor before removal.
4. Every package pins concrete dependency commits and commits its lock; moving
   a pin requires rerunning package tests, purity audit and affected smoke
   tests.
5. F8 publication is a repository release candidate. Registry/tag publication
   requires explicit user approval and the checklist in `docs/VERSIONING.md`.

## Alternatives

- **Unversioned commit-only consumption:** rejected for serious users; locks
  still pin commits, but versioning communicates compatibility and migration.
- **Lockstep versioning of adapters with core:** rejected because adapters
  have independent backend dependencies and release cadence; they declare
  compatibility constraints instead.
- **Automatic publishing on phase completion:** rejected; publication requires
  explicit approval and final gate confirmation.

## Consequences

- Users can rely on stable v1 contracts and clear changelog entries.
- Package authors/adapters must update pins and locks deliberately.
- Native boundaries and capability declarations remain explicit and testable.
- Publishing remains a controlled manual step after this candidate.
