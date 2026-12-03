# rawmakase CI: GitHub-hosted runners vs Groundbox runners

## What was run

Project: [pch/rawmakase](https://github.com/pch/rawmakase) at commit [`7523abea727db10ef09515df6f941fb2d3a157d9`](https://github.com/pch/rawmakase/commit/7523abea727db10ef09515df6f941fb2d3a157d9), run by `.github/workflows/bench-rawmakase.yml` in this repo on branch `bench/rawmakase`. The same steps run on each runner; only `runs-on` differs. Zero secrets. Windows was not included: this repo has no Groundbox Windows runner label (only `groundbox-2vcpu`, `groundbox-4vcpu`, and `groundbox-macos`).

- `linux` (`github-ubuntu-latest`, `groundbox-4vcpu`): the steps of rawmakase's `ci.yml` Ubuntu/`check-arm64` job, plus workspace clippy from the lint job — apt deps, `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo build` of `rawmakase-mcp`/`rawmakase-midi`/`rawmakase-ai-masks`, then `cargo test --locked --workspace --lib --bins --tests` and doctests. The Arch Linux container lint job, Postgres service, and `ubuntu-24.04-arm` were not copied; this is the portable Ubuntu Rust workspace check on x86_64.
- `macos` (`github-macos-15`, `groundbox-macos`): rawmakase's `ci.yml` `check-macos` job step for step — clippy, the same build/tests/doctests, then `cargo check` of the library for `aarch64-apple-ios` and `aarch64-apple-ios-sim`.

Swatinem/rust-cache is allowed to save on this branch (upstream saves only on `main`), so run 2 can restore a warm Actions cache. Groundbox also has its own setup-layer / sccache behavior on repeat runs of the same branch.

## Protocol

2 runs on one branch (`bench/rawmakase`). The original plan was 3 paired runs (run 1 cold, runs 2–3 warm); run 3 was not started so this could wrap up after run 2. These are n=1 cold and n=1 warm samples.

- Run 1 (cold, push): [46987478527](https://github.com/Ground-box/benchmarks/actions/runs/46987478527), all 4 jobs **success**. No Actions cache on the branch. Groundbox Linux logged `setup layer: none yet for this repo and branch`.
- Run 2 (warm, workflow_dispatch): [46994778138](https://github.com/Ground-box/benchmarks/actions/runs/46994778138), **failure** overall. `groundbox-4vcpu`, `groundbox-macos`, and `github-macos-15` succeeded and restored the rust-cache. `github-ubuntu-latest` failed in the Test step on a flaky unit test, `app::develop::tools::subject_mask::tests::a_selected_mask_survives_saving_and_reopening_without_the_store` (`assertion failed: mask_assets::unsaved([id.as_str()]).is_empty()`), after 2505 tests passed and 14 ignored. That is a test flake in rawmakase, not a runner setup issue. The failed job is kept in the raw data and **left out of the warm Linux speedup**.

## Runners as seen in the jobs

| Runner | CPU | vCPU / ncpu | Memory | OS / toolchain |
|---|---|---|---|---|
| ubuntu-latest | AMD EPYC 7763 64-Core Processor, AMD EPYC 9V74 80-Core Processor | 4 | 16.4 GB | kernel 7.0.0-1020-azure; rustc 1.100.1 |
| groundbox-4vcpu | AMD EPYC | 4 | 16.4 GB | kernel 6.18.63; rustc 1.100.1 |
| macos-15 | Apple M1 (Virtual) | 3 | 7.5 GB | macOS 15.8.2; Xcode 16.4; rustc 1.100.1 (20ddd0171 2026-11-25) |
| groundbox-macos | Apple M6 (Virtual) | 12 | 12.0 GB | macOS 26.6.2; Xcode 27.2; rustc 1.100.1 (20ddd0171 2026-11-25) |

The Linux runners have the same vCPU count and essentially the same memory. On GitHub the CPU model changed between runs (EPYC 7763 in run 1, EPYC 9V74 in run 2). The macOS runners are **not** the same size (3 vs 12 CPUs, 7.5 vs 12 GB), and their OS / Xcode versions differ (macOS 15.8.2 / Xcode 16.4 vs macOS 26.6.2 / Xcode 27.2). Rustc was `1.100.1` on every job.

## Results

Job time is `started_at` to `completed_at` in seconds and does not include queue wait. Ratio = GitHub / Groundbox; above 1 means Groundbox was faster.

| Job | Runner | Cold (run 1) | Warm (run 2) |
|---|---|---|---|
| linux | github-ubuntu-latest | 29m 40s | 11m 42s (**failure**, not used in speedup) |
| linux | groundbox-4vcpu | 12m 02s | 9m 02s |
| macos | github-macos-15 | 45m 29s | 30m 44s |
| macos | groundbox-macos | 8m 56s | 6m 38s |

| Job | Cold ratio | Warm ratio | Cold ratio incl. queue | Warm ratio incl. queue |
|---|---|---|---|---|
| linux | 2.47 | n/a | 2.46 | n/a |
| macos | 5.09 | 4.63 | 4.92 | 4.64 |

On Linux, Groundbox was **2.47×** faster on the cold run (12m 02s vs 29m 40s). A warm Linux speedup is not reported because the GitHub Ubuntu job failed a flaky test before completing. Groundbox Linux warm was 9m 02s (and itself succeeded). On macOS, Groundbox was **5.09×** faster cold (8m 56s vs 45m 29s) and **4.63×** faster warm (6m 38s vs 30m 44s), on runners of very different sizes.

### Every run

Job time / queue wait, in seconds.

| Run | Run URL | github-ubuntu-latest | groundbox-4vcpu | github-macos-15 | groundbox-macos |
|---|---|---|---|---|---|
| 1 (cold) | [46987478527](https://github.com/Ground-box/benchmarks/actions/runs/46987478527) | 1780 / 7 | 722 / 5 | 2729 / 3 | 536 / 19 |
| 2 (warm) | [46994778138](https://github.com/Ground-box/benchmarks/actions/runs/46994778138) | 702 / 1 failure | 542 / 1 | 1844 / 217 | 398 / 46 |

## Per-step times

### Linux

| Step | GitHub cold | Groundbox cold | GitHub warm | Groundbox warm |
|---|---|---|---|---|
| Install dependencies | 23s | 3s | 7s | 3s |
| Rust | 2s | 1s | 7s | 0s |
| Run Swatinem/rust-cache | 3s | 0s | 21s | 34s |
| Clippy (workspace) | 2m 52s | 1m 11s | 49s | 26s |
| Test | 25m 52s | 10m 31s | 10m 12s (job failed during this step) | 7m 47s |
| Post Run Swatinem/rust-cache | 19s | 9s | 0s | 0s |

### macOS

| Step | GitHub cold | Groundbox cold | GitHub warm | Groundbox warm |
|---|---|---|---|---|
| Rust | 1s | 1s | 9s | 1s |
| Run Swatinem/rust-cache | 1s | 0s | 45s | 8s |
| Clippy (workspace) | 3m 34s | 43s | 1m 42s | 21s |
| Test | 35m 27s | 6m 18s | 25m 25s | 5m 12s |
| The library for iOS | 5m 22s | 1m 23s | 2m 27s | 41s |
| Post Run Swatinem/rust-cache | 50s | 17s | 0s | 0s |

## Cache

### Run 1 (cold)

- `github-ubuntu-latest`: rust-cache **cache miss**
- `groundbox-4vcpu`: rust-cache **cache miss**; Groundbox: Groundbox setup layer: none yet for this repo and branch; this job's setup will be kept for the next
- `github-macos-15`: rust-cache **cache miss**
- `groundbox-macos`: rust-cache **cache miss**; Groundbox: n/a

### Run 2 (warm)

- `github-ubuntu-latest`: rust-cache **cache hit**
- `groundbox-4vcpu`: rust-cache **cache hit**; Groundbox: Groundbox setup layer: restored gbx-setup-0e897013252937fb93ff13b9c296534ba3444628 (524518239 bytes unpacked) in 6114 ms
- `github-macos-15`: rust-cache **cache hit**
- `groundbox-macos`: rust-cache **cache hit**; Groundbox: n/a

## Caveats

- n=1 cold and n=1 warm. Small samples; no median of multiple warm runs.
- The macOS comparison is not hardware-matched: GitHub `macos-15` was an Apple M1 VM with 3 CPUs and 7.5 GB; `groundbox-macos` was an Apple M6 VM with 12 CPUs and 12 GB, on a newer macOS and Xcode. A large part of the 4–5× macOS ratio is likely machine size, not just the product.
- Linux is a fairer size match (both 4 vCPU, ~16.4 GB).
- The GitHub Ubuntu warm job failed a flaky rawmakase unit test that passed on the cold GitHub run and on both Groundbox Linux runs. Warm Linux speedup is omitted rather than inferred from a failed job.
- rust-cache (Swatinem) is the explicit cache in the workflow. Groundbox may also apply a setup layer / sccache on warm runs; that is part of what is being measured.
- This is not a clone of every job in rawmakase's CI (no Arch container lint+MSRV, no Windows, no arm64 Ubuntu, no Postgres, no packaging).

1-click PR: https://github.com/Ground-box/benchmarks/pull/new/bench/rawmakase
