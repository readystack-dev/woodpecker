# Woodpecker v3.21.0 — ReadyStack release `v3.21.0-CE-ubuntu24.04-r3`

Generated 2026-12-31 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:eda66dc0c6f85c265bea1640b844d7d968c425f73a02d9ca37191838304d8649` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:773440be6c286fa7636df32e5d4a83b73db4029226b983363eec22bec172797e` [`TARGET_DIGEST.txt`].
- **Upstream:** Woodpecker v3.21.0 built from source at `v3.21.0` of https://github.com/woodpecker-ci/woodpecker — upstream notes: https://github.com/woodpecker-ci/woodpecker/releases/tag/v3.21.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `woodpecker`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.21.0-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (v3.21.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.58.0`: not raised, upstream already pins `v0.59.0` (shipped: `v0.60.0`)
  - `golang.org/x/net` raised from upstream's `v0.63.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.85.0` (shipped: `v1.85.0`)
  - `golang.org/x/image` at least `v0.45.0`: not raised, upstream already pins `v0.48.0` (shipped: `v0.48.0`)
  - `golang.org/x/mod` at least `v0.40.0`: not raised, upstream already pins `v0.42.0` (shipped: `v0.42.0`)
- Woodpecker v3.21.0 is unchanged from the release this supersedes (v3.21.0-CE-ubuntu24.04-r2); this release rebuilds it. Changes: libsqlite3-0 moves from 3.45.1-1ubuntu2.12 to 3.45.1-1ubuntu2.15 (USN-9927-1); sqlite3 moves from 3.45.1-1ubuntu2.12 to 3.45.1-1ubuntu2.15 (USN-9927-1). Settings, ports and data volumes are those of v3.21.0-CE-ubuntu24.04-r2: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-30)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `woodpecker` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:773440be6c286fa7636df32e5d4a83b73db4029226b983363eec22bec172797e`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (3 authored, 2 kept in the suite; 1 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /healthz` (204), `GET /version` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it (`GET /api/info`) was answered with the same page the build's test container served for a made-up path, so it could not show the path exists (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **low** (ReadyStack package): VERIFY.md: L-A39: claims a signed SLSA Verification Summary Attestation that no record produced (previous-round finding and carried defect RSD-woodpecker-f4f3f0d6b0 still present). [`RSD-woodpecker-0145a6a8f0`]
- **low** (ReadyStack package): VERIFY.md: L-A39: instructs running `cosign verify-attestation --type https://slsa.dev/verification_summary/v1`, which finds no matching VSA attestation on this image. [`RSD-woodpecker-43ef6cefbd`] (carried from `v3.21.0-CE-ubuntu24.04-r2`, recorded there as `RSD-woodpecker-46a88c0856`)
- **low** (ReadyStack package): VERIFY.md: L-A39: claims a signed VSA attestation that no record produced; the verify-attestation command at line 28 would find none. [`RSD-woodpecker-0317f6021a`] (carried from `v3.21.0-CE-ubuntu24.04-r1`, recorded there as `RSD-woodpecker-fbcaa1260a`)
- **low** (ReadyStack package): VERIFY.md: L-A39: instructs running `cosign verify-attestation --type https://slsa.dev/verification_summary/v1`, which finds no matching VSA attestation on this image (previous-round finding and carried defect… [`RSD-woodpecker-309bdf86a4`]

## Defects fixed

- 14 problems found before release and fixed before it shipped (14 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

