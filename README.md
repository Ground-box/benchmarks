<p align="center">
  <a href="https://groundbox.dev/benchmark?utm_source=github&utm_medium=readme&utm_campaign=benchmarks">
    <img alt="Groundbox" src="https://groundbox.dev/brand/mark.svg" width="64" height="64">
  </a>
</p>

<h1 align="center">CI runner benchmark</h1>

<p align="center">
  The same GitHub Actions jobs from 10 open-source projects, run on Groundbox and on GitHub-hosted runners.<br>
  Every raw timing, and the harness to rerun it yourself.
</p>

<p align="center">
  <img alt="Warm cache: 2.4x faster" src="https://img.shields.io/badge/warm%20cache-2.4%C3%97%20faster-e27d4e">
  <img alt="Cold cache: 2.1x faster" src="https://img.shields.io/badge/cold%20cache-2.1%C3%97%20faster-23211f">
  <a href="results/raw"><img alt="243 runs" src="https://img.shields.io/badge/runs-243-d2cdc6"></a>
</p>

<p align="center">
  <a href="https://groundbox.dev/benchmark?utm_source=github&utm_medium=readme&utm_campaign=benchmarks">Results page</a> ·
  <a href="https://app.groundbox.dev/signup?utm_source=github&utm_medium=readme&utm_campaign=benchmarks">Get a free account</a> ·
  <a href="https://groundbox.dev?utm_source=github&utm_medium=readme&utm_campaign=benchmarks">groundbox.dev</a>
</p>

---

The same GitHub Actions jobs, run on Groundbox runners and on GitHub-hosted runners, and timed from the GitHub API. This repository holds the workflows, the harness that starts and records the runs, and every raw result.

- Results: [results/summary.md](results/summary.md) and [results/summary.json](results/summary.json)
- Raw data, one file per run: [results/raw](results/raw)
- Project CI comparisons, including macOS: [results/project-ci.md](results/project-ci.md)

Groundbox ran this benchmark on its own service. Read the method, and rerun it if you doubt a number.

## The result

`groundbox-2vcpu` against GitHub's `ubuntu-latest`, 2 vCPUs each, median job time per project (series `2026-11-16`):

| Project | GitHub, warm | Groundbox, warm | GitHub, cold | Groundbox, cold |
| --- | --- | --- | --- | --- |
| Vue core | 2m 31s | 1m 03s | 2m 38s | 1m 08s |
| react.dev | 2m 53s | 58s | 3m 32s | 1m 24s |
| pytest | 3m 31s | 1m 31s | 3m 27s | 1m 40s |
| ripgrep | 58s | 23s | 1m 35s | 45s |
| GitHub CLI | 2m 08s | 52s | 4m 59s | 2m 30s |
| Spring PetClinic | 2m 00s | 48s | 2m 17s | 1m 05s |
| Example Voting App | 31s | 11s | 1m 37s | 36s |
| {fmt} | 28s | 1m 04s* | 3m 29s | 1m 17s |
| Jekyll | 1m 29s | 50s | 2m 14s | 1m 11s |
| Excalidraw | 10m 52s | 5m 09s | 9m 53s | 5m 57s |

Across the ten projects, the median speed-up was **2.4× with a warm cache** and **2.1× with a cold cache**. Each cell is a median of 5 warm or 3 cold runs; the fastest and slowest runs are in [results/summary.md](results/summary.md).

\* {fmt} warm on Groundbox was slower because of a cache bug, since fixed. Measured again after the fix: 7 s on Groundbox against 29 s on GitHub. See [Limits](#limits). The 2.4× median above counts the slower, pre-fix number.

Want this on your own CI? Install the Groundbox GitHub App and change `runs-on: ubuntu-latest` to `runs-on: groundbox-2vcpu`. Free: 3,000 CI minutes a month, no card. [Start here](https://groundbox.dev/docs/ci?utm_source=github&utm_medium=readme&utm_campaign=benchmarks).

## Project CI comparisons

The ten-project series above is a Linux 2 vCPU comparison under one harness. We have also run several projects' own GitHub Actions workflows side by side on Groundbox and GitHub-hosted runners, including macOS.

Times are job execution (`started_at` to `completed_at`), excluding queue wait. Each comparison uses the same commit and the same workflow in the same Actions run. Full notes, caveats, and run links are in [results/project-ci.md](results/project-ci.md). Some rows carry caveats (cache misses, test failures, runner capacity); read them in [results/project-ci.md](results/project-ci.md) before quoting a number. This table will be updated as more comparisons finish.

| Project | What was measured | Groundbox | GitHub | Speedup |
| --- | --- | --- | --- | --- |
| [formray/earendel](https://github.com/formray/earendel) | Mac, Rust host build and test compile, cold average (`groundbox-macos` vs `macos-latest`) | 3m 38s | 24m 42s | 6.80× |
| [pch/rawmakase](https://github.com/pch/rawmakase) | Mac, full build and 2,506 tests, cold (`groundbox-macos` vs `macos-15`) | 8m 56s | 45m 29s | 5.09× |
| [pch/rawmakase](https://github.com/pch/rawmakase) | Mac, warm | 6m 38s | 30m 44s | 4.63× |
| [pch/rawmakase](https://github.com/pch/rawmakase) | Linux, cold (`groundbox-4vcpu` vs `ubuntu-latest`) | 12m 02s | 29m 40s | 2.47× |
| [FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt) | Mac Playwright, per shard (`groundbox-macos` vs `macos-26`) | 3m 42s to 7m 07s | 16m 45s to 25m 17s | 2.7× to 5.2× |
| [FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt) | Linux `other`, cold (`groundbox-4vcpu` vs `ubuntu-latest`) | 5m 31s | 7m 11s | 1.30× |
| [FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt) | Linux `other`, warm | 6m 09s | 6m 46s | 1.10× |
| [compozy/compozy](https://github.com/compozy/compozy) | Linux `go-test` shard 2/8, cold (`groundbox-4vcpu` vs GitHub) | 22m 04s | 30m 58s | 1.40× |
| [compozy/compozy](https://github.com/compozy/compozy) | Linux `go-test` shard 2/8, cold (`groundbox-8vcpu` vs GitHub) | 15m 43s | 30m 58s | 1.97× |
| [compozy/compozy](https://github.com/compozy/compozy) | Linux `go-test` shard 2/8, warm (`groundbox-4vcpu` / `groundbox-8vcpu`) | 10m 04s / 9m 56s | 18m 22s | 1.82× / 1.85× |
| [compozy/compozy](https://github.com/compozy/compozy) | Mac `go-peer-darwin`, cold (`groundbox-macos` vs `macos-latest`) | 1m 06s | 3m 59s | 3.62× |
| [sonorahq/sonora](https://github.com/sonorahq/sonora) | Mac, Rust workspace, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 6m 40s (~$0.17) | 17m 34s (~$1.12) | 2.63× |
| [sonorahq/sonora](https://github.com/sonorahq/sonora) | Mac, warm | 1m 52s (~$0.05) | 8m 01s (~$0.56) | 4.29× |
| [sonorahq/sonora](https://github.com/sonorahq/sonora) | Linux, cold (`groundbox-4vcpu` vs `ubuntu-22.04`) | 6m 47s | 14m 29s | 2.14× |
| [sonorahq/sonora](https://github.com/sonorahq/sonora) | Linux, warm | 1m 11s | 2m 46s | 2.34× |
| [ModernRelay/omnigraph](https://github.com/ModernRelay/omnigraph) | Mac, Rust release archive, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 16m 31s (~$0.41) | 73m 54s (~$4.59) | 4.47× |
| [ModernRelay/omnigraph](https://github.com/ModernRelay/omnigraph) | Mac, run 2 (Groundbox missed cache) | 16m 38s (~$0.42) | 80m 56s (~$5.02) | 4.87× |
| [ModernRelay/omnigraph](https://github.com/ModernRelay/omnigraph) | Linux, cold (`groundbox-4vcpu` vs `ubuntu-24.04`) | 27m 33s | 58m 00s | 2.11× |
| [ModernRelay/omnigraph](https://github.com/ModernRelay/omnigraph) | Linux, warm | 23m 15s | 34m 31s | 1.48× |
| [Pinvou/pinvou-agent](https://github.com/Pinvou/pinvou-agent) | Mac, Rust PR check, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 10m 17s (~$0.26) | 32m 48s (~$2.05) | 3.19× |
| [Pinvou/pinvou-agent](https://github.com/Pinvou/pinvou-agent) | Mac, warm | 4m 32s (~$0.11) | 17m 34s (~$1.12) | 3.88× |
| [Pinvou/pinvou-agent](https://github.com/Pinvou/pinvou-agent) | Linux, cold (`groundbox-4vcpu` vs `ubuntu-22.04`) | 9m 32s | 20m 01s | 2.10× |
| [Pinvou/pinvou-agent](https://github.com/Pinvou/pinvou-agent) | Linux, warm | 5m 52s | 12m 40s | 2.16× |
| [Pinvou/pinvou-agent](https://github.com/Pinvou/pinvou-agent) | Linux, `groundbox-8vcpu` vs `ubuntu-22.04` | 12m 33s cold / 5m 29s warm | 20m 01s / 12m 40s | 2.31× warm |
| [IPedrax/BIMCraft](https://github.com/IPedrax/BIMCraft) | Mac, Rust clippy + wasm + tests, cold (`groundbox-macos` vs `macos-15`) | 13m 12s | 75m 10s | 5.69× |
| [IPedrax/BIMCraft](https://github.com/IPedrax/BIMCraft) | Mac, warm (cache restored) | 11m 53s | 68m 55s | 5.80× |
| [IPedrax/BIMCraft](https://github.com/IPedrax/BIMCraft) | Linux, cold (`groundbox-4vcpu` vs `ubuntu-22.04`) | 46m 45s | 90m 17s | 1.93× |
| [IPedrax/BIMCraft](https://github.com/IPedrax/BIMCraft) | Linux, warm (`groundbox-4vcpu`, full cache hit) | 52m 07s | 101m 49s | 1.95× |
| [IPedrax/BIMCraft](https://github.com/IPedrax/BIMCraft) | Linux, cold (`groundbox-8vcpu` vs `ubuntu-22.04`) | 32m 30s | 90m 17s | 2.78× |
| [ideaplexa/voicetypr](https://github.com/ideaplexa/voicetypr) | Mac only, Swift + Rust, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 12m 31s (~$0.31) | 56m 21s (~$3.53) | 4.50× |
| [ideaplexa/voicetypr](https://github.com/ideaplexa/voicetypr) | Mac, warm (cache hit) | 5m 51s (~$0.15) | 22m 08s (~$1.43) | 3.78× |
| [Open-Less/openless](https://github.com/Open-Less/openless) | Mac, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 3m 58s (~$0.10) | 14m 18s (~$0.93) | 3.61× |
| [Open-Less/openless](https://github.com/Open-Less/openless) | Mac, warm | 2m 11s (~$0.055) | 5m 49s (~$0.37) | 2.66× |
| [Open-Less/openless](https://github.com/Open-Less/openless) | Linux, cold (`groundbox-4vcpu` vs `ubuntu-24.04`) | 6m 30s | 10m 53s | 1.67× |
| [Open-Less/openless](https://github.com/Open-Less/openless) | Linux, warm | 5m 05s | 7m 39s | 1.50× |
| [zeronsh/zeron](https://github.com/zeronsh/zeron) | Mac native, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 3m 19s (~$0.08) | 19m 42s (~$1.24) | 5.94× |
| [zeronsh/zeron](https://github.com/zeronsh/zeron) | Mac native, warm | 1m 38s (~$0.04) | 3m 37s (~$0.25) | 2.21× |
| [zeronsh/zeron](https://github.com/zeronsh/zeron) | Mac iOS (xcodebuild + iPhone simulator), cold | 4m 14s (~$0.11) | 20m 24s (~$1.30) | 4.82× |
| [zeronsh/zeron](https://github.com/zeronsh/zeron) | Mac iOS, warm | 2m 25s (~$0.06) | 8m 39s (~$0.56) | 3.58× |
| [zeronsh/zeron](https://github.com/zeronsh/zeron) | Linux core, cold (`groundbox-4vcpu` vs `ubuntu-24.04`) | 9m 21s | 15m 20s | 1.64× |
| [zeronsh/zeron](https://github.com/zeronsh/zeron) | Linux core, warm | 5m 33s | 11m 22s | 2.05× |
| [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) | Mac, cold (`groundbox-macos-6vcpu` vs `macos-15`) | 12m 38s (~$0.32) | 71m 26s (~$4.46) | 5.65× |
| [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) | Mac, earlier cold pair | 11m 33s | 40m 52s | 3.54× |
| [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) | Mac, warm | 11m 50s (~$0.30) | 43m 54s (~$2.73) | 3.71× |
| [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) | Linux, cold (`groundbox-4vcpu` vs `ubuntu-24.04`) | 6m 44s | 11m 05s | 1.65× |
| [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) | Linux, warm | 6m 26s | 9m 05s | 1.41× |

## What is compared

| Runner | `runs-on` label | Size, as the jobs saw it |
| --- | --- | --- |
| GitHub-hosted, standard Linux runner for private repositories | `ubuntu-latest` | 2 vCPUs, 7.7 GB of memory |
| Groundbox | `groundbox-2vcpu` | 2 vCPUs, 7.8 GB of memory |
| Groundbox | `groundbox-4vcpu` | 4 vCPUs, 15.6 GB of memory |

The comparison is `groundbox-2vcpu` against `ubuntu-latest`: 2 vCPUs against 2 vCPUs. `groundbox-4vcpu` is reported beside them and compared with nothing, because the GitHub plan this repository is on has no 4 vCPU GitHub-hosted runner to put next to it.

The first step of every job prints the vCPU count, memory and CPU model, and the harness reads them back from the job log. GitHub gave us several CPU models over the series; they are listed in the results. Groundbox jobs run in a virtual machine made for the job on a Ryzen 9 9950X3D host, and the guest reports its CPU as "AMD EPYC".

## The ten projects

Each workflow checks the project out at a fixed commit. None of their code is copied into this repository.

| Project | Commit | Job | Cache, set up the same way on every runner |
| --- | --- | --- | --- |
| [Vue core](https://github.com/vuejs/core) (MIT) | [`cbd95955a5`](https://github.com/vuejs/core/commit/cbd95955a5362b44060908f6e28ad447c3031b8a) | TypeScript monorepo (pnpm): install, build every package, unit tests | actions/setup-node, cache: pnpm |
| [react.dev](https://github.com/reactjs/react.dev) (CC-BY-4.0) | [`46a54e0592`](https://github.com/reactjs/react.dev/commit/46a54e0592729712b7640308b53268e84fdc7c9f) | Next.js site: install and production build | actions/setup-node, cache: yarn; actions/cache for .next/cache |
| [pytest](https://github.com/pytest-dev/pytest) (MIT) | [`50234b4e67`](https://github.com/pytest-dev/pytest/commit/50234b4e670064c42a4c29cb6258115a2079ba4c) | Python: pip install, its own test suite under pytest-xdist | actions/setup-python, cache: pip |
| [ripgrep](https://github.com/BurntSushi/ripgrep) (Unlicense) | [`178cc027e2`](https://github.com/BurntSushi/ripgrep/commit/178cc027e283fd965cb72d0a7395b219eada170c) | Rust: release build, then the workspace tests | Swatinem/rust-cache |
| [GitHub CLI](https://github.com/cli/cli) (MIT) | [`0536d5e528`](https://github.com/cli/cli/commit/0536d5e5288458c696ccbeac0e68d87128300069) | Go: module download, unit tests, build | actions/setup-go (its built-in cache) |
| [Spring PetClinic](https://github.com/spring-projects/spring-petclinic) (Apache-2.0) | [`500158f732`](https://github.com/spring-projects/spring-petclinic/commit/500158f732419217507c7656904b8e6aa1bcc0d6) | Java 17 and Maven: ./mvnw verify, with tests that start database containers | actions/setup-java, cache: maven |
| [Example Voting App](https://github.com/dockersamples/example-voting-app) (Apache-2.0) | [`63e9150ca1`](https://github.com/dockersamples/example-voting-app/commit/63e9150ca17af4ed05880d4245e486481f73fcb4) | Docker: three image builds (Python, Node, .NET multi-stage) | docker/build-push-action, cache-from and cache-to type=gha |
| [{fmt}](https://github.com/fmtlib/fmt) (MIT) | [`14ac0d5a9d`](https://github.com/fmtlib/fmt/commit/14ac0d5a9d40aef14f50954069c1e10971abb0b2) | C++: CMake configure, build, ctest | hendrikmuhs/ccache-action |
| [Jekyll](https://github.com/jekyll/jekyll) (MIT) | [`97c3bdc822`](https://github.com/jekyll/jekyll/commit/97c3bdc822df9d5bea4c269b29a28de5a5e29d70) | Ruby: bundle install, Minitest suite, generate and build a site | ruby/setup-ruby, bundler-cache: true |
| [Excalidraw](https://github.com/excalidraw/excalidraw) (MIT) | [`c0a0ca348f`](https://github.com/excalidraw/excalidraw/commit/c0a0ca348faa273c768de839a22df113f997c095) | Web app (yarn): install, format check, lint, typecheck, tests | actions/setup-node, cache: yarn |

The steps are each project's own documented commands or its own CI job, run with stock actions (`actions/checkout`, the `setup-*` actions, `actions/cache`, `docker/build-push-action` and the like). There are no Groundbox actions and no steps that depend on the runner. The only thing that changes between runners is the `runs-on` label, which is a workflow input. The files are in [.github/workflows](.github/workflows).

Actions are referenced by major version tag, so a rerun months later may get a newer release of an action.

## Method

**One job at a time per runner.** The harness starts a job on a runner only after the last job on that runner has finished. The three runners advance side by side, so at most two Groundbox jobs run at once.

**Rounds.** A round runs each project once. Two runs of the same project on the same runner are a whole round apart, not back to back.

**Cold runs.** GitHub Actions caches are scoped to a branch: a job can restore caches saved from its own branch or from the default branch. The default branch of this repository never runs a benchmark job, so it holds no caches. Each cold run goes on a branch made for that run, where no cache exists. There are 3 cold runs per project and runner.

**Warm runs.** The third cold run is the first run on a branch that is then kept, and it fills the cache. The 5 warm runs that follow use that branch, so they restore what the cold run saved.

**What "cold" does not cover.** A cold run has no Actions cache. It does not have an empty machine. GitHub-hosted runners come with tools preinstalled and sit close to GitHub's own services. Groundbox runners also come with tools preinstalled, and Groundbox keeps mirrors of public package registries (npm, PyPI, crates.io, apt, Docker Hub and Go modules) next to its runners, which every job uses without any change to the workflow. Those mirrors were not emptied before cold runs, and a workflow cannot empty them. They are part of what each service gives a job, so they are part of what is measured.

**What is recorded.** After a run finishes, the harness reads the run, its job and the job's steps from the GitHub REST API and writes them to `results/raw`. From those timestamps:

- wait for a runner: the job's `created_at` to its `started_at`
- job time: the job's `started_at` to its `completed_at`, which includes setup and the post steps that save caches
- step time: each step's `started_at` to its `completed_at`

GitHub reports these to the second. Nothing is timed inside the job.

**What is reported.** For each project and runner: the median, the fastest run, the slowest run and the number of runs, cold and warm separately. Never one best run. The ratio is the GitHub-hosted median divided by the Groundbox median: above 1 Groundbox was faster, below 1 it was slower.

**Failures.** A run that fails or is cancelled is kept in `results/raw` with its status and left out of the statistics. The harness tries a failed slot once more and keeps both attempts. `results/summary.md` lists every run that did not succeed.

## Limits

- **One afternoon.** Series `2026-11-16` ran from 22:05 UTC on 16 November 2026 to 02:40 UTC on 17 November. GitHub-hosted runners vary with the time of day, the region and the machine you are given: over this series GitHub gave the jobs six different CPU models (listed in the results). A rerun on another day will differ.
- **Small samples.** Three cold runs and five warm runs per project and runner. The medians are stable enough to show a 2× gap; they are not precise to the second.
- **One Groundbox machine.** All Groundbox jobs ran on one host, which was also serving other customers' jobs at the time. That is the normal state of the service, not an idle machine.
- **2 vCPU only for the comparison.** This repository's GitHub plan has no 4 vCPU GitHub-hosted runner, so `groundbox-4vcpu` is measured and reported with nothing beside it.
- **Wait for a runner.** On Groundbox it depends on how many idle VMs of that size are waiting. In this series `groundbox-4vcpu` waited a median of 1 s and `groundbox-2vcpu` a median of 6 s; GitHub's `ubuntu-latest` waited a median of 2 s.
- **{fmt}, warm, on Groundbox.** `hendrikmuhs/ccache-action` restores with the key `ccache-` and no `restore-keys`, relying on the cache service to match that key as a prefix, as GitHub's does. Groundbox's Actions cache matched the primary key only exactly, so none of the ten warm runs on Groundbox restored the compiler cache and each rebuilt from scratch. The numbers are reported as measured: on warm runs Groundbox was slower than GitHub on this project. The cache was fixed to match the primary key as a prefix too, and {fmt} was measured again on 2026-11-17 (series `2026-11-17-fmt`, `results/summary-2026-11-17-fmt.md`): warm 7 s on Groundbox against 29 s on GitHub, cold 1m 07s against 3m 18s. groundbox.dev/benchmark shows the re-measured {fmt} numbers.
- **Failures.** 243 runs, 240 succeeded. The three that did not were test failures inside the projects' own suites, not runner errors: react.dev's build on GitHub-hosted (a `fetch failed` while prerendering one page), one pytest test timing out on `groundbox-4vcpu` (`test_pdb_unittest_postmortem`) and one Excalidraw clipboard test on GitHub-hosted. Each slot was rerun once and passed; the failed runs are in `results/raw` and are left out of the statistics.
- **Not every cache is equal.** Each project uses the cache its own ecosystem's stock action offers. Some cache more than others (Docker layers save almost everything; pip saves only downloads), which is why warm gains differ by project.

## How to rerun this

You need Node 20 or later, the GitHub CLI (`gh`) logged in, and a GitHub repository in an organisation that has the runners you want to compare.

1. Put a copy of this repository in your organisation. Keep `main` as the default branch and never run these workflows on `main`.
2. Edit `runners.json`: one entry per `runs-on` label, and the pairs to compare. Set `billed_minutes` to true for runners whose minutes GitHub bills you for.
3. Try one job: `node harness/bench.mjs one ripgrep github-2vcpu`. It prints the timings and writes nothing.
4. Run a series: `node harness/bench.mjs series my-series --max-billed-minutes 600`. It takes several hours, because jobs run one at a time per runner. You can stop it and start it again with the same name; finished runs are not repeated.
5. Summarise: `node harness/bench.mjs summarize my-series` writes `results/summary.json` and `results/summary.md`.
6. Tidy up: `node harness/bench.mjs cleanup my-series` deletes the series' branches and their caches.

`node harness/bench.mjs minutes` adds up the billed minutes of every metered job in the repository, each job rounded up to a whole minute.

To move a project to a newer commit, change it in `projects.json` and in the project's workflow file. To add a project, add a workflow with the same two inputs (`runner` and `tag`) and the same `run-name`, and list it in `projects.json`.

If your numbers differ from ours, open an issue and attach your `results/raw` files.

## About Groundbox

[Groundbox](https://groundbox.dev?utm_source=github&utm_medium=readme&utm_campaign=benchmarks) runs CI for GitHub Actions and GitLab CI at 70% less than GitHub runners, billed by the second, and Linux sandboxes for coding agents, on one API key and one bill.

| | |
|---|---|
| [skills](https://github.com/Ground-box/skills) | `ci-tuneup`: an agent skill that makes your GitHub Actions faster and cheaper |
| [setup-build](https://github.com/Ground-box/setup-build) | GitHub Action: Docker builds on a Groundbox builder with a layer cache kept per project |
| [groundbox-integrations](https://github.com/Ground-box/groundbox-integrations) | Groundbox sandboxes for OpenCode, Mastra, Pydantic AI, the OpenAI Agents SDK and more |
