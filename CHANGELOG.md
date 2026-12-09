<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
The version follows the jspassgen suite and moves by `0.0.1`.

## [0.0.26] - 2026-12-10

The suite's fifth lockstep release. The library's API and behaviour
are unchanged from 0.0.25.

### Added

- The README's Security section links the project's [OpenSSF Best
  Practices entry](https://www.bestpractices.dev/projects/17856), which
  reached the passing level on 2026-12-09.

### Fixed

- The roadmap lists 0.0.25 among the `Jspassgen` versions on NuGet; it
  still stopped at 0.0.24 after 0.0.25 was published.

### Changed

- Dependabot waits 7 days after a release before it proposes an update
  (`cooldown` `default-days: 7` on every ecosystem in
  `.github/dependabot.yml`), the minimum release age applied to every
  dependency. Security updates are not delayed.
- The version is `0.0.26`, in lockstep with the jspassgen suite.
- `global.json` no longer rolls forward (`"rollForward": "disable"`):
  the .NET SDK it pins, 10.0.405, is the only one that builds the
  repository, locally and in CI. A newer SDK installed on a machine or
  runner can no longer change the `Microsoft.NET.ILLink.Tasks` entry
  in the library's lock file and fail CI's locked restore. Building
  now needs exactly SDK 10.0.405, and moving it is a deliberate change
  of `global.json`, `mise.toml` and the lock files together.
- `scripts/verify-release-versions` (`make verify-versions`, CI's
  Release versions agree job) also fails when `mise.toml` pins another
  .NET SDK than `global.json`.
- Dependabot proposes .NET SDK updates (the `dotnet-sdk` ecosystem,
  weekly). Each pull request is folded into the release branch together
  with `mise.toml` and the lock files regenerated on the new SDK.
- `mise.toml` pins Node.js 24.23.0 instead of the floating `24`. It
  bundles npm 11.21.3, which knows the `min-release-age` setting;
  npm 11.9.0 (Node.js 24.14.0) warns that it is an unknown config.

## [0.0.25] - 2026-12-08

The suite's fourth lockstep release. The library's API and behaviour
are unchanged from 0.0.24.

### Fixed

- The release notes' checksums list `SHA256SUMS` itself, so every
  asset attached to a release has its SHA-256 in the notes. The 0.0.23
  and 0.0.24 notes omitted it; the 0.0.24 notes were corrected.
- The csproj comment no longer says nothing is published: `Jspassgen`
  0.0.22, 0.0.23 and 0.0.24 are on NuGet. The roadmap no longer says
  the ecosystem `active` status is unset: jspassgen has marked every
  member active since its 0.0.23.

### Changed

- The version is `0.0.25`, in lockstep with the jspassgen suite.
- The README logo loads from cloudcdn.pro instead of
  raw.githubusercontent.com, as jspassgen's does since 0.0.25.
- Build tooling: SonarAnalyzer.CSharp moves from 10.36.0.15337 to
  10.38.0.16364, xunit.runner.visualstudio from 4.0.1 to 4.0.2 and
  the CycloneDX .NET tool from 6.3.1 to 6.3.2. No new package enters
  the lock files. The library itself is unchanged.
- CI actions: github/codeql-action (init, analyze, upload-sarif) moves
  from 4.39.3 to 4.39.5, actions/setup-node from 7.1.0 to 7.2.0 and
  ossf/scorecard-action from 2.5.0 to 2.6.0, each pinned by commit
  SHA.
- The .NET SDK pin (`global.json`, `mise.toml`) moves from 10.0.404
  to 10.0.405 (runtime 10.0.16), and the library's lock file records
  Microsoft.NET.ILLink.Tasks 10.0.16 instead of 10.0.15. CI installs
  the newest 10.0 SDK, and its locked restore failed against the old
  entry.

## [0.0.24] - 2026-11-21

The suite's third lockstep release. The library's API and behaviour
are unchanged from 0.0.23.

### Added

- Releases carry their SLSA build provenance. The release workflow
  attests every release file with `actions/attest-build-provenance`,
  signed through Sigstore and stored as a GitHub attestation, and
  attaches the bundle, listed in the release checksums, as
  `jspassgen-sdk-dotnet-<version>.intoto.jsonl`. Check a download with
  `gh attestation verify <file> --repo sebastienrousseau/jspassgen-sdk-dotnet`.
  This answers the OpenSSF Scorecard Signed-Releases check.

### Changed

- The version is `0.0.24`, in lockstep with the jspassgen suite.

## [0.0.23] - 2026-11-20

The suite's second lockstep release. The library's API and behaviour
are unchanged from 0.0.22.

### Added

- `.github/CODEOWNERS`: every file is owned by the maintainer, whose
  review the `main` ruleset requires.
- FsCheck property-based tests of the random source
  (`CryptoRandomSourceProperties`): `GetBytes` returns exactly `count`
  bytes, `NextInt(max)` stays in [0, max) for bounds from 1 to
  `int.MaxValue`, and both reject every argument below 1. They run
  with the unit tests; `FsCheck.Xunit` 3.6.0 is a test-only package,
  pinned exactly.

### Changed

- The version is `0.0.23`, in lockstep with the jspassgen suite.

## [0.0.22] - 2026-11-18

The first release, with the first jspassgen suite release. This
repository joins the suite at the suite's version, never at `0.0.1`
(jspassgen ADR 0001).

### Added

- `IRandomSource`, the .NET form of jspassgen's `RandomGeneratorPort`:
  `GetBytes(count)` and `NextInt(max)`, both throwing
  `ArgumentOutOfRangeException` below 1.
- `CryptoRandomSource` on `RandomNumberGenerator`, with an unbiased
  `NextInt` (`RandomNumberGenerator.GetInt32`), and its unit tests at
  100 % line and branch coverage: range, argument errors, a
  chi-squared uniformity test and a modulo-bias test.
- The repository standard: the `make check` gate, CI on Linux, Windows
  and macOS, CodeQL, OpenSSF Scorecard, DCO and docs-lint workflows,
  Dependabot, and the community and policy documents.
- The release workflow (`.github/workflows/release.yml`) for a pushed
  `v<version>` tag: `scripts/verify-release-tag` refuses a tag that is
  not annotated, not signed by a key in `KEYS.asc`, not on the released
  commit, or not named and worded for the csproj version; then
  `make check`, the package and its symbols package, a CycloneDX SBOM,
  `SHA256SUMS`, SLSA build provenance, NuGet trusted publishing behind
  the `nuget` environment, and a draft GitHub release.
- A symbols package (`Jspassgen.<version>.snupkg`) beside the `.nupkg`.

### Not yet

- The password generators, validation and entropy calculation, the
  vendored conformance kit (`conformance/`, `ci/core.ref`), examples,
  benchmarks, fuzzing, the rendered manual and the demo. They come in a
  later version.
