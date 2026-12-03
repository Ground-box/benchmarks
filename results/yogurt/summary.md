# yogurt CI: GitHub-hosted runners vs Groundbox runners

## What was run

Project: [FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt) at commit [`c79da6c`](https://github.com/FrigadeHQ/yogurt/commit/c79da6cb9eb6cb14446310a8c8ba5458c1a4bdbb) (Yogurt 0.3.105), run by [`.github/workflows/bench-yogurt.yml`](../../.github/workflows/bench-yogurt.yml) in this repo. The same steps run on each runner; only `runs-on` differs.

- `test (N/4)` (`github-macos-26`, `groundbox-macos`): yogurt's macOS job from `.github/workflows/ci.yml`. All 4 shards: `pnpm install`, typecheck and unit tests on shard 1, Playwright ffmpeg, then `pnpm -C app e2e --shard=N/4` (which builds the native helpers, runs `electron-vite build`, and runs that Playwright shard). Artifact uploads are omitted.
- `other (ubuntu)` (`ubuntu-latest`, `groundbox-4vcpu`): yogurt's Linux job (apt packages, Rust cache, typecheck, unit tests, Rust helper build with `YOGURT_NO_WHISPER=1`, helpers smoke, Playwright deps, e2e `@everywhere` under xvfb). The Windows job is omitted.
- One step was added on every runner, after `pnpm install`: `pnpm -C app exec install-electron`. Electron 44 downloads its binary the first time it is required; with 6 Playwright workers on Groundbox that download was corrupted on an earlier attempt (`File exists`, then `Library not loaded: Electron Framework`).

## Protocol

2 runs on one branch (`bench/yogurt`). Each workflow run included all 10 jobs (4 macOS shards × 2 runners, plus the Linux job on both runners).

- Run 1 is the cold run: cache keys were namespaced to this benchmark (`bench-helpers-ci-…` and a pnpm cache path of this repo's lockfile), so no cache from earlier, broken attempts was reused. The Groundbox Linux job logged `setup layer: none yet for this repo and branch`.
- Run 2 is a warm repeat on the same branch. The Groundbox Linux job again logged `setup layer: none yet for this repo and branch` (a setup-layer restore was not observed). Actions caches could still be restored.
- A third run was not started. Two earlier attempts on this branch ([46987577811](https://github.com/Ground-box/benchmarks/actions/runs/46987577811), [46990246550](https://github.com/Ground-box/benchmarks/actions/runs/46990246550)) failed or were cancelled during setup and are not in these results.

That is n=1 cold and n=1 warm. These are small samples.

The unit-test and e2e steps use `continue-on-error: true` so a flaky Playwright or Vitest spec does not hide the timing. Playwright still finishes the shard either way. Workflow conclusions were `success` on both runs; some Groundbox macOS shards recorded `e2e_outcome=failure` (see below).

## Runners as seen in the jobs

| Runner | CPU | vCPU / ncpu | Memory | OS / Xcode | Playwright workers (macOS e2e) |
|---|---|---|---|---|---|
| ubuntu-latest | AMD EPYC 9V74 (run 1); Intel Xeon 6975P-C (run 2) | 4 | 16.4 GB / 16.1 GB | Ubuntu 26.04.1 LTS | — |
| groundbox-4vcpu | AMD EPYC | 4 | 16.4 GB | Ubuntu 24.04.5 LTS | — |
| macos-26 | Apple M1 (Virtual) | 3 | 7.5 GB | macOS 26.7.2, Xcode 26.4.1 (SDK 26.4) | 1 |
| groundbox-macos | Apple M6 (Virtual) | 12 | 12 GB | macOS 26.6.2, Xcode 27.2 (SDK 27.2) | 6 |

The Linux runners have the same vCPU count and about the same memory. Their OS is not the same (Ubuntu 26 vs 24), and the GitHub CPU model changed between runs. The macOS runners are **not** the same size (3 vs 12 CPUs, 7.5 vs 12 GB). Playwright's default worker count follows CPU count (1 worker on GitHub, 6 on Groundbox), and the Xcode versions differ. Yogurt's own CI pins `Xcode_26.4.1.app`; that path exists on `macos-26` and was used there. Groundbox's image has `Xcode_27.2.app` only, so the job selected that and logged it.

## Results

Job time is `started_at` to `completed_at` in seconds and does not include queue wait. Ratio = GitHub / Groundbox; above 1 means Groundbox was faster.

| Job | Runner | Cold (run 1) | Warm (run 2) |
|---|---|---|---|
| other (ubuntu) | github | 431 | 406 |
| other (ubuntu) | groundbox | 331 | 369 |
| test (1/4) | github | 1164 | 1151 |
| test (1/4) | groundbox | 222 | 224 |
| test (2/4) | github | 1517 | 1444 |
| test (2/4) | groundbox | 426 | 427 |
| test (3/4) | github | 1331 | 1326 |
| test (3/4) | groundbox | 380 | 382 |
| test (4/4) | github | 1005 | 1086 |
| test (4/4) | groundbox | 367 | 357 |

| Job | Cold ratio | Warm ratio |
|---|---|---|
| other (ubuntu) | 1.30 | 1.10 |
| test (1/4) | 5.24 | 5.14 |
| test (2/4) | 3.56 | 3.38 |
| test (3/4) | 3.50 | 3.47 |
| test (4/4) | 2.74 | 3.04 |

On Linux, Groundbox was 1.30× faster cold (331 s vs 431 s) and 1.10× faster warm (369 s vs 406 s), on runners of the same vCPU count.

On macOS, per-shard job time was 2.74× to 5.24× faster on Groundbox in the cold run, and 3.04× to 5.14× in the warm run. Those ratios are on runners of different sizes, and the e2e step used 6 Playwright workers on Groundbox vs 1 on GitHub.

The 4 macOS shards are meant to run in parallel. Wall time of that group (earliest job `created_at` to latest `completed_at`, including queue) was:

| | Cold | Warm |
|---|---|---|
| github-macos-26 group | 2766 (46m 6s) | 1448 (24m 8s) |
| groundbox-macos group | 949 (15m 49s) | 850 (14m 10s) |
| group-wall ratio | 2.91 | 1.70 |

The whole workflow wall (run `created_at` to `updated_at`) was 2768 s (46m 8s) cold and 1449 s (24m 9s) warm. The cold GitHub macOS group was dominated by a 1435 s queue on shard 3. The warm GitHub macOS jobs all started in 3–4 s. Groundbox macOS only started two shards promptly (19 s); shards 1 and 2 waited 399–523 s even on the warm run, so the group wall is closer than the per-job times.

### Every run

Job time / wait, in seconds.

| Run | Run URL | linux GH | linux GB | mac 1/4 GH | mac 1/4 GB | mac 2/4 GH | mac 2/4 GB | mac 3/4 GH | mac 3/4 GB | mac 4/4 GH | mac 4/4 GB |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 (cold) | [46993209253](https://github.com/Ground-box/benchmarks/actions/runs/46993209253) | 431 / 2 | 331 / 1 | 1164 / 574 | 222 / 407 | 1517 / 385 | 426 / 523 | 1331 / 1435 | 380 / 121 | 1005 / 619 | 367 / 18 |
| 2 (warm) | [47000725567](https://github.com/Ground-box/benchmarks/actions/runs/47000725567) | 406 / 3 | 369 / 5 | 1151 / 3 | 224 / 399 | 1444 / 4 | 427 / 423 | 1326 / 4 | 382 / 19 | 1086 / 3 | 357 / 19 |

## Linux per-step times

From the step timestamps in the raw job payloads (whole seconds).

| Step | Run 1 GitHub | Run 1 Groundbox | Run 2 GitHub | Run 2 Groundbox |
|---|---|---|---|---|
| Linux build and test packages | 32 | 6 | 39 | 5 |
| Run pnpm install --frozen-lockfile | 1 | 1 | 1 | 1 |
| Typecheck | 16 | 8 | 14 | 10 |
| Unit tests | 97 | 54 | 79 | 59 |
| Build | 52 | 29 | 51 | 41 |
| Install Playwright | 29 | 12 | 33 | 17 |
| End-to-end tests | 184 | 190 | 160 | 188 |

## macOS e2e step times

| Shard | Run 1 GitHub | Run 1 Groundbox | Run 2 GitHub | Run 2 Groundbox |
|---|---|---|---|---|
| 1/4 | 904 | 163 | 909 | 165 |
| 2/4 | 1409 | 394 | 1397 | 395 |
| 3/4 | 1280 | 349 | 1275 | 345 |
| 4/4 | 977 | 337 | 1045 | 327 |

The e2e script also builds yogurt's native helpers and runs `electron-vite build` before Playwright, so these step times are not Playwright-only.

## e2e / unit outcomes

Logged as `bench-info unit_outcome=… e2e_outcome=…`. A `failure` here did not fail the job (`continue-on-error`).

| Job | Run 1 | Run 2 |
|---|---|---|
| github-ubuntu-latest other (ubuntu) | unit=success, e2e=success — 42 passed (2.9m) | unit=success, e2e=success — 42 passed (2.6m) |
| groundbox-4vcpu other (ubuntu) | unit=success, e2e=success — 42 passed (2.3m) | unit=success, e2e=success — 42 passed (3.1m) |
| github-macos-26 test (1/4) | unit=success, e2e=success — 125 passed (12.5m) | unit=success, e2e=success — 125 passed (12.7m) |
| groundbox-macos test (1/4) | unit=success, e2e=success — 125 passed (2.1m) | unit=success, e2e=success — 125 passed (2.2m) |
| github-macos-26 test (2/4) | unit=skipped, e2e=success — 124 passed (20.8m) | unit=skipped, e2e=success — 124 passed (21.1m) |
| groundbox-macos test (2/4) | unit=skipped, e2e=success — 86 skipped, 124 passed (5.9m) | unit=skipped, e2e=failure — 2 failed (e2e/multiselect.spec.ts:121, e2e/note.spec.ts:44), 1 flaky, 121 passed (6.0m) |
| github-macos-26 test (3/4) | unit=skipped, e2e=success — 124 passed (18.7m) | unit=skipped, e2e=success — 1 flaky (e2e/recordingReturn.spec.ts:16), 123 passed (18.8m) |
| groundbox-macos test (3/4) | unit=skipped, e2e=success — 124 passed (5.2m) | unit=skipped, e2e=failure — 1 failed (e2e/recordingReturn.spec.ts:16), 123 passed (5.2m) |
| github-macos-26 test (4/4) | unit=skipped, e2e=success — 1 flaky (e2e/widget.spec.ts:811), 123 passed (14.9m) | unit=skipped, e2e=success — 124 passed (15.4m) |
| groundbox-macos test (4/4) | unit=skipped, e2e=failure — 1 failed (e2e/widget.spec.ts:132), 1 flaky (e2e/smoothStream.spec.ts:42), 122 passed (5.0m) | unit=skipped, e2e=success — 2 flaky, 122 passed (4.9m) |

Yogurt's own CI on this commit also had a flake (`recordingReturn.spec.ts` failed on their shard 3 in run [46980128799](https://github.com/FrigadeHQ/yogurt/actions/runs/46980128799)). The same spec was flaky on GitHub and failed on Groundbox in our warm run. Groundbox had more e2e failures than GitHub. Possible reasons include the Xcode / macOS / SDK mismatch, and 6 Playwright workers vs 1.

## Caveats

- The macOS runners are not the same size (3-core M1 / 7.5 GB vs 12-core M6 / 12 GB). Playwright used 1 worker on GitHub and 6 on Groundbox. A large share of the macOS speed-up is that parallelism, not a like-for-like core comparison.
- Xcode 26.4.1 (what yogurt pins) was used on GitHub. Groundbox only had Xcode 27.2.
- Linux compared 4 vCPU / ~16 GB on both sides, but Ubuntu 26.04 (GitHub `ubuntu-latest`) vs Ubuntu 24.04 (Groundbox), and the GitHub CPU model changed between runs (EPYC 9V74, then Xeon 6975P-C).
- n=1 cold and n=1 warm. No third run.
- Unit and e2e steps are `continue-on-error`. Job times include the full shard even when a spec failed. Groundbox macOS had e2e failures on cold shard 4 and warm shards 2 and 3.
- One extra Electron install step was added on every runner (typically 4–9 s) and is included in job time.
- Artifact uploads from yogurt's CI are omitted.
- In run 1, GitHub macOS shard 3 waited 1435 s for a runner (other public benchmarks were also running). Wait is not included in job time, but it is included in group wall and workflow wall.
- Groundbox macOS concurrency appeared to be 2 runners: shards 3 and 4 started in ~19 s; shards 1 and 2 waited ~400–523 s in both runs.
- The Groundbox Linux job logged `setup layer: none yet` on both runs, so these numbers should not be read as a test of Groundbox setup-layer restore.
- The repo is public, so GitHub-hosted standard runner minutes are not billed, and this repo defines no per-minute prices. No cost comparison is made.

## Run URLs

- Run 1 (cold): https://github.com/Ground-box/benchmarks/actions/runs/46993209253
- Run 2 (warm): https://github.com/Ground-box/benchmarks/actions/runs/47000725567
- Open a PR: https://github.com/Ground-box/benchmarks/pull/new/bench/yogurt

