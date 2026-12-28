# Provenance — Woodpecker (`v3.21.0-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/woodpecker-ci/woodpecker
- Revision built: `v3.21.0` (commit `ba33b167d0dcb1ec569a6fe652db99b4d6428f84`)
- Source tree: `1d7c514615ba0b5dbc80957533e2b04db9692c92c8082b225a50b48f0c489aad` over 1750 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796779420` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r2` — index digest `sha256:e3a6e129c45ff6c8dcb8c7b66744bac2c37db6db66ab220d1d764a0e3286c903` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:6dd346b223935e0c050df7ef8207c15de88e58f9600539b86322c91f192eb952` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 40 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 4, image digests 3, dependency versions readystack sets 11, pins in the kit's dockerfiles 13, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-woodpecker-v3.21.0-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-woodpecker-v3.21.0-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/woodpecker/trail/v3.21.0-CE-ubuntu24.04-r2.

