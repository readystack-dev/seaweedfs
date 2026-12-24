# Provenance — SeaweedFS (`4.56-CE-ubuntu24.04-r6`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/seaweedfs/seaweedfs
- Revision built: `4.56` (commit `604d3910123912cf3e0e4208b0bd38f117373fa7`)
- Source tree: `986897377b9cb0b629159d669c949f65e592fb6b0d1dc73fe7cda71c92b4cc1f` over 5177 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798104190` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/seaweedfs:4.56-CE-ubuntu24.04-r6` — index digest `sha256:44b1cea0751c82366d6966746db3a3792106b13e715261666e2c8fca3fd28055` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:e921a8893c371074373ab3a387b3171667c2deced55d020dc2e1a483fc5d05d2` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/seaweedfs:4.56-CE-ubuntu24.04-r6`

## Pinned inputs, and why

- 37 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 11, pins in the kit's dockerfiles 12, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-seaweedfs-4.56-CE-ubuntu24.04-r6.trail.json`, published beside this archive and signed with the release key (`ReadyStack-seaweedfs-4.56-CE-ubuntu24.04-r6.trail.json.sigstore`), and readable at https://readystack.dev/products/seaweedfs/trail/4.56-CE-ubuntu24.04-r6.

