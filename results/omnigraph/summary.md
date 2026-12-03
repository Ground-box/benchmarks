# omnigraph CI: GitHub-hosted runners vs Groundbox runners

Project: [ModernRelay/omnigraph](https://github.com/ModernRelay/omnigraph) at [`95c83e81c8792d665db852b23106231fea2156f4`](https://github.com/ModernRelay/omnigraph/commit/95c83e81c8792d665db852b23106231fea2156f4), workflow `.github/workflows/bench-omnigraph.yml` on branch `bench/omnigraph`. Same steps on each runner; only `runs-on` differs. Zero secrets.

- Replicates the `build` job of `.github/workflows/build-release-archives.yml`: protobuf deps, Rust (repo pin 1.97.1 via rust-toolchain.toml / dtolnay rust-toolchain stable), rust-cache, then `cargo build --release --locked -p omnigraph-cli -p omnigraph-server -p omnigraph-azure-admission --features omnigraph-server/aws`, with `RUSTFLAGS=''` on Linux and `-C code-model=large` on macOS, plus packaging the release tar.gz and the packaged-binary stamp smoke test (`omnigraph version --json`).
- Left out: Apple signing/notarization (needs ModernRelay's Apple secrets), artifact upload, Windows, and `ubuntu-24.04-arm`.

## Protocol

2 runs on one branch: run 1 cold (push), run 2 warm (workflow_dispatch). Cache restore status is recorded per job. All four jobs succeeded on both runs.

## Runners as seen in the jobs

| Runner | CPU | vCPU | Memory | OS / toolchain |
|---|---|---|---|---|
| ubuntu-24.04 | AMD EPYC 7763 (cold) / Intel Xeon 6975P-C (warm) | 4 | 16.1–16.4 GB | Ubuntu 24.04.5, rustc 1.97.1 |
| groundbox-4vcpu | AMD EPYC | 4 | 16.4 GB | Ubuntu 24.04.5, kernel 6.18.63, rustc 1.97.1 |
| macos-15 | Apple M1 (Virtual) | 3 | 7.5 GB | macOS 15.8.2, Xcode 16.4, rustc 1.97.1 |
| groundbox-macos-6vcpu | Apple M6 (Virtual) | 6 | 7.5 GB | macOS 26.6.2, Xcode 27.2, rustc 1.97.1 |

Linux runners have the same vCPU and memory. GitHub's Ubuntu CPU model changed between runs. macOS: Groundbox has 2x the cores at the same memory, on a newer OS/Xcode.

## Every job (execution time = started_at to completed_at; queue wait separate)

| Run | Job | Exec | Queue | Rust cache | Conclusion |
|---|---|---|---|---|---|
| 1 (cold) [47040516267](https://github.com/Ground-box/benchmarks/actions/runs/47040516267) | github-ubuntu-24.04 | 58m 00s (3480s) | 2s | miss | success |
| 1 (cold) [47040516267](https://github.com/Ground-box/benchmarks/actions/runs/47040516267) | groundbox-4vcpu | 27m 33s (1653s) | 5s | miss | success |
| 1 (cold) [47040516267](https://github.com/Ground-box/benchmarks/actions/runs/47040516267) | github-macos-15 | 73m 54s (4434s) | 3s | miss | success |
| 1 (cold) [47040516267](https://github.com/Ground-box/benchmarks/actions/runs/47040516267) | groundbox-macos-6vcpu | 16m 31s (991s) | 20s | miss | success |
| 2 (warm) [47050576687](https://github.com/Ground-box/benchmarks/actions/runs/47050576687) | github-ubuntu-24.04 | 34m 31s (2071s) | 2s | hit | success |
| 2 (warm) [47050576687](https://github.com/Ground-box/benchmarks/actions/runs/47050576687) | groundbox-4vcpu | 23m 15s (1395s) | 4s | hit | success |
| 2 (warm) [47050576687](https://github.com/Ground-box/benchmarks/actions/runs/47050576687) | github-macos-15 | 80m 56s (4856s) | 5s | hit | success |
| 2 (warm) [47050576687](https://github.com/Ground-box/benchmarks/actions/runs/47050576687) | groundbox-macos-6vcpu | 16m 38s (998s) | 20s | miss | success |

## Headline (execution time only)

| Job | GitHub cold | Groundbox cold | Cold speedup | GitHub warm | Groundbox warm | Warm speedup |
|---|---|---|---|---|---|---|
| linux (4vcpu vs ubuntu-24.04) | 58m 00s | 27m 33s | **2.11x** | 34m 31s | 23m 15s | **1.48x** |
| macos (6vcpu vs macos-15) | 73m 54s | 16m 31s | **4.47x** | 80m 56s | 16m 38s | **4.87x** |

## Estimated cost per run

Groundbox: per second at list price (`groundbox-macos-6vcpu` $0.025/min, `groundbox-4vcpu` $0.007/min). GitHub: per started minute, macOS $0.062/min (Groundbox's published comparison), Linux at $0.006/min (private-repo 2-vCPU list price; the runner here has 4 vCPU and is free in public repos, so this is a floor). Estimates, not billing data.

| Job | Cold GitHub | Cold Groundbox | Warm GitHub | Warm Groundbox |
|---|---|---|---|---|
| linux | $0.348 | $0.193 | $0.210 | $0.163 |
| macos | $4.588 | $0.413 | $5.022 | $0.416 |

## Notes

- Groundbox macOS queued ~20s (VM claim); GitHub queued 2–5s. Queue is not included in execution time.
- `groundbox-macos-6vcpu` missed rust-cache on the warm run, so its warm time (16m 38s) is essentially a second cold run (cold was 16m 31s). Linux Groundbox and both GitHub jobs restored rust-cache on run 2.
- GitHub macOS reported a full rust-cache hit on run 2 but was *slower* than cold (80m 56s vs 73m 54s); the restore did not shorten the release build. GitHub Ubuntu did benefit (34m 31s vs 58m 00s).
- Groundbox Linux also restored a setup layer (~1.0 GB in 9.8s) on the warm run.
- The long GitHub macOS job is the release build of `omnigraph-cli`/`omnigraph-server`/`omnigraph-azure-admission` with `-C code-model=large`, not a test suite.
