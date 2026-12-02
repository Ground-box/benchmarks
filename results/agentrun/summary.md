# agentrun CI: GitHub-hosted runners vs Groundbox runners

## What was run

Project: Parcha-ai/agentrun at commit [dc2e899174b86953512ecda10b9d984076d3285e](https://github.com/Parcha-ai/agentrun/commit/dc2e899174b86953512ecda10b9d984076d3285e), run by `.github/workflows/agentrun.yml` in this repo. The same steps run on each runner; only `runs-on` differs.

- `linux-ci` (github-ubuntu-latest, groundbox-4vcpu): the steps of agentrun's ci.yml `build` job (pnpm install, `pnpm run build`, Go daemon build), plus `pnpm run typecheck`, the apt install step (poppler, Ghostscript, ffmpeg) and `node scripts/ci-shard.mjs any-1` from their `test` job, all in one job. Artifact upload and download steps are dropped.
- `macos-swift` (github-macos-latest, groundbox-macos): `swift build --build-tests` and `swift test --skip-build` from their computer-macos.yml. The bundle, smoke and TCC seeding steps are not run, because they need SIP off and secrets.

## Protocol

4 runs on one branch (`bench/agentrun`), pushed one after another. Each workflow run included the jobs for both runners.

- Run 1 is the cold run: no Actions cache on the branch. Groundbox logged `setup layer: none yet for this repo and branch`.
- Runs 2 to 4 are repeat runs on the same branch: the Actions cache was restored. On Groundbox a setup layer restore also applied in run 3 (see the run logs).

That is n=1 cold and n=3 repeat. These are small samples.

## Runners as seen in the jobs

| Runner | CPU | vCPU | Memory | Notes |
|---|---|---|---|---|
| ubuntu-latest | AMD EPYC 9V45 (run 1); AMD EPYC 9V74 (run 2); Intel Xeon Platinum 8573C (runs 3, 4) | 4 | 16.4 GB | kernel 7.0.0-1020-azure |
| groundbox-4vcpu | AMD EPYC | 4 | 16.4 GB | kernel 6.18.63 |
| macos-latest | Apple M1 (Virtual) | 3 | 7.5 GB | macOS 26.7.2, Swift 6.3.3 |
| groundbox-macos | Apple M6 (Virtual) | 12 | 12 GB | macOS 26.6.2, Swift 6.4.2 |

The Linux runners have the same vCPU count and memory. On GitHub the CPU model changed between runs. The macOS runners are NOT the same size (3 vs 12 CPUs, 7.5 vs 12 GB), and their Swift versions differ (6.3.3 vs 6.4.2).

## Results

Job time is started_at to completed_at in seconds and does not include queue wait. Ratio = GitHub / Groundbox; above 1 means Groundbox was faster.

| Job | Runner | Cold (run 1) | Repeat median (min to max), runs 2 to 4 |
|---|---|---|---|
| linux-ci | github-ubuntu-latest | 251 | 308 (307 to 314) |
| linux-ci | groundbox-4vcpu | 304 | 258 (204 to 271) |
| macos-swift | github-macos-latest | 65 | 87 (82 to 90) |
| macos-swift | groundbox-macos | 37 | 35 (34 to 39) |

| Job | Cold ratio | Repeat-median ratio |
|---|---|---|
| linux-ci | 0.83 | 1.19 |
| macos-swift | 1.76 | 2.49 |

On Linux the cold run was slower on Groundbox (304 s vs 251 s, ratio 0.83). On the repeat runs the median ratio was 1.19. On macOS the ratio was 1.76 cold and 2.49 on the repeat runs, on runners of different sizes.

### Every run

Job time / wait, in seconds.

| Run | Run URL | github-ubuntu-latest | groundbox-4vcpu | github-macos-latest | groundbox-macos |
|---|---|---|---|---|---|
| 1 (cold) | [46966251305](https://github.com/Ground-box/benchmarks/actions/runs/46966251305) | 251 / 2 | 304 / 5 | 65 / 303 | 37 / 18 |
| 2 | [46967492323](https://github.com/Ground-box/benchmarks/actions/runs/46967492323) | 307 / 1 | 271 / 1 | 90 / 3 | 34 / 18 |
| 3 | [46968485402](https://github.com/Ground-box/benchmarks/actions/runs/46968485402) | 314 / 2 | 204 / 1 | 82 / 4 | 35 / 19 |
| 4 | [46969784099](https://github.com/Ground-box/benchmarks/actions/runs/46969784099) | 308 / 2 | 258 / 5 | 87 / 2 | 39 / 19 |

## Linux per-step times, runs 1 and 3

From the step timestamps in `raw/run-1-46966251305.json` and `raw/run-3-46968485402.json` (whole seconds).

| Step | Run 1 GitHub | Run 1 Groundbox | Run 3 GitHub | Run 3 Groundbox |
|---|---|---|---|---|
| pnpm install | 5 | 7 | 3 | 1 |
| pnpm run build | 62 | 100 | 80 | 64 |
| Go daemon build | 17 | 20 | 26 | 1 |
| pnpm run typecheck | 29 | 42 | 37 | 30 |
| apt install | 29 | 9 | 33 | 7 |
| Test shard any-1 | 83 | 100 | 102 | 81 |

In run 1, Groundbox took longer than GitHub on `pnpm run build` (100 s vs 62 s), typecheck (42 s vs 29 s) and the test shard (100 s vs 83 s), and less time on the apt install (9 s vs 29 s). In run 3, Groundbox took less time on each of these steps; the Go daemon build took 1 s on Groundbox vs 26 s on GitHub.

## Caveats

- Test shard any-1 is dominated by one test file (the ci-shard log reports 1 test file, 168 s modelled), so it is not a test run spread over many files.
- The macOS jobs are short (about 35 s to 90 s), so one second of wait, setup or checkout is a large share of the job time.
- In run 1 the GitHub macOS job waited 303 s for a runner; the Groundbox macOS jobs waited about 18 s. Wait is not included in job time.
- The GitHub ubuntu-latest CPU model was not the same in every run (see the runner table).
- The repo is public, so GitHub-hosted standard runner minutes are not billed, and this repo defines no per minute prices. No cost comparison is made.
- agentrun's own CI runs its pull requests on Blacksmith (`blacksmith-4vcpu-ubuntu-2404`). That runner was not measured here.
- All jobs in all 4 runs passed, with no skipped steps.

Raw per-run data: `raw/*.json`. Numbers in machine-readable form: `summary.json`.
