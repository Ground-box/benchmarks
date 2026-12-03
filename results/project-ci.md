# Project CI comparisons

Last updated: 2 December 2026.

These comparisons run each project's own GitHub Actions workflow, at the same commit, on GitHub-hosted runners and Groundbox runners in the same Actions run. Times are job execution (`started_at` to `completed_at`) and exclude queue wait.

This page starts with four completed projects and will be updated as more comparisons finish.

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

## Methodology

Every benchmark runs the exact same commit and workflow side by side on GitHub-hosted runners and Groundbox runners in the same Actions run.

Times reported are actual job execution time (`started_at` to `completed_at`), excluding queue wait.

These are paired runs of each project's own CI, not the ten-project median series in the [README](../README.md). Sample sizes are small: typically one cold run and one warm run, or two cold runs for earendel.

Mac comparisons in this table use `groundbox-macos` (12 vCPU / 12 GB) against GitHub-hosted macOS runners, which have fewer vCPUs and less memory (for example, 3 vCPUs / 7 GB on `macos-latest` in the earendel jobs). Linux comparisons use `groundbox-4vcpu` or `groundbox-8vcpu` against GitHub's `ubuntu-latest` (2 vCPUs).

Runner pricing from [groundbox.dev](https://groundbox.dev), billed by the second:

| Runner | Size | Price |
| --- | --- | --- |
| `groundbox-macos-6vcpu` | 6 vCPU / 7 GB | $0.025/min |
| `groundbox-macos` | 12 vCPU / 12 GB | $0.05/min |
| `groundbox-4vcpu` | 4 vCPU | $0.008/min |
| `groundbox-8vcpu` | 8 vCPU | $0.016/min |
