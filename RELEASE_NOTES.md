# Woodpecker v3.21.0 — ReadyStack release `v3.21.0-CE-ubuntu24.04-r2`

Generated 2026-12-28 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:e3a6e129c45ff6c8dcb8c7b66744bac2c37db6db66ab220d1d764a0e3286c903` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:6dd346b223935e0c050df7ef8207c15de88e58f9600539b86322c91f192eb952` [`TARGET_DIGEST.txt`].
- **Upstream:** Woodpecker v3.21.0 built from source at `v3.21.0` of https://github.com/woodpecker-ci/woodpecker — upstream notes: https://github.com/woodpecker-ci/woodpecker/releases/tag/v3.21.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `woodpecker`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.21.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (v3.21.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.58.0`: not raised, upstream already pins `v0.59.0` (shipped: `v0.60.0`)
  - `golang.org/x/net` raised from upstream's `v0.63.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.85.0` (shipped: `v1.85.0`)
  - `golang.org/x/image` at least `v0.45.0`: not raised, upstream already pins `v0.48.0` (shipped: `v0.48.0`)
  - `golang.org/x/mod` at least `v0.40.0`: not raised, upstream already pins `v0.42.0` (shipped: `v0.42.0`)
- Woodpecker v3.21.0 is unchanged from the release this supersedes (v3.21.0-CE-ubuntu24.04-r1); this release rebuilds it with Go 1.27.5 (was 1.27.4), libc6 2.39-0ubuntu8.14 (was 2.39-0ubuntu8.12; CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024), and golang.org/x/net v0.64.0 (was v0.63.0; GO-2026-7051, GO-2026-7052; golang.org/x/crypto moves from v0.59.0 to v0.60.0). Settings, ports and data volumes are those of v3.21.0-CE-ubuntu24.04-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-28)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `woodpecker` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:6dd346b223935e0c050df7ef8207c15de88e58f9600539b86322c91f192eb952`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (3 authored, 2 kept in the suite; 1 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /healthz` (204), `GET /version` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it (`GET /api/info`) was answered with the same page the build's test container served for a made-up path, so it could not show the path exists (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **low** (ReadyStack package): VERIFY.md: L-A39: claims a signed VSA attestation that no record produced; the verify-attestation command at line 28 would find none. [`RSD-woodpecker-dd4f7e191a`] (carried from `v3.21.0-CE-ubuntu24.04-r1`, recorded there as `RSD-woodpecker-fbcaa1260a`)
- **low** (ReadyStack package): VERIFY.md: L-A39: claims a signed SLSA Verification Summary Attestation that no record produced (previous-round finding and carried defect RSD-woodpecker-dd4f7e191a still present). [`RSD-woodpecker-0145a6a8f0`]
- **low** (ReadyStack package): VERIFY.md: L-A39: instructs running `cosign verify-attestation --type https://slsa.dev/verification_summary/v1`, which finds no matching VSA attestation on this image. [`RSD-woodpecker-46a88c0856`]

## Defects fixed

- 20 problems found before release and fixed before it shipped (20 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/woodpecker:v3.21.0-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

