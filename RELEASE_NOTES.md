# SeaweedFS 4.56 — ReadyStack release `4.56-CE-ubuntu24.04-r4`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/seaweedfs:4.56-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:9890e7e17492c091bcaa34ffc1f655a147c06e9d6d539a561c09c545c332ab2f` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:fd88c83b1a46d4a43bdd8d539aa4604d947cfc69dccbd2c5a0e930d9b1625253` [`TARGET_DIGEST.txt`].
- **Upstream:** SeaweedFS 4.56 built from source at `4.56` of https://github.com/seaweedfs/seaweedfs — upstream notes: https://github.com/seaweedfs/seaweedfs/releases/tag/4.56 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `seaweedfs`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `4.56-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (4.56); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.86.0-dev.0.20261027044109-d619b5d02089` (shipped: `v1.86.0-dev.0.20261027044109-d619b5d02089`)
  - `golang.org/x/image` at least `v0.45.0`: not raised, upstream already pins `v0.46.0` (shipped: `v0.46.0`)
  - `golang.org/x/net` at least `v0.62.0`: not raised, upstream already pins `v0.62.0` (shipped: `v0.62.0`)
  - `github.com/klauspost/compress` at least `v1.18.7`: not raised, upstream already pins `v1.20.3` (shipped: `v1.20.3`)
  - `github.com/go-jose/go-jose/v4` at least `v4.1.6`: not raised, upstream already pins `v4.1.6` (shipped: `v4.1.6`)
  - `github.com/apache/thrift` at least `v0.25.0`: not raised, upstream already pins `v0.25.0` (shipped: `v0.25.0`)
- SeaweedFS 4.56 is unchanged from the release this supersedes (4.56-CE-ubuntu24.04-r3); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-136270). Settings, ports and data volumes are those of 4.56-CE-ubuntu24.04-r3: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `seaweedfs` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/seaweedfs:4.56-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:fd88c83b1a46d4a43bdd8d539aa4604d947cfc69dccbd2c5a0e930d9b1625253`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /status` (200), `GET /healthz` (200); the suite checks nothing else.

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-09).

## Defects fixed

- 13 problems found before release and fixed before it shipped (13 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/seaweedfs:4.56-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

