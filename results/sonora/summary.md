# sonora CI: GitHub-hosted runners vs Groundbox runners

Project: [sonorahq/sonora](https://github.com/sonorahq/sonora) at [`186a4dc2a47efeeb262bbc17bcbeab8e2cd17263`](https://github.com/sonorahq/sonora/commit/186a4dc2a47efeeb262bbc17bcbeab8e2cd17263), workflow `.github/workflows/bench-sonora.yml` on branch `bench/sonora`. Same steps on each runner; only `runs-on` differs. Zero secrets.

- `linux` (`github-ubuntu-22.04`, `groundbox-4vcpu`): sonora's `ci.yml` `check` job, `tests` task: apt deps, pinned toolchain (rust-toolchain.toml), rust-cache, cargo-nextest, `cargo nextest run --workspace --locked` with upstream's `--config` overrides (625 tests run, 20 skipped). Apt packages installed with `apt-get` on both runners instead of cache-apt-pkgs-action.
- `macos` (`github-macos-15`, `groundbox-macos-6vcpu`): `ci.yml` `macos` job (clippy on aarch64-apple-darwin) plus the `build` job's release build for aarch64-apple-darwin (no LTO, codegen-units overrides). Upstream's build job uses sccache on the GHA cache; rust-cache is used instead on both runners.
- Windows and the Arch/Nix/Flatpak jobs not included.

## Protocol

3 runs on one branch: run 1 cold (push), runs 2 and 3 warm (workflow_dispatch). rust-cache's key includes a hash of the installed Rust toolchain list, and that list changed between runs 1 and 2 (rustc 1.100.1 appeared next to 1.100.0 on the runner, and the hosted images differ run to run), so **some jobs missed the cache on a warm run**. Cache restore status is recorded per job below. The headline warm number for each runner is the job from a run where its cache was restored (a true warm run). Every run is kept in the raw data.

## Runners as seen in the jobs

| Runner | CPU | vCPU | Memory | OS / toolchain |
|---|---|---|---|---|
| ubuntu-22.04 | Intel Xeon Platinum 8573C / AMD EPYC 7763 | 4 | 16.4 GB | Ubuntu 22.04.5, kernel 6.8.0-azure, rustc 1.100.0 |
| groundbox-4vcpu | AMD EPYC | 4 | 16.4 GB | Ubuntu 24.04.5, kernel 6.18.63, rustc 1.100.0 |
| macos-15 | Apple M1 (Virtual) | 3 | 7.5 GB | macOS 15.8.2, Xcode 16.4, rustc 1.100.0 |
| groundbox-macos-6vcpu | Apple M6 (Virtual) | 6 | 7.5 GB | macOS 26.6.2, Xcode 27.2, rustc 1.100.0 |

Linux runners have the same vCPU and memory. macOS: Groundbox has 2x the cores at the same memory, on a newer OS/Xcode.

## Every job (execution time = started_at to completed_at; queue wait separate)

| Run | Job | Exec | Queue | Rust cache | Conclusion |
|---|---|---|---|---|---|
| 1 (cold) [47032469340](https://github.com/Ground-box/benchmarks/actions/runs/47032469340) | github-ubuntu-22.04 | 14m 29s (869s) | 2s | miss | success |
| 1 (cold) [47032469340](https://github.com/Ground-box/benchmarks/actions/runs/47032469340) | groundbox-4vcpu | 6m 47s (407s) | 5s | miss | success |
| 1 (cold) [47032469340](https://github.com/Ground-box/benchmarks/actions/runs/47032469340) | github-macos-15 | 17m 34s (1054s) | 2s | miss | success |
| 1 (cold) [47032469340](https://github.com/Ground-box/benchmarks/actions/runs/47032469340) | groundbox-macos-6vcpu | 6m 40s (400s) | 20s | miss | success |
| 2 (warm) [47035260382](https://github.com/Ground-box/benchmarks/actions/runs/47035260382) | github-ubuntu-22.04 | 15m 30s (930s) | 2s | miss | success |
| 2 (warm) [47035260382](https://github.com/Ground-box/benchmarks/actions/runs/47035260382) | groundbox-4vcpu | 1m 11s (71s) | 4s | hit | success |
| 2 (warm) [47035260382](https://github.com/Ground-box/benchmarks/actions/runs/47035260382) | github-macos-15 | 8m 01s (481s) | 4s | hit | success |
| 2 (warm) [47035260382](https://github.com/Ground-box/benchmarks/actions/runs/47035260382) | groundbox-macos-6vcpu | 4m 18s (258s) | 20s | miss | success |
| 3 (warm) [47037442078](https://github.com/Ground-box/benchmarks/actions/runs/47037442078) | github-ubuntu-22.04 | 2m 46s (166s) | 2s | hit | success |
| 3 (warm) [47037442078](https://github.com/Ground-box/benchmarks/actions/runs/47037442078) | groundbox-4vcpu | 1m 11s (71s) | 1s | hit | success |
| 3 (warm) [47037442078](https://github.com/Ground-box/benchmarks/actions/runs/47037442078) | github-macos-15 | 24m 17s (1457s) | 2s | miss | success |
| 3 (warm) [47037442078](https://github.com/Ground-box/benchmarks/actions/runs/47037442078) | groundbox-macos-6vcpu | 1m 52s (112s) | 19s | hit | success |

## Headline (execution time only)

Warm = the run where that runner's cache was restored (run 3 for ubuntu, groundbox-4vcpu, groundbox-macos-6vcpu; run 2 for github-macos-15).

| Job | GitHub cold | Groundbox cold | Cold speedup | GitHub warm | Groundbox warm | Warm speedup |
|---|---|---|---|---|---|---|
| linux (4vcpu vs ubuntu-22.04) | 14m 29s | 6m 47s | **2.14x** | 2m 46s | 1m 11s | **2.34x** |
| macos (6vcpu vs macos-15) | 17m 34s | 6m 40s | **2.63x** | 8m 01s | 1m 52s | **4.29x** |

## Estimated cost per run

Groundbox: per second at list price (`groundbox-macos-6vcpu` $0.025/min, `groundbox-4vcpu` $0.007/min). GitHub: per started minute, macOS $0.062/min (Groundbox's published comparison), Linux at $0.006/min (private-repo 2-vCPU list price; the runner here has 4 vCPU and is free in public repos, so this is a floor). Estimates, not billing data.

| Job | Cold GitHub | Cold Groundbox | Warm GitHub | Warm Groundbox |
|---|---|---|---|---|
| linux | $0.090 | $0.047 | $0.018 | $0.008 |
| macos | $1.116 | $0.167 | $0.558 | $0.047 |

## Notes
- Groundbox queue on macOS was ~20s (VM claim); GitHub's was 2-4s. Not included in execution time.
- The GitHub macOS job in run 3 missed its cache and took 24m 17s (clippy 9m 50s, build 13m 07s); it is kept in the raw data but not used as the warm number.
- Groundbox Linux restored a setup layer plus the rust-cache on warm runs (71s both times), including the nextest run (~55s vs 115s on GitHub warm).
