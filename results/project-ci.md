# Project CI comparisons

Last updated: 3 December 2026.

These comparisons run each project's own GitHub Actions workflow, at the same commit, on GitHub-hosted runners and Groundbox runners in the same Actions run. Times are job execution (`started_at` to `completed_at`) and exclude queue wait.

This page covers twelve completed projects and will be updated as more comparisons finish.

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

These numbers were re-measured after Groundbox engineering raised the Linux disk size to 99 GB and fixed the Mac warm cache. The earlier results are kept below.

| Condition | Groundbox | GitHub | Speedup |
| --- | --- | --- | --- |
| Mac, cold (`groundbox-macos` 12 vCPU / 12 GB vs `macos-15` 3 vCPU / 7 GB) | 13m 12s | 75m 10s | 5.69× |
| Mac, warm | 11m 53s | 68m 55s | 5.80× |
| Linux, cold (`groundbox-4vcpu` vs `ubuntu-22.04`) | 46m 45s | 90m 17s | 1.93× |
| Linux, warm (`groundbox-4vcpu`, full cache hit) | 52m 07s | 101m 49s | 1.95× |
| Linux, cold (`groundbox-8vcpu` vs `ubuntu-22.04`) | 32m 30s | 90m 17s | 2.78× |
| Linux, warm (`groundbox-8vcpu`) | job did not complete | 101m 49s | n/a |

The Groundbox jobs ran in the runs below, which contain no GitHub jobs. The GitHub times come from the earlier runs of the same workflow at the same commit: cold [47039629356](https://github.com/Ground-box/benchmarks/actions/runs/47039629356) and warm [47050872457](https://github.com/Ground-box/benchmarks/actions/runs/47050872457).

On the warm Mac run, the Groundbox cache restored 895 MB in about 4.5 s. The Groundbox Mac job ended as failed because 1 UI test failed (`a_pdf_can_be_an_archive_with_cut_marks_and_the_dialog_says_so`, 2,189 of 2,190 passed); the full job ran, and the time above is the whole job. The `groundbox-8vcpu` warm job ended as failed after 14m 01s ([job 144371941347](https://github.com/Ground-box/benchmarks/actions/runs/47139803291/job/144371941347)), so it has no comparable time.

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/47130305295), [warm](https://github.com/Ground-box/benchmarks/actions/runs/47139803291).

Earlier results, before the fixes: Mac cold 13m 23s vs 75m 10s (5.62×) and a second run of 13m 09s vs 68m 55s (5.24×), where the Groundbox cache missed. All four Groundbox Linux jobs failed with `No space left on device` on a ~59 GB VM during full-debug `cargo test --workspace`, while GitHub's ~146 GB `ubuntu-22.04` runner finished in 90m 17s cold and 101m 49s warm. Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/47039629356), [warm](https://github.com/Ground-box/benchmarks/actions/runs/47050872457).

## ideaplexa/voicetypr

[ideaplexa/voicetypr](https://github.com/ideaplexa/voicetypr) is a Mac-only Swift and Rust project. Pinned commit: [`f86e571d`](https://github.com/ideaplexa/voicetypr/commit/f86e571d). Branch in this repository: `bench/voicetypr`.

| Condition | Groundbox | GitHub | Speedup | Approx. cost |
| --- | --- | --- | --- | --- |
| Mac, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 12m 31s | 56m 21s | 4.50× | ~$0.31 vs ~$3.53 |
| Mac, warm (`groundbox-macos-6vcpu` vs `macos-15`) | 5m 51s | 22m 08s | 3.78× | ~$0.15 vs ~$1.43 |

The cold run found no cache. The warm run restored the cache on Groundbox.

Runs: [cold](https://github.com/Ground-box/benchmarks/actions/runs/47148138152), [warm](https://github.com/Ground-box/benchmarks/actions/runs/47160051899).

## Open-Less/openless

[Open-Less/openless](https://github.com/Open-Less/openless) is a project with Mac and Linux jobs. Pinned commit: [`6a3df7ce`](https://github.com/Open-Less/openless/commit/6a3df7ce). Branch in this repository: `bench/openless`.

| Condition | Groundbox | GitHub | Speedup | Approx. cost |
| --- | --- | --- | --- | --- |
| Mac, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 3m 58s | 14m 18s | 3.61× | ~$0.10 vs ~$0.93 |
| Mac, warm (`groundbox-macos-6vcpu` vs `macos-15`) | 2m 11s | 5m 49s | 2.66× | ~$0.055 vs ~$0.37 |
| Linux, cold (`groundbox-4vcpu` vs `ubuntu-24.04`) | 6m 30s | 10m 53s | 1.67× |  |
| Linux, warm (`groundbox-4vcpu` vs `ubuntu-24.04`) | 5m 05s | 7m 39s | 1.50× |  |

The cold numbers come from two runs. In the first run the GitHub `macos-15` job was cancelled after about 15 minutes (GitHub macOS arm64 capacity limit) and the GitHub Linux job failed after 2m 59s, so the GitHub cold times come from the second run. The Groundbox cold times come from the first run, because the second run's Groundbox jobs already had cache.

Runs: cold Groundbox [47134718444](https://github.com/Ground-box/benchmarks/actions/runs/47134718444), cold GitHub [47138954469](https://github.com/Ground-box/benchmarks/actions/runs/47138954469), warm [47144473064](https://github.com/Ground-box/benchmarks/actions/runs/47144473064).

## zeronsh/zeron

[zeronsh/zeron](https://github.com/zeronsh/zeron) has a native Mac job, an iOS job (xcodebuild and an iPhone simulator), and a Linux core job. Pinned commit: [`e0405d4f`](https://github.com/zeronsh/zeron/commit/e0405d4f). Branch in this repository: `bench/zeron`.

| Condition | Groundbox | GitHub | Speedup | Approx. cost |
| --- | --- | --- | --- | --- |
| Mac native, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 3m 19s | 19m 42s | 5.94× | ~$0.08 vs ~$1.24 |
| Mac native, warm | 1m 38s | 3m 37s | 2.21× | ~$0.04 vs ~$0.25 |
| Mac iOS, cold | 4m 14s | 20m 24s | 4.82× | ~$0.11 vs ~$1.30 |
| Mac iOS, warm | 2m 25s | 8m 39s | 3.58× | ~$0.06 vs ~$0.56 |
| Linux core, cold (`groundbox-4vcpu` vs `ubuntu-24.04`) | 9m 21s | 15m 20s | 1.64× |  |
| Linux core, warm (`groundbox-4vcpu` vs `ubuntu-24.04`) | 5m 33s | 11m 22s | 2.05× |  |

Test results: on native, Groundbox macOS 26 passed 164 of 164 tests, and GitHub `macos-15` failed 1 test (`zeron-text::coretext break_opportunities_match_cf_tokenizer`) in both the cold and warm runs. On Linux core cold, 1 timing test failed out of 3,142 on Groundbox (`zeron-sync socket::reliability_tests::healthy_idle_traffic_does_not_increase`); GitHub passed. On Linux core warm, all 3,142 tests passed on Groundbox.

The first cold run's Groundbox Linux job failed after 9 s, because Groundbox's Ubuntu 24.04 image needed `/etc/apt/sources.list.d/ubuntu.sources` created. After that was fixed, the Linux core cold times come from a rerun.

Runs: cold Mac [47167411796](https://github.com/Ground-box/benchmarks/actions/runs/47167411796), cold Linux core [47169489228](https://github.com/Ground-box/benchmarks/actions/runs/47169489228), warm (all three jobs) [47171609072](https://github.com/Ground-box/benchmarks/actions/runs/47171609072).

## agent-of-empires/agent-of-empires

[agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) is a Rust project with Mac and Linux jobs. Pinned commit: [`76b2443e`](https://github.com/agent-of-empires/agent-of-empires/commit/76b2443e). Branch in this repository: `bench/agent-of-empires`.

| Condition | Groundbox | GitHub | Speedup | Approx. cost |
| --- | --- | --- | --- | --- |
| Mac, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 12m 38s | 71m 26s | 5.65× | ~$0.32 vs ~$4.46 |
| Mac, earlier cold pair | 11m 33s | 40m 52s | 3.54× |  |
| Mac, warm (`groundbox-macos-6vcpu` vs `macos-15`) | 11m 50s | 43m 54s | 3.71× | ~$0.30 vs ~$2.73 |
| Linux, cold (`groundbox-4vcpu` vs `ubuntu-24.04`) | 6m 44s | 11m 05s | 1.65× |  |
| Linux, warm (`groundbox-4vcpu` vs `ubuntu-24.04`) | 6m 26s | 9m 05s | 1.41× |  |

1 of 7,655 Mac tests (`plugin::fetch::tests::staging_volume_secondary_branch_preserves_trusted_user_git_configuration`) failed on Groundbox macOS 26 in each Groundbox Mac run (after 176 s, 181 s and 193 s in the earlier cold pair, the cold run and the warm run). It passed in about 30 s on GitHub `macos-15` in the cold run. All other steps ran, so the work done was the same, and the Groundbox Mac jobs ended as failed.

Runs: Mac cold [47147864368](https://github.com/Ground-box/benchmarks/actions/runs/47147864368), Mac earlier cold pair [47134638866](https://github.com/Ground-box/benchmarks/actions/runs/47134638866), Mac warm [47164458172](https://github.com/Ground-box/benchmarks/actions/runs/47164458172), Linux cold [47147864368](https://github.com/Ground-box/benchmarks/actions/runs/47147864368), Linux warm [47162059394](https://github.com/Ground-box/benchmarks/actions/runs/47162059394).

## Methodology

Every benchmark runs the exact same commit and workflow side by side on GitHub-hosted runners and Groundbox runners in the same Actions run.

Times reported are actual job execution time (`started_at` to `completed_at`), excluding queue wait.

These are paired runs of each project's own CI, not the ten-project median series in the [README](../README.md). Sample sizes are small: typically one cold run and one warm run. Some projects have a second cold sample or an extra run when a cache key missed.

Mac comparisons use either `groundbox-macos-6vcpu` (6 vCPU / 7 GB) or `groundbox-macos` (12 vCPU / 12 GB) against GitHub-hosted macOS runners, which often have fewer vCPUs and less memory (for example, 3 vCPUs / 7 GB). Linux comparisons use `groundbox-4vcpu` or `groundbox-8vcpu` against GitHub's `ubuntu-22.04`, `ubuntu-24.04`, or `ubuntu-latest`; the label used is named in each row.

Each time is for one job. A run's overall status on the Actions page can show failed or cancelled when any job in it failed or was cancelled, even if the jobs compared here finished; the notes under each project say where a compared job itself failed.

Approximate costs: Groundbox figures are job time at the per-second rate below. GitHub macOS figures are computed at $0.062 per minute, with each job rounded up to a whole minute.

Runner pricing from [groundbox.dev](https://groundbox.dev), billed by the second:

| Runner | Size | Price |
| --- | --- | --- |
| `groundbox-macos-6vcpu` | 6 vCPU / 7 GB | $0.025/min |
| `groundbox-macos` | 12 vCPU / 12 GB | $0.05/min |
| `groundbox-4vcpu` | 4 vCPU | $0.008/min |
| `groundbox-8vcpu` | 8 vCPU | $0.016/min |
