# Provenance — Woodpecker (`v3.21.0-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/woodpecker-ci/woodpecker
- Revision built: `v3.21.0` (commit `ba33b167d0dcb1ec569a6fe652db99b4d6428f84`)
- Source tree: `1d7c514615ba0b5dbc80957533e2b04db9692c92c8082b225a50b48f0c489aad` over 1750 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798596577` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r3` — index digest `sha256:eda66dc0c6f85c265bea1640b844d7d968c425f73a02d9ca37191838304d8649` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:773440be6c286fa7636df32e5d4a83b73db4029226b983363eec22bec172797e` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 42 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 4, image digests 3, dependency versions readystack sets 13, pins in the kit's dockerfiles 13, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-woodpecker-v3.21.0-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-woodpecker-v3.21.0-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/woodpecker/trail/v3.21.0-CE-ubuntu24.04-r3.

