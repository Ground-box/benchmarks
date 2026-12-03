# Project CI comparisons

Last updated: 3 December 2026.

These comparisons run each project's own GitHub Actions workflow, at the same commit, on GitHub-hosted runners and Groundbox runners in the same Actions run. Times are job execution (`started_at` to `completed_at`) and exclude queue wait.

This page covers eight completed projects and will be updated as more comparisons finish.

## formray/earendel

[formray/earendel](https://github.com/formray/earendel) is a Rust host workspace. The measured job ran `cargo build --release --locked` and `cargo test --release --workspace --locked --no-run`. It did not run the test suite itself, and it did not package the Mac app.

| Condition | Groundbox | GitHub | Speedup |
| --- | --- | --- | --- |
| Mac, cold average (`groundbox-macos` vs `macos-latest`) | 3m 38s | 24m 42s | 6.80× |

The average is from two independent cold runs: 3m 40s and 3m 36s on Groundbox, 26m 42s and 22m 42s on GitHub. The second run used a new rust-cache key, so it was not a warm-cache sample.

Runs: [46987884731](https://github.com/Ground-box/benchmarks/actions/runs/46987884731), [46992830914](https://github.com/Ground-box/benchmarks/actions/runs/46992830914).

## pch/rawmakase

[pch/rawmakase](https://github.com/pch/rawmakase) is a Rust project. The measured jobs ran a full build and 2,506 tests on Mac and Linux.

| Condition | Groundbox | GitHub | Speedup |
| --- | --- | --- | --- |
| Mac, cold (`groundbox-macos` vs `macos-15`) | 8m 56s | 45m 29s | 5.09× |
| Mac, warm (`groundbox-macos` vs `macos-15`) | 6m 38s | 30m 44s | 4.63× |
| Linux, cold (`groundbox-4vcpu` vs `ubuntu-latest`) | 12m 02s | 29m 40s | 2.47× |
| Linux, warm (`groundbox-4vcpu` vs `ubuntu-latest`) | 9m 02s | not comparable | n/a |

The GitHub Ubuntu warm run hit 1 flaky test, so there is no comparable GitHub warm time for Linux. The Groundbox warm Linux time is still reported.

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/46987478527), [warm](https://github.com/Ground-box/benchmarks/actions/runs/46994778138).

## FrigadeHQ/yogurt

[FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt) is a TypeScript project. The measured jobs ran a 4-shard Playwright suite on Mac and the `other` job on Linux.

| Condition | Groundbox | GitHub | Speedup |
| --- | --- | --- | --- |
| Mac, per shard (`groundbox-macos` vs `macos-26`) | 3m 42s to 7m 07s | 16m 45s to 25m 17s | 2.7× to 5.2× |
| Linux `other`, cold (`groundbox-4vcpu` vs `ubuntu-latest`) | 5m 31s | 7m 11s | 1.30× |
| Linux `other`, warm (`groundbox-4vcpu` vs `ubuntu-latest`) | 6m 09s | 6m 46s | 1.10× |

On Mac, Groundbox ran 6 Playwright workers per shard and GitHub ran 1. A few e2e specs failed on Groundbox. Treat the Mac speedup as a throughput comparison under those worker counts, not as an identical-config result.

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/46993209253), [warm](https://github.com/Ground-box/benchmarks/actions/runs/47000725567).

## compozy/compozy

[compozy/compozy](https://github.com/compozy/compozy) is a Go project. The measured jobs are `go-test` shard 2/8 on Linux and `go-peer-darwin` on macOS.

| Condition | Groundbox | GitHub | Speedup |
| --- | --- | --- | --- |
| Linux `go-test` shard 2/8, cold (`groundbox-4vcpu`) | 22m 04s | 30m 58s | 1.40× |
| Linux `go-test` shard 2/8, warm (`groundbox-4vcpu`) | 10m 04s | 18m 22s | 1.82× |
| Linux `go-test` shard 2/8, cold (`groundbox-8vcpu`) | 15m 43s | 30m 58s | 1.97× |
| Linux `go-test` shard 2/8, warm (`groundbox-8vcpu`) | 9m 56s | 18m 22s | 1.85× |
| Mac `go-peer-darwin`, cold (`groundbox-macos` vs `macos-latest`) | 1m 06s | 3m 59s | 3.62× |

Linux speedups are against the same GitHub job times (30m 58s cold, 18m 22s warm).

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/46989164978), [warm](https://github.com/Ground-box/benchmarks/actions/runs/46995265054).

## sonorahq/sonora

[sonorahq/sonora](https://github.com/sonorahq/sonora) is a Rust workspace. Pinned commit: [`186a4dc2`](https://github.com/sonorahq/sonora/commit/186a4dc2). Branch in this repository: `bench/sonora`.

| Condition | Groundbox | GitHub | Speedup | Approx. cost |
| --- | --- | --- | --- | --- |
| Mac, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 6m 40s | 17m 34s | 2.63× | ~$0.17 vs ~$1.12 |
| Mac, warm (`groundbox-macos-6vcpu` vs `macos-15`) | 1m 52s | 8m 01s | 4.29× | ~$0.05 vs ~$0.56 |
| Linux, cold (`groundbox-4vcpu` vs `ubuntu-22.04`) | 6m 47s | 14m 29s | 2.14× |  |
| Linux, warm (`groundbox-4vcpu` vs `ubuntu-22.04`) | 1m 11s | 2m 46s | 2.34× |  |

A third run was needed because `rust-cache` hashed the installed toolchain list. The headline warm times use only jobs that restored cache.

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/47032469340), [warm run 2](https://github.com/Ground-box/benchmarks/actions/runs/47035260382), [warm run 3](https://github.com/Ground-box/benchmarks/actions/runs/47037442078).

## ModernRelay/omnigraph

[ModernRelay/omnigraph](https://github.com/ModernRelay/omnigraph) is a Rust release archive build. Pinned commit: [`95c83e81`](https://github.com/ModernRelay/omnigraph/commit/95c83e81). Branch in this repository: `bench/omnigraph`.

| Condition | Groundbox | GitHub | Speedup | Approx. cost |
| --- | --- | --- | --- | --- |
| Mac, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 16m 31s | 73m 54s | 4.47× | ~$0.41 vs ~$4.59 |
| Mac, run 2 (`groundbox-macos-6vcpu` vs `macos-15`) | 16m 38s | 80m 56s | 4.87× | ~$0.42 vs ~$5.02 |
| Linux, cold (`groundbox-4vcpu` vs `ubuntu-24.04`) | 27m 33s | 58m 00s | 2.11× |  |
| Linux, warm (`groundbox-4vcpu` vs `ubuntu-24.04`) | 23m 15s | 34m 31s | 1.48× |  |

On run 2, Groundbox macOS missed cache (a second cold sample) and GitHub's reported cache hit ran slower than cold. Linux is the clean warm comparison.

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/47040516267), [warm](https://github.com/Ground-box/benchmarks/actions/runs/47050576687).

## Pinvou/pinvou-agent

[Pinvou/pinvou-agent](https://github.com/Pinvou/pinvou-agent) is a Rust PR check. Pinned commit: [`e4c8f39b`](https://github.com/Pinvou/pinvou-agent/commit/e4c8f39b). Branch in this repository: `bench/pinvou-agent`.

| Condition | Groundbox | GitHub | Speedup | Approx. cost |
| --- | --- | --- | --- | --- |
| Mac, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 10m 17s | 32m 48s | 3.19× | ~$0.26 vs ~$2.05 |
| Mac, warm (`groundbox-macos-6vcpu` vs `macos-15`) | 4m 32s | 17m 34s | 3.88× | ~$0.11 vs ~$1.12 |
| Linux, cold (`groundbox-4vcpu` vs `ubuntu-22.04`) | 9m 32s | 20m 01s | 2.10× |  |
| Linux, warm (`groundbox-4vcpu` vs `ubuntu-22.04`) | 5m 52s | 12m 40s | 2.16× |  |
| Linux, cold (`groundbox-8vcpu` vs `ubuntu-22.04`) | 12m 33s | 20m 01s |  |  |
| Linux, warm (`groundbox-8vcpu` vs `ubuntu-22.04`) | 5m 29s | 12m 40s | 2.31× |  |

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/47032574840), [warm](https://github.com/Ground-box/benchmarks/actions/runs/47037336341).

## IPedrax/BIMCraft

[IPedrax/BIMCraft](https://github.com/IPedrax/BIMCraft) is a Rust workspace job covering clippy, wasm, and tests. Pinned commit: [`f902289c`](https://github.com/IPedrax/BIMCraft/commit/f902289c). Branch in this repository: `bench/bimcraft`.

| Condition | Groundbox | GitHub | Speedup | Approx. cost |
| --- | --- | --- | --- | --- |
| Mac, cold (`groundbox-macos` 12 vCPU / 12 GB vs `macos-15` 3 vCPU / 7 GB) | 13m 23s | 75m 10s | 5.62× | ~$0.67 vs ~$4.71 |
| Mac, run 2 (`groundbox-macos` vs `macos-15`) | 13m 09s | 68m 55s | 5.24× | ~$0.66 vs ~$4.28 |
| Linux, full-debug `cargo test --workspace` | failed, disk full | 90m 17s cold / 101m 49s warm (`ubuntu-22.04`) | n/a |  |

On run 2, Groundbox macOS missed cache (local per-machine cache), so both Groundbox Mac times are cold, while GitHub restored cache. Groundbox used 0 swap on 12 GB; GitHub used 109-128 MB of swap on 7 GB.

All four Groundbox Linux jobs failed with `No space left on device` on the ~59 GB Linux VM during full-debug `cargo test --workspace`. GitHub's ~146 GB `ubuntu-22.04` runner finished those jobs.

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/47039629356), [warm](https://github.com/Ground-box/benchmarks/actions/runs/47050872457).

## Methodology

Every benchmark runs the exact same commit and workflow side by side on GitHub-hosted runners and Groundbox runners in the same Actions run.

Times reported are actual job execution time (`started_at` to `completed_at`), excluding queue wait.

These are paired runs of each project's own CI, not the ten-project median series in the [README](../README.md). Sample sizes are small: typically one cold run and one warm run. Some projects have a second cold sample or an extra run when a cache key missed.

Mac comparisons use either `groundbox-macos-6vcpu` (6 vCPU / 7 GB) or `groundbox-macos` (12 vCPU / 12 GB) against GitHub-hosted macOS runners, which often have fewer vCPUs and less memory (for example, 3 vCPUs / 7 GB). Linux comparisons use `groundbox-4vcpu` or `groundbox-8vcpu` against GitHub's `ubuntu-22.04`, `ubuntu-24.04`, or `ubuntu-latest`.

Runner pricing from [groundbox.dev](https://groundbox.dev), billed by the second:

| Runner | Size | Price |
| --- | --- | --- |
| `groundbox-macos-6vcpu` | 6 vCPU / 7 GB | $0.025/min |
| `groundbox-macos` | 12 vCPU / 12 GB | $0.05/min |
| `groundbox-4vcpu` | 4 vCPU | $0.008/min |
| `groundbox-8vcpu` | 8 vCPU | $0.016/min |
