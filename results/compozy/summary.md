# compozy CI: GitHub-hosted runners vs Groundbox runners

## What was run

Project: [compozy/compozy](https://github.com/compozy/compozy) at commit [`c9908231640c6ba2e3e07db599ca683ce7c4d70f`](https://github.com/compozy/compozy/commit/c9908231640c6ba2e3e07db599ca683ce7c4d70f), run by `.github/workflows/bench-compozy.yml` in this repo on branch `bench/compozy`. The same steps run on each runner; only `runs-on` differs.

- `go-race-shard` (`github-ubuntu-latest`, `groundbox-4vcpu`, `groundbox-8vcpu`): the steps of compozy's `ci.yml` `go-test` job, **shard 2/8** (`shard_index` 1), the slowest shard on recent main pushes (~40 min on `ubuntu-latest`). Steps: `setup-go` (+gotestsum), ACP mock fixture driver build, `setup-bun`, zsh install, `make test`, `report-flakes`.
- `go-peer-darwin` (`github-macos-latest`, `groundbox-macos`): the steps of compozy's `go-peer-darwin` job (`gotestsum` for `TestPeerInfoFromUnixConnIdentifiesLocalPeer`).

Left out: the `changes` path gate, Turborepo remote-cache env (`TURBO_TEAM` / `TURBO_REMOTE_CACHE_SIGNATURE_KEY`; unused by these jobs), and the gotestsum timing artifact upload. No secrets are used.

## Protocol

2 successful runs on `bench/compozy`.

- Run 1 is the cold run (commit message contains `[cold]`): `SAVE_CACHE=true`, so each job saved its Go build cache the way a compozy main push would. Groundbox 4vcpu logged `setup layer: none yet for this repo and branch`.
- Run 2 is a single warm repeat on the same branch: caches are restore-only. The GitHub and Groundbox Linux jobs restored the Go build cache from run 1. Groundbox 4vcpu also restored a setup layer.

A first push ([46987556363](https://github.com/Ground-box/benchmarks/actions/runs/46987556363)) was cancelled after the Groundbox zsh step failed (`ubuntu.sources` is present on GitHub's image but not Groundbox's). That run is not counted. The workflow was fixed to fall back to default apt sources on Groundbox; GitHub still uses the original `ubuntu.sources` path.

These are n=1 cold and n=1 warm. Small samples.

## Runners as seen in the jobs

| Runner | CPU | vCPU | Memory | OS | Notes |
|---|---|---|---|---|---|
| ubuntu-latest (cold) | AMD EPYC 9V74 | 4 | 16.4 GB | Ubuntu 26.04.1 LTS | Azure, kernel 7.0.0-1020-azure |
| ubuntu-latest (warm) | Intel Xeon 6975P-C | 4 | 16.1 GB | Ubuntu 26.04.1 LTS | AWS, kernel 7.0.0-1018-aws |
| groundbox-4vcpu | AMD EPYC | 4 | 16.4 GB | Ubuntu 24.04.5 LTS | kernel 6.18.63 |
| groundbox-8vcpu | AMD EPYC | 8 | 32.9 GB | Ubuntu 24.04.5 LTS | kernel 6.18.63; **not the same size** as GitHub |
| macos-latest (cold) | Apple M1 (Virtual) | 3 | 7.5 GB | macOS 26.7.2 | |
| macos-latest (warm) | Apple M2 Pro (Virtual) | 5 | 14 GB | macOS 26.7.2 | **larger machine than cold** |
| groundbox-macos | Apple M6 (Virtual) | 12 | 12 GB | macOS 26.6.2 | **not the same size** as GitHub macOS |

The fair Linux pair is `ubuntu-latest` vs `groundbox-4vcpu` (both 4 vCPU / ~16 GB). `groundbox-8vcpu` and both macOS pairs are different sizes. GitHub also changed CPU model (and, on macOS, machine size) between the two runs. Groundbox Linux is Ubuntu 24.04; GitHub Linux is Ubuntu 26.04.

## Results

Job time is `started_at` to `completed_at` in the GitHub Actions API and does not include queue wait. Test time is the `make test` / `gotestsum` step only. Ratio = GitHub / Groundbox; above 1 means Groundbox was faster.

### Wall time (job duration / queue)

| Job | Cold (run 1) | Warm (run 2) |
|---|---|---|
| go-race-shard / github-ubuntu-latest | 30m 58s / 2s | 18m 22s / 2s |
| go-race-shard / groundbox-4vcpu | 22m 04s / 1s | 10m 04s / 0s |
| go-race-shard / groundbox-8vcpu | 15m 43s / 4s | 9m 56s / 5s |
| go-peer-darwin / github-macos-latest | 3m 59s / 16m 34s | 43s / 13m 55s |
| go-peer-darwin / groundbox-macos | 1m 06s / 19s | 56s / 2m 57s |

### Test step only (`make test` or the Darwin peer test)

| Job | Cold | Warm |
|---|---|---|
| go-race-shard / github-ubuntu-latest | 28m 33s | 16m 40s |
| go-race-shard / groundbox-4vcpu | 20m 29s | 9m 08s |
| go-race-shard / groundbox-8vcpu | 15m 10s | 8m 55s |
| go-peer-darwin / github-macos-latest | 1m 47s | 1s |
| go-peer-darwin / groundbox-macos | 20s | 17s |

### Speedup ratios

| Pair | Cold job | Warm job | Cold test | Warm test |
|---|---|---|---|---|
| github-ubuntu-latest vs groundbox-4vcpu (same size) | 1.4× | 1.82× | 1.39× | 1.82× |
| github-ubuntu-latest vs groundbox-8vcpu (8 vCPU vs 4) | 1.97× | 1.85× | 1.88× | 1.87× |
| github-macos-latest vs groundbox-macos (unequal size; see caveats) | 3.62× | 0.77× | 5.35× | 0.06× |

On the fair Linux pair, Groundbox 4vcpu was **1.40×** faster cold (22m 04s vs 30m 58s) and **1.82×** faster warm (10m 04s vs 18m 22s). The `make test` step tracks the same ratios (20m 29s vs 28m 33s cold; 9m 08s vs 16m 40s warm).

`groundbox-8vcpu` was **1.97×** faster cold and **1.85×** faster warm than GitHub, on a runner with twice the vCPUs and memory. The 8vcpu and 4vcpu warm test times were almost the same (8m 55s vs 9m 08s), so the extra cores did not help much once the Go build cache was warm.

The macOS job is a short single-test check, not a heavy suite. Cold, Groundbox finished in 1m 06s vs GitHub 3m 59s (**3.62×**), after GitHub waited **16m 34s** in queue. Warm, GitHub was faster (43s vs 56s, ratio 0.77), but that comparison is **not fair**: GitHub restored the Go build cache and landed on a larger M2 Pro (5 CPU / 14 GB); Groundbox restored modules only (the Go build cache lookup missed) and stayed on the same 12 CPU / 12 GB M6.

## Every run

Job time / wait, in seconds. All jobs on both counted runs concluded `success`.

| Run | Run URL | github-ubuntu-latest | groundbox-4vcpu | groundbox-8vcpu | github-macos-latest | groundbox-macos |
|---|---|---|---|---|---|---|
| 1 (cold) | [46989164978](https://github.com/Ground-box/benchmarks/actions/runs/46989164978) | 1858 / 2 | 1324 / 1 | 943 / 4 | 239 / 994 | 66 / 19 |
| 2 (warm) | [46995265054](https://github.com/Ground-box/benchmarks/actions/runs/46995265054) | 1102 / 2 | 604 / 0 | 596 / 5 | 43 / 835 | 56 / 177 |

Run 1 started 2026-12-02 2:51:43 PM PT. Run 2 started 2026-12-02 3:30:37 PM PT.

## Caveats

- **n=1 + n=1.** This is one cold run and one warm run, not a median of repeats.
- **zsh / apt sources.** Groundbox images do not ship `/etc/apt/sources.list.d/ubuntu.sources`, which compozy's ci.yml requires. The benchmark workflow falls back to default apt sources only on Groundbox. That first-attempt failure is why run 46987556363 was cancelled and is not in the table.
- **`groundbox-8vcpu` cold was not fully cold on the setup layer.** The cancelled first attempt had already written a Groundbox setup layer; the counted cold 8vcpu job restored it in 5.9s. The warm 8vcpu job then logged `setup layer: none yet` (that layer appears to have been consumed and not re-saved). The 4vcpu pair is the cleaner setup-layer story (none on cold, restore on warm).
- **Linux module cache was a miss on every Linux job.** compozy's `setup-go` only *saves* the module cache on Linux when `verify-modules` is on; this benchmark does not include that job. Warm Linux jobs still restored the **Go build cache**. macOS jobs do save and restore modules.
- **Groundbox macOS warm missed the Go build cache**, even though the cold job saved `macOS-ARM64-gobuild-1.27.3-go-peer-darwin-groundbox-macos-v2-46989164978`. The warm lookup reported no match for that prefix. GitHub macOS warm *did* restore its build cache, which is why its test step dropped from 107s to 1s while Groundbox stayed at 17s.
- **Hardware and OS are not identical.** GitHub Linux changed from EPYC 9V74 (Azure) to Xeon 6975P-C (AWS) between runs. GitHub macOS changed from M1 3 CPU / 7.5 GB to M2 Pro 5 CPU / 14 GB. Groundbox Linux is Ubuntu 24.04; GitHub Linux is Ubuntu 26.04. Groundbox macOS is macOS 26.6.2 / 12 CPU; GitHub is 26.7.2.
- **Queue times on GitHub macOS were long** (994s cold, 835s warm) because other `Ground-box/benchmarks` macOS jobs were running at the same time. Those waits are reported separately and are not in the job-duration ratios.
- This is only shard 2/8 of `go-test`, plus a short Darwin unit test. It is not a full recreation of compozy's CI wall time (which also includes integration, E2E, Windows, and the other seven race shards).

## 1-click PR

https://github.com/Ground-box/benchmarks/pull/new/bench/compozy
