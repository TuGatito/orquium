# Versioning, compatibility and publication

## Version policy

Orquium follows semantic versioning for the library line:

- **MAJOR** — incompatible public API or behavioral-contract changes.
- **MINOR** — backward-compatible additions (new types, commands, helpers,
  capabilities) and additive documentation.
- **PATCH** — backward-compatible bug/security/documentation fixes.

The root `orquium` package and optional pure packages (`orquium-headless`,
`orquium-kit`) are versioned together for the v1 line. Adapters
(`orquium-raylib`, `orquium-tesela`) are separate packages with their own
manifests/locks; they declare compatible core versions/commits and backend
capabilities in their own docs.

## v1 compatibility contract

Within the v1 line:

- Existing public rune/omen/function/method names and signatures remain
  source-compatible; additive types/functions/methods are allowed.
- Public neutral command meanings, ordering keys, state meanings and frame
  contract stages remain stable. Capability additions must default safely and
  document rejection/fallback behavior.
- Core `kind = "pengu"` keeps zero native/FFI requirements and no `unsafe`,
  `raw<T>` or `extern` in public source.
- Avatar/storage contracts preserve entity generation, stale-handle rejection,
  explicit cleanup and no-hidden-global-state guarantees.
- Behavioral fixes that change observable buggy behavior are documented in
  `CHANGELOG.md`; intentional contract changes require a new major version.
- Deprecation policy: mark deprecated APIs in docs/changelog for at least one
  minor release before removal in the next major; no silent removal within v1.
- Migration from pre-1.0 experimental phases (F0–F8): F8 establishes v1.0.0
  from the phase APIs; users of earlier commit-level experiments should update
  manifests/locks to the v1.0.0 commit and follow the phase guides in this
  repository. There were no stable published prior releases to migrate.

## Package manifests and locks

- Root core: `name = "orquium"`, `version = "1.0.0"`, `kind = "pengu"`,
  entries/locks committed.
- Optional packages and examples pin concrete core commits in `pengu.toml`
  and commit their `pengu.lock`. Update dependency refs deliberately and rerun
  all package tests/audits when moving the pinned core commit.
- Template projects should replace example pins with the desired release
  commit/tag and commit their own lock.

## Publication checklist

Before publishing a release outside this repository (explicit approval
required):

1. Confirm all gates in `docs/TEST_MATRIX.md` pass, including root, headless,
   kit, raylib, Tesela, reference app, quickstarts and template checks.
2. Run all benchmarks and archive fresh results in `benchmarks/RESULTS.md`.
3. Regenerate `docs/API.md` with `pengu doc`.
4. Review `CHANGELOG.md`, `docs/AUDIT.md`, `docs/KNOWN_LIMITATIONS.md`, ADR
   index and capability matrix.
5. Confirm package manifests/locks and adapter native boundaries.
6. Tag/release only after explicit user approval; no registry publication is
   implied by committing the candidate.

## Release candidate status

F8 prepares **1.0.0** as a release candidate in the repository. Git commit/push
of the candidate is allowed by phase workflow; publishing packages/tags to
external registries is not performed without explicit approval.
