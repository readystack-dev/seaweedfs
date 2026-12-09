# Provenance — SeaweedFS (`4.56-CE-ubuntu24.04-r4`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/seaweedfs/seaweedfs
- Revision built: `4.56` (commit `604d3910123912cf3e0e4208b0bd38f117373fa7`)
- Source tree: `986897377b9cb0b629159d669c949f65e592fb6b0d1dc73fe7cda71c92b4cc1f` over 5177 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796793878` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/seaweedfs:4.56-CE-ubuntu24.04-r4` — index digest `sha256:9890e7e17492c091bcaa34ffc1f655a147c06e9d6d539a561c09c545c332ab2f` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:fd88c83b1a46d4a43bdd8d539aa4604d947cfc69dccbd2c5a0e930d9b1625253` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/seaweedfs:4.56-CE-ubuntu24.04-r4`

## Pinned inputs, and why

- 36 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 10, pins in the kit's dockerfiles 12, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-seaweedfs-4.56-CE-ubuntu24.04-r4.trail.json`, published beside this archive and signed with the release key (`ReadyStack-seaweedfs-4.56-CE-ubuntu24.04-r4.trail.json.sigstore`), and readable at https://readystack.dev/products/seaweedfs/trail/4.56-CE-ubuntu24.04-r4.

