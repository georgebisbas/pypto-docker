# pypto-docker

> [!IMPORTANT]
> **This repository has moved to [huawei-csl/pypto-docker](https://github.com/huawei-csl/pypto-docker)** and is now archived (read-only).
> All history, branches and tags were copied over. Please open issues and PRs there, and update your remotes:
>
> ```bash
> git remote set-url origin https://github.com/huawei-csl/pypto-docker.git
> ```

Dockerfiles, image build scripts, and runtime guidance for the PyPTO / simpler /
pypto-lib / pytorch-hccl-tests stack on Ascend 910B (CANN images) and x86_64 simulation.

> Split out of the [`pypto-tooling`](../pypto-tooling/) umbrella. Construction knowledge and
> incident logs live in `dockerfile_skills/`; NPU/docker debugging in
> `../pypto-tooling/debugging_skills/`; the profiling harness in
> [`../pypto-profiling`](../pypto-profiling/); the MCP server in
> [`../mcp-hw-native-sys`](../mcp-hw-native-sys/).

## Repository Contents

- [README.md](README.md): Repository index and quick usage.
- [Dockerfile.hw-native-sys.cann9.0](Dockerfile.hw-native-sys.cann9.0): Standalone PyPTO image that clones all sources from GitHub at build time.
- [Dockerfile.hw-native-sys.dev.cann9.0](Dockerfile.hw-native-sys.dev.cann9.0): Personal dev layer on top of `pypto3-hw-native-sys:cann9` — your git identity + editable install. See "Personal Dev Setup" below.
- [Dockerfile.simpler.cann9.0](Dockerfile.simpler.cann9.0): Standalone simpler image with pinned commit support and HCCL-safe runtime defaults.
- [Dockerfile.simpler.dev.cann9.0](Dockerfile.simpler.dev.cann9.0): Personal dev layer on top of `simpler-cann9` — your git identity + editable install. See "Personal Dev Setup" below.
- [Dockerfile.pytorch-hccl-tests.cann9.0](Dockerfile.pytorch-hccl-tests.cann9.0): Standalone HCCL micro-benchmark image (`torchrun` + pytorch-hccl-tests fork).
- [Dockerfile.hw-native-sys.sim.ubuntu22.04](Dockerfile.hw-native-sys.sim.ubuntu22.04): Standalone local simulation image for PyPTO (`a2a3sim`/`a5sim`) on x86_64 without NPU devices.
- [Dockerfile.simpler.sim.ubuntu22.04](Dockerfile.simpler.sim.ubuntu22.04): Standalone simpler-only simulation image (`a2a3sim`/`a5sim`) for L3 worker STs without pypto or CANN.
- [Dockerfile.pypto-lib.sim.ubuntu22.04](Dockerfile.pypto-lib.sim.ubuntu22.04): Thin layer on `pypto3-hw-native-sys:sim` with a baked `pypto-lib` checkout for example/model sim smoke tests.
- [Dockerfile.pypto-lib.cann9.0](Dockerfile.pypto-lib.cann9.0): Thin layer on `pypto3-hw-native-sys:cann9` with a baked `pypto-lib` checkout for onboard NPU model runs.
- [Dockerfile.pto-kernels.cann9.0](Dockerfile.pto-kernels.cann9.0): Standalone pto-kernels image (CANN 9.2.1 base; clones `huawei-csl/pto-kernels`) — CA-model simulation, kernel/wheel builds, and real-NPU pytest runs.
- [docker-entrypoint-cann.sh](docker-entrypoint-cann.sh): Runtime helper for workspace/runtime symlink handling.
- [TASK_QUEUE.md](TASK_QUEUE.md): **Working on a shared queue host** — join containers to the NPU card queue (`task-submit`), run tests/distributed jobs under it, pitfalls and troubleshooting.
- [scripts/](scripts/): Image build scripts (`build-npu-images.sh`, `build-sim-images.sh`, `build-npu-dev-images.sh`, `fetch-pull-mains.sh`, `run-simpler-l3-sim.sh`) plus queue helpers (`attach-taskqueue.sh`, `queue-smoke.sh`).

## Purpose of Each File

- [README.md](README.md): Top-level index of the repository, with build commands and runtime guidance.
- [Dockerfile.hw-native-sys.cann9.0](Dockerfile.hw-native-sys.cann9.0): Build a standalone PyPTO image by cloning repositories during build; best for reproducible CI-like setup without local source dependencies.
- [Dockerfile.simpler.cann9.0](Dockerfile.simpler.cann9.0): Build a standalone simpler-only image for runtime and worker validation when pypto is not required.
- [Dockerfile.pytorch-hccl-tests.cann9.0](Dockerfile.pytorch-hccl-tests.cann9.0): Build a standalone HCCL benchmark image for baseline latency/bandwidth/allreduce comparisons (not for pypto/simpler composite tests).
- [Dockerfile.hw-native-sys.sim.ubuntu22.04](Dockerfile.hw-native-sys.sim.ubuntu22.04): Build a standalone simulation-only PyPTO image for local development/testing on CPU-hosted simulators (`a2a3sim`, `a5sim`).
- [Dockerfile.simpler.sim.ubuntu22.04](Dockerfile.simpler.sim.ubuntu22.04): Build a standalone simpler-only simulation image for L3 worker/collective STs on `a2a3sim` without pypto or CANN.
- [Dockerfile.pypto-lib.sim.ubuntu22.04](Dockerfile.pypto-lib.sim.ubuntu22.04): Build a pypto-lib sim image (extends `pypto3-hw-native-sys:sim`) for example/model smoke tests on `a2a3sim`/`a5sim`.
- [Dockerfile.pypto-lib.cann9.0](Dockerfile.pypto-lib.cann9.0): Build a pypto-lib NPU image (extends `pypto3-hw-native-sys:cann9`) for onboard model runs on Ascend 910B.
- [Dockerfile.pto-kernels.cann9.0](Dockerfile.pto-kernels.cann9.0): Build a pto-kernels image from the official CANN base (9.2.1, as its `.gitlab-ci.yml` uses). pto-kernels' simulator is the CANN CA model (`msprof`/`cannsim`/`linked`), so one image serves both NPU-free simulation and onboard runs; the compiled `pto_kernels` wheel is pre-installed, and the tests' kernels are traced under `msprof op simulator`. The `tests/` suite still requires either that simulator wrapper or a real NPU — a plain `python3 -m pytest` has no device (its conftest binds `torch.npu` at import).
- [docker-entrypoint-cann.sh](docker-entrypoint-cann.sh): Runtime helper script that normalizes runtime layout (workspace/runtime symlink behavior) before launching the container command.
- [TASK_QUEUE.md](TASK_QUEUE.md): Verified instructions for running these containers on the shared NPU hosts (`task-submit` queue): what to change vs. the recipes above, queue-joined container setup, test/distributed commands, one-shot host runs, and pitfalls (incl. the libhccl preload trap).

## Recommended Image: `Dockerfile.hw-native-sys.cann9.0`

`Dockerfile.hw-native-sys.cann9.0` is now standalone:

- No local source checkout is required.
- Build works from any directory using stdin input.
- Repositories (`pypto`, `pto-isa`) are cloned during build.
- Key behavior is controlled via build args (`CANN_VERSION`, `INSTALL_PREFIX`, `PYPTO_COMMIT`, `PTO_ISA_COMMIT`).

> **On a shared queue host (`192.168.150.11` / `.12` / `.13`)?** Read [TASK_QUEUE.md](TASK_QUEUE.md)
> first — every card-touching command, including tests inside these containers, must go
> through `task-submit`.

## Build Requirements

All Dockerfiles use BuildKit `--mount=type=cache` for pip/apt so that a
pinned-commit bump (`PYPTO_COMMIT`, `SIMPLER_COMMIT`, ...) doesn't force a
full re-download of unchanged dependencies. Docker 23+ enables BuildKit by
default for `docker build`; on older installs, `export DOCKER_BUILDKIT=1`
first (the `scripts/build-*.sh` wrappers already do this).

## Build Commands

The `scripts/build-npu-images.sh` wrapper builds the usual set; pass `--a5` for
the Ascend 950 / URMA variants (see [Runtime Notes (Ascend 950 / A5,
URMA)](#runtime-notes-ascend-950--a5-urma)).

Build standalone hw-native-sys image (defaults):

```bash
docker build -t pypto3-hw-native-sys:cann9 - < Dockerfile.hw-native-sys.cann9.0
```

Build standalone hw-native-sys image on CANN 9.2 (CANN 9.1+ ships an unrelated
`pypto` package; the Dockerfile prepends the interpreter's site-packages so it
cannot shadow the built one):

```bash
docker build \
  --build-arg CANN_VERSION=9.2.0-beta.1 \
  -t pypto3-hw-native-sys:cann9.2 \
  - < Dockerfile.hw-native-sys.cann9.0
```

Build standalone hw-native-sys image (custom commit/pinning):

```bash
docker build \
  --build-arg PYPTO_COMMIT=91216cdb62fdbccd3ec29eace2fb28a14d3a51c2 \
  --build-arg PTO_ISA_COMMIT=01439aa71c1affc1751d60efa55324978bcfc533 \
  -t pypto3-hw-native-sys:cann9 \
  - < Dockerfile.hw-native-sys.cann9.0
```

Build standalone simpler image (defaults):

```bash
docker build -t simpler-cann9 - < Dockerfile.simpler.cann9.0
```

Build standalone simpler image on CANN 9.2:

```bash
docker build \
  --build-arg CANN_VERSION=9.2.0-beta.1 \
  -t simpler-cann9.2 \
  - < Dockerfile.simpler.cann9.0
```

Build standalone simpler image (custom commit/pinning):

```bash
docker build \
  --build-arg SIMPLER_COMMIT=f7d6a6d81bec7a12373fa1ee3f8ec01941612399 \
  --build-arg PTO_ISA_COMMIT=01439aa71c1affc1751d60efa55324978bcfc533 \
  -t simpler-cann9 \
  - < Dockerfile.simpler.cann9.0
```

Build standalone pytorch-hccl-tests image (defaults):

```bash
docker build -t pytorch-hccl-tests:cann9 - < Dockerfile.pytorch-hccl-tests.cann9.0
```

Build standalone pytorch-hccl-tests image (x86 host / custom ref):

```bash
docker build \
  --build-arg PT_HCCL_INSTALL_TARGET=install-npu-x86 \
  -t pytorch-hccl-tests:cann9 \
  - < Dockerfile.pytorch-hccl-tests.cann9.0
```

> **CI-aligned CANN-image defaults (2026-12-07):** pypto `91216cdb`, PTOAS `v0.79`,
> pto-isa `01439aa7` (both runtimes), simpler `f7d6a6d8`, pto-kernels `d033539a`
> (CANN 9.2.1); CANN 9.0.0 by default, CANN 9.2.0-beta.1 for the `:cann9.2`
> images. The pypto can/sim images derive pto-isa from the pinned runtime's
> `pto_isa.pin`, mirroring the pypto `toolchain` job.
>
> The **simulation** images (`*.sim.ubuntu22.04`) use the same validated PyPTO and
> simpler pins as the CANN images (`91216cdb` / `f7d6a6d8`); their pto-isa pins
> are auto-derived from those checkouts.

Build standalone local simulation image (no NPU required):

```bash
docker build -t pypto3-hw-native-sys:sim -f Dockerfile.hw-native-sys.sim.ubuntu22.04 .
```

Build standalone local simulation image (pinned commits):

```bash
docker build --build-arg PYPTO_COMMIT=91216cdb62fdbccd3ec29eace2fb28a14d3a51c2 --build-arg PTO_ISA_COMMIT=01439aa71c1affc1751d60efa55324978bcfc533 -t pypto3-hw-native-sys:sim -f Dockerfile.hw-native-sys.sim.ubuntu22.04 .
```

Build standalone simpler simulation image (no NPU, no pypto):

```bash
docker build -t simpler-hw-native-sys:sim -f Dockerfile.simpler.sim.ubuntu22.04 .
```

Build standalone simpler simulation image (pinned commits):

```bash
docker build \
  --build-arg SIMPLER_COMMIT=f7d6a6d81bec7a12373fa1ee3f8ec01941612399 \
  --build-arg PTO_ISA_COMMIT=01439aa71c1affc1751d60efa55324978bcfc533 \
  -t simpler-hw-native-sys:sim \
  -f Dockerfile.simpler.sim.ubuntu22.04 .
```

Build pypto-lib simulation image (requires `pypto3-hw-native-sys:sim` base):

```bash
docker build -t pypto3-hw-native-sys:sim -f Dockerfile.hw-native-sys.sim.ubuntu22.04 .
docker build -t pypto-lib-hw-native-sys:sim -f Dockerfile.pypto-lib.sim.ubuntu22.04 .
```

Build pypto-lib simulation image (custom pypto-lib commit):

```bash
docker build \
  --build-arg PYPTO_LIB_COMMIT=7c6e687873ef9b5a3909d1611d7b19ff2b1936e9 \
  -t pypto-lib-hw-native-sys:sim \
  -f Dockerfile.pypto-lib.sim.ubuntu22.04 .
```

## Personal Dev Setup (`.dev.` images)

`Dockerfile.hw-native-sys.dev.cann9.0` and `Dockerfile.simpler.dev.cann9.0`
layer your git identity, an optional fork remote, and an editable install on
top of the base NPU images — `docker run` drops you straight into a
ready-to-hack checkout. Their `ARG` defaults are generic placeholders (no
identity baked in) so the repo stays safe for anyone to build; personalize
them once and it's automatic from then on.

One-time setup, so you never have to export anything by hand again:

```bash
cp scripts/dev-identity.env.example scripts/dev-identity.env
# edit scripts/dev-identity.env with your name/email/fork(s) — this file is
# gitignored and never committed
```

Then, after building the base images (see Build Commands above):

```bash
./scripts/build-npu-dev-images.sh          # both pypto3-dev:cann9 and simpler-dev:cann9
./scripts/build-npu-dev-images.sh pypto    # just one — same for `simpler`
```

`scripts/dev-identity.env` is sourced automatically by
`build-npu-dev-images.sh` if present. See `scripts/dev-identity.env.example`
for the full variable list (`GIT_USER_NAME`, `GIT_USER_EMAIL`,
`PYPTO_FORK_REMOTE_NAME`/`URL`, `SIMPLER_FORK_REMOTE_NAME`/`URL` — the pypto
and simpler fork settings are independent, since they're usually different
GitHub forks). A worked example of one maintainer's own values lives in
`../pypto-tooling/personal_setup.md`.

Run the resulting images with the same flags as the base cann9 images (see
"Runtime Notes (Ascend 910B)" below) — just swap the tag for
`pypto3-dev:cann9` / `simpler-dev:cann9`. On the shared queue hosts, also apply the
"Shared queue hosts" section (queue volume mount + `scripts/attach-taskqueue.sh`) — dev
images join the queue exactly like the base images.

Build pypto-lib NPU image (requires `pypto3-hw-native-sys:cann9` base):

```bash
docker build -t pypto3-hw-native-sys:cann9 - < Dockerfile.hw-native-sys.cann9.0
docker build -t pypto-lib-hw-native-sys:cann9 - < Dockerfile.pypto-lib.cann9.0
```

## Claude Code in containers

The sim images (`Dockerfile.hw-native-sys.sim.ubuntu22.04`,
`Dockerfile.simpler.sim.ubuntu22.04`) and the dev images
(`Dockerfile.hw-native-sys.dev.cann9.0`, `Dockerfile.simpler.dev.cann9.0`) ship
the `claude` CLI. It is installed early (with the system tools in the sim images,
right after `FROM` in the dev images), so bumping pypto/simpler commits reuses the
cached Claude layer instead of reinstalling it. Images built on top of them
(`pypto-lib` sim, `sim.local`, `sim.local-overlay`) inherit it.

- `--build-arg CLAUDE_VERSION=<x.y.z>` pins a version (default `stable`);
  `--build-arg INSTALL_CLAUDE=0` skips it. Auto-update is disabled in the image —
  rebuild with a new `CLAUDE_VERSION` to upgrade (this also rebuilds the layers
  after it, i.e. the pypto/simpler build).
- No credentials are baked in. Authenticate at `docker run` time, either by
  sharing your host login:

  ```bash
  docker run --rm -it -v ~/.claude:/root/.claude -v ~/.claude.json:/root/.claude.json <image>
  ```

  or, on headless/shared hosts, with a long-lived token from `claude setup-token`
  (run once on the host): `-e CLAUDE_CODE_OAUTH_TOKEN=...` (or `-e ANTHROPIC_API_KEY=...`).
  Never pass tokens as `--build-arg` — they end up in the image history.
- Containers run as root; `claude --dangerously-skip-permissions` refuses to run
  as root unless you also pass `-e IS_SANDBOX=1`.

## Runtime Notes (Local Simulation)

This mode is for local CPU-hosted simulator workflows only (`a2a3sim`, `a5sim`):

```bash
docker run --rm -it pypto3-hw-native-sys:sim
```

Inside the container:

```bash
cd /opt/pypto
python -c "import pypto; print('pypto ok')"
which ptoas && ptoas --version

# Unit tests
pytest tests/ut -n auto --maxprocesses 8 -v

# Full ST matrix on simulators (long run)
pytest tests/st -v --forked --platform=a2a3sim,a5sim
```

Optional CI-aligned simulator subset:

```bash
pytest tests/st/runtime/ops/test_assemble.py tests/st/runtime/ops/test_gather.py tests/st/runtime/ops/test_gatherb.py tests/st/runtime/ops/test_mscatter.py tests/st/runtime/ops/test_prelu.py tests/st/runtime/ops/test_random.py tests/st/runtime/ops/test_sels.py tests/st/runtime/ops/test_tri.py tests/st/runtime/framework_and_models/test_qwen3_decode_scope3_mixed.py tests/st/runtime/control_flow/test_dyn_orch_shape.py::TestDynOrchShapeOperations::test_dyn_orch_paged_attention -v --platform=a5sim --forked -k "not TestMscatter"
pytest tests/ut/codegen/test_ptoas_planner_views.py -v -k "tcvt_"
pytest tests/st/runtime/ops/test_cast_saturation.py -v --forked --platform=a2a3sim
pytest tests/st/runtime/cross_core/test_cross_core.py -v --forked --platform=a5sim
pytest tests/st/runtime/cross_core/test_cross_core.py -v --forked --platform=a2a3sim
```

Simulation image scope notes:

- No `--privileged`, no `/dev` mount, and no `/usr/local/Ascend/driver` mount are required.
- Do not use this image for onboard NPU execution (`a2a3`, `a5`); use the CANN-based Dockerfiles instead.

### Sim Dev Iteration Workflow (local code changes)

When iterating on C++/Python code changes, do **not** rebuild the image. Build it once, then bind-mount your workspace and reinstall:

```bash
# One-time: build the sim image (~15-30 min)
docker build -t pypto3-hw-native-sys:sim -f Dockerfile.hw-native-sys.sim.ubuntu22.04 .

# Every code change: mount workspace + pip install -e (~2-5 min)
docker run --rm \
  -v /home/gb4018/workspace/hw-native-sys/pypto:/opt/pypto \
  pypto3-hw-native-sys:sim \
  bash -c "pip install --no-build-isolation -e '/opt/pypto[dev]' 2>&1 | tail -1 && \
           pytest tests/ut/codegen/test_orchestration_codegen.py -v"

# Pre-commit checks (MUST run inside Docker — host may have root-owned cache):
docker run --rm \
  -v /home/gb4018/workspace/hw-native-sys/pypto:/opt/pypto \
  pypto3-hw-native-sys:sim \
  bash -c "ruff check ."

# Full unit test suite (before pushing):
docker run --rm \
  -v /home/gb4018/workspace/hw-native-sys/pypto:/opt/pypto \
  pypto3-hw-native-sys:sim \
  bash -c "pip install --no-build-isolation -e '/opt/pypto[dev]' 2>&1 | tail -1 && \
           pytest tests/ut -n auto --maxprocesses 8 -v"
```

Key rules:
- **Never rebuild the image for code changes** — `-v` mount + `pip install -e` is the iteration loop.
- **Always run ruff inside Docker** — the host `.ruff_cache` gets root-owned from previous Docker runs.
- **Test targeted suites first, then full suite before pushing.**

### Simpler-only simulation (`Dockerfile.simpler.sim.ubuntu22.04`)

```bash
docker run --rm -it --shm-size=8g simpler-hw-native-sys:sim
```

Inside the container:

```bash
cd /opt/simpler
python -c "import simpler; print('simpler ok')"

# L3 distributed/collective STs on a2a3sim (CI-aligned)
/opt/pypto-tooling/scripts/run-simpler-l3-sim.sh distributed
```

Use `--shm-size=8g` on `docker run` when running L3 tests (forked workers + torch shared memory
exhaust default `/dev/shm`). 8g is the current default: the `93f1fc98a` runtime pin needs more
shared memory than `31f9e72e`, and the 4097-element allreduce intrinsic SIGSEGVs in
`share_memory_` at 4g (it passes at 8g).

### pypto-lib simulation (`Dockerfile.pypto-lib.sim.ubuntu22.04`)

```bash
docker run --rm -it --shm-size=8g pypto-lib-hw-native-sys:sim
```

Inside the container:

```bash
cd /opt/pypto-lib
python examples/beginner/hello_world.py -p a2a3sim
python examples/advanced/allreduce.py -p a2a3sim
python models/deepseek_v4_flash_dspark/decode_moe.py -p a2a3 --sim
pytest tests/golden -v
```

Local branch iteration (mount both worktrees; reinstall pypto only when pypto sources change):

```bash
docker run --rm -it --shm-size=8g \
  -v /path/to/pypto:/opt/pypto \
  -v /path/to/pypto-lib:/opt/pypto-lib \
  pypto-lib-hw-native-sys:sim
# inside: pip install --no-build-isolation -e '/opt/pypto[dev]'
```

Distributed sim examples (`allreduce.py`, DeepSeek EP models) need `--shm-size=8g` at `docker run`
time (4g is insufficient with the `93f1fc98a` runtime pin).

Local branch (mount workspace `simpler/`):

```bash
docker run --rm -it --shm-size=8g -v /path/to/simpler:/opt/simpler simpler-hw-native-sys:sim
# inside: pip install --no-build-isolation -e '.[test]'
#         /opt/pypto-tooling/scripts/run-simpler-l3-sim.sh distributed
```

## Runtime Notes (Ascend 910B)

Single-device / non-HCCL run:

```bash
docker run --rm -it \
  --privileged \
  --ipc=host \
  -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi:ro \
  -v /usr/local/Ascend/driver:/usr/local/Ascend/driver:ro \
  -v /dev:/dev \
  pypto3-hw-native-sys:cann9
```

Multi-device distributed / HCCL run (must include `--pid=host`):

```bash
docker run --rm -it \
  --privileged \
  --ipc=host \
  --pid=host \
  --cap-add=SYS_PTRACE \
  --security-opt seccomp=unconfined \
  -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi:ro \
  -v /usr/local/Ascend/driver:/usr/local/Ascend/driver:ro \
  -v /dev:/dev \
  pypto3-hw-native-sys:cann9
```

The same runtime rule applies to `simpler-cann9` and `pytorch-hccl-tests:cann9`: include `--pid=host` for distributed/HCCL workflows.

Before HCCL tests in **pypto** or **simpler** images, set `LD_PRELOAD` (it is **not** baked into the image).
`${CANN_HOME}/arch-linux` is a symlink the image creates to CANN's arch-specific
lib directory (`x86_64-linux` or `aarch64-linux`, per `uname -m`), so the same
command works on either host:

```bash
export LD_PRELOAD=${CANN_HOME}/arch-linux/lib64/libhccl.so   # direct / no-queue runs only
```

> **On a shared queue host, do not export this in your shell before `task-submit`** —
> preloading `libhccl.so` into the task client kills the task instantly (`completed (exit=137)`,
> no log file). Scope it to the submitted command instead:
> `task-submit … --run 'LD_PRELOAD=${CANN_HOME}/arch-linux/lib64/libhccl.so pytest …'`.
> See [TASK_QUEUE.md](TASK_QUEUE.md) pitfall P1.

The **pytorch-hccl-tests** image uses torch HCCL directly and does not need `LD_PRELOAD`; it still requires `--pid=host` for multi-rank NPU collectives.

### Base image selection: 910B vs 950 (A5)

`CANN_VERSION` and `CANN_SOC` pick the base image; `BUILD_TARGETS` picks which
platforms the runtime compiles. Defaults are 910B/a2a3, unchanged.

| Target | base image | build targets |
| ------ | ---------- | ------------- |
| a2a3 (default) | `cann:${CANN_VERSION}-910b-ubuntu22.04-py3.12` | `build_package_a2a3;build_package_sim` |
| A5 / URMA | `cann:9.3.0-beta.1-950-ubuntu22.04-py3.12` | `build_package_a5` |

An A5 image needs **CANN 9.3.0-beta.1 or newer on the 950 line**. Earlier
releases fail, each for its own reason, and both failures are compile-time:

- **9.0.0 / 9.2.0-beta.1 (910b)** — no `HcclChannelAcquireWithConfig`, which the
  URMA provider needs, and no A5 AICore codegen (`dav-c310`). This is why the
  default build list names `a2a3` and `sim` explicitly rather than letting the
  runtime autodetect.
- **9.2.0 (950)** — has the HCCL channel API, the `dav-c310` codegen and the
  `Ascend950*.ini` platform configs, but its `include/hcomm/ccu/ccu_res_defs.h`
  stops at `HCOMM_CCU_RES_TYPE_INSTRUCTION = 6`. simpler's A5 CCU registration
  reads `HCOMM_CCU_RES_TYPE_CASC_CNT` (`ccu_domain_registration_hcomm.cpp:94`,
  from simpler PR #2986), so the build dies with *"'HCOMM_CCU_RES_TYPE_CASC_CNT'
  was not declared in this scope"*. That enumerator first appears on the 9.3.0
  line — hcomm commit `2b5d32c30`, carried by no release tag up to and including
  `v9.2.0`. `ccu_domain_registration_hcomm.h:25` also hardcodes
  `kResourceTypeCount = 8`, so removing the single reference would not help.

Nothing in simpler checks this at configure time: `a5_urma_toolchain_available()`
probes only the HCCL channel API, and `toolchain.py` checks that the CCU headers
*exist*, never their contents. A 9.2.0 SDK therefore passes every check and then
fails at compile. The A5 CI jobs pin no CANN at all — they source whatever
`/usr/local/Ascend/cann/set_env.sh` the self-hosted runner provides.

### Optional extra mounts

The run recipes above mount the minimum: `npu-smi`, the host driver and `/dev`.
Some hosts also carry paths that driver tooling and HCCL RoCE setups expect.
They are **not** needed for single-device runs or for URMA, but adding them
removes "maybe it's a missing mount" from the next host you try:

```bash
-v /usr/local/dcmi:/usr/local/dcmi:ro
-v /etc/hccn.conf:/etc/hccn.conf:ro
-v /etc/ascend_install.info:/etc/ascend_install.info:ro
-v /var/log/npu:/var/log/npu
```

Add each one only if it exists on the host: bind-mounting a missing file makes
docker create an empty **directory** in its place, which breaks whatever reads
it. Check first with `ls -ld /usr/local/dcmi /etc/hccn.conf /etc/ascend_install.info /var/log/npu`.

A mount can only expose what the host already has. If a capability is missing
on the host — UB fabric being the case we hit — no mount brings it back.

Mount only the host driver path at runtime:

```text
/usr/local/Ascend/driver
```

Do not mount /usr/local/Ascend from host, because it can shadow the image's baked CANN version.

### Shared queue hosts (`192.168.150.11` / `.12` / `.13`) — run everything through `task-submit`

These hosts share their NPU cards across users through a per-card lock queue: `task-submit`
grants a card, locks it, and only then runs your command. **Every command that touches a card —
including tests run inside these containers — must go through the queue.** Relative to the
recipes above you add exactly three things:

1. bind-mount the queue volume: `-v /var/lib/taskqueue:/var/lib/taskqueue`,
2. expose the client inside the container: `scripts/attach-taskqueue.sh <container>`,
3. wrap NPU commands: `task-submit --device auto … --run '… $TASK_DEVICE'`.

Copy-paste instructions, verified examples (small ST + 2-card/4-card distributed L3 allreduce)
and the pitfalls that actually bite: **[TASK_QUEUE.md](TASK_QUEUE.md)**. (`:sim` images never
need the queue — simulation uses no card.)

The `RUN` / `COMMANDS INSIDE CONTAINER` blocks in each Dockerfile header show the same commands
in their **direct (unqueued) form** — on a queue host, keep the commands and add the
`task-submit … --run '…'` wrapper around device-touching ones, as in TASK_QUEUE.md.

### HCCL Bandwidth Benchmarks (`pytorch-hccl-tests:cann9`)

OSU-style micro-benchmarks measuring HCCL bandwidth via `torch_npu` directly (no
pypto/simpler). Launch the container with the **multi-device / HCCL run** flags
above (`--pid=host` is mandatory). This image uses torch HCCL and does **not**
need `LD_PRELOAD`.

Sanity-check the runtime first:

```bash
cd /opt/pytorch-hccl-tests
npu-smi info                       # confirm visible chip count
python -c "import torch_npu, torch.distributed as dist; \
  print('torch_npu', torch_npu.__version__); print('hccl', dist.is_hccl_available())"
```

#### Bidirectional bandwidth (`bibw`)

Point-to-point bidirectional bandwidth between two ranks — each rank sends and
receives simultaneously, and the benchmark reports the **aggregate GB/s across
both directions**. It is a 2-rank test (enforced internally), so always use
`--nproc_per_node 2`:

```bash
# direct invocation
torchrun --nnodes 1 --nproc_per_node 2 \
  pytorch_hccl_tests/cli.py --benchmark bibw --device npu

# Makefile shortcut
make bidirectional-bw DEVICE=npu
```

Pin the exact pair of chips to measure a specific link (count must be 2):

```bash
ASCEND_RT_VISIBLE_DEVICES=0,1 torchrun --nnodes 1 --nproc_per_node 2 \
  pytorch_hccl_tests/cli.py --benchmark bibw --device npu
```

Results print per message size as `Size (B)  Bandwidth (GB/s)` and are also
written to a CSV in the working directory, e.g. `osu_bibw_gbps-npu-float16-2.csv`.

Tunables (all optional): `--dtype` (default `float16`; e.g. `float32`,
`bfloat16`), `--min` / `--max` to bound the message-size sweep in bytes,
`--skip` warmup iterations, `--iterations` timed iterations:

```bash
torchrun --nnodes 1 --nproc_per_node 2 \
  pytorch_hccl_tests/cli.py --benchmark bibw --device npu \
  --dtype float32 --min 1024 --max 4194304 --skip 10 --iterations 100
```

For the unidirectional counterpart use `--benchmark bandwidth` (Makefile:
`make bandwidth DEVICE=npu`); both are part of the `make p2p DEVICE=npu` suite.

#### Collective bandwidth (allreduce, allgather, ...)

Collective benchmarks scale with rank count — set `--nproc_per_node` to the
number of chips (start at 2, scale to your visible count):

```bash
torchrun --nnodes 1 --nproc_per_node 4 \
  pytorch_hccl_tests/cli.py --benchmark allreduce --device npu

# Makefile shortcut (canonical OSU-style API)
WORLD_SIZE=4 make allreduce DEVICE=npu
```

> **`WORLD_SIZE` caveat.** The env-prefix form above is the intended API, but it
> only takes effect if the Makefile declares `WORLD_SIZE ?= 2` (conditional).
> Older checkouts use `export WORLD_SIZE = 2`, which **shadows** the env prefix
> (it silently stays at 2) — there, pass it as a make argument instead:
> `make allreduce WORLD_SIZE=4 DEVICE=npu`, or use `make -e`. Fix tracked in
> huawei-csl/pytorch-hccl-tests PR #9.

Enumerate every benchmark and flag in the pinned build (`bibw`, `bandwidth`,
`latency`, `allreduce`, `allgather`, `alltoall`, `broadcast`, `reducescatter`,
`barrier`, ...):

```bash
python pytorch_hccl_tests/cli.py --help
```

A CPU smoke test (`--device cpu`) validates the harness without NPUs but does not
measure NPU bandwidth.

#### Multi-pair bandwidth (`mbw-mr`)

The container ships an **editable** checkout on `master`, so switching branches
takes effect with no reinstall. The multi-pair bandwidth / message-rate
benchmark currently lives on the `feat/osu-mbw-mr` branch (PR #9):

```bash
cd /opt/pytorch-hccl-tests
git checkout feat/osu-mbw-mr
WORLD_SIZE=8 make mbw-mr DEVICE=npu        # world_size//2 concurrent sender/receiver pairs
```

(See the `WORLD_SIZE` caveat above — if the checkout still uses `export
WORLD_SIZE = 2`, pass it as `make mbw-mr WORLD_SIZE=8 …` instead.)

Update this to plain `master` once PR #9 merges.

## Runtime Notes (Ascend 950 / A5, URMA)

Build the A5 images (see the base-image table above for why 9.3 is the default):

```bash
./scripts/build-npu-images.sh --a5            # pypto + simpler
./scripts/build-npu-images.sh --a5 pypto      # just pypto3-hw-native-sys:a5
```

`--a5` implies `CANN_VERSION=9.3.0-beta.1`, `CANN_SOC=950` and
`BUILD_TARGETS=build_package_a5`, tagging `pypto3-hw-native-sys:a5` /
`simpler-a5`. These images build **only** a5 — not a2a3. `pto-kernels` has no A5
variant and is skipped. Any env var still overrides the defaults. The equivalent
direct build:

```bash
docker build --build-arg CANN_VERSION=9.3.0-beta.1 --build-arg CANN_SOC=950 \
  --build-arg BUILD_TARGETS=build_package_a5 \
  -t pypto3-hw-native-sys:a5 - < Dockerfile.hw-native-sys.cann9.0
```

Run (multi-device, as URMA needs):

```bash
docker run --rm -it \
  --privileged --ipc=host --pid=host \
  --cap-add=SYS_PTRACE --security-opt seccomp=unconfined \
  -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi:ro \
  -v /usr/local/Ascend/driver:/usr/local/Ascend/driver:ro \
  -v /dev:/dev \
  pypto3-hw-native-sys:a5
```

Inside the container — gate on silicon **before** taking a card, since a
mislabeled host produces confusing device errors (507018 / 507899):

```bash
cd /opt/pypto/runtime
.claude/skills/onboard-arch-precheck/check.sh a5      # exit 2 = not A5 silicon
mkdir -p outputs/urma/ascend
export ASCEND_PROCESS_LOG_PATH="$PWD/outputs/urma/ascend"
python -m pytest tests/st/a5/tensormap_and_ringbuffer/urma_multi_jetty \
  --platform a5 --device 0,1 --require-pto-isa --pto-session-timeout 1200 -v -s
```

The pypto-level URMA suite lives in the pypto tree, not simpler's, and is what
pypto CI's `onboard-tests-a5-distributed` job runs:

```bash
cd /opt/pypto
python -m pytest tests/st/distributed/test_l3_urma_async.py \
  --platform=a5 --device=0,1 --durations=0 -v
```

**Do not assume devices `0,1` are UB-connected.** On the `npu-a5` CI runner the
allocator picks a connected pair (`task-submit --device auto --device-num 2`,
per `pypto/.github/workflows/ci-a5-distributed.yml`), and that suite skips its
P=4 cases because four-card URMA is not available there. UB connectivity is a
property of specific card pairs, so on a queue host let the allocator choose;
elsewhere, read the topology matrix and pick a pair that shows `UB`.

For reference on what UB-capable A5 hardware looks like: DeepEP-Ascend lists
"Ascend 950 (A5) with UBMEM connectivity and UBC_CTP/URMA channels between the
participating ranks" as a hardware requirement, and its measurements come from
Ascend 950DT in an Atlas 850E supernode using netlayer 1, the supernode's
external Clos network. A PCIe chassis of Ascend950PR add-in cards is a
different product and has no UB fabric.

Device counts: `urma_multi_jetty` needs 2, `urma_concurrent_senders` and
`urma_deferred_completion` need 3. URMA is compiled in by default and RDMA is
OFF by default, so no extra env is required. `LD_PRELOAD` is **not** needed —
that is the HCCL-collectives path, not URMA.

**Check the interconnect first — URMA needs UB links between cards.** This is a
five-second check that can save a 20GB pull and a 15-minute build:

```bash
# the authoritative check — the driver's own UB port state
for i in 0 1 2 3; do echo "NPU $i"; \
  /usr/local/Ascend/driver/tools/hccn_tool -g -ub_connect -i $i; done
npu-smi info -t spod-info -i 0   # SuperPod membership
npu-smi info -t topo             # look for UB in the matrix
```

`hccn_tool -g -ub_connect` is the clearest signal. Healthy UB reports the ports
`UP`; a host with no UB interconnect reports:

```
link status : DOWN
port 4 : INITIAL
port 5 : INITIAL
port 6 : INITIAL
```

`INITIAL` means the port was never trained — nothing is connected to it. The
Ascend 950PR (Atlas 350) card has UB ports and supports 2- and 4-card UB
configurations, so UB-capable silicon in a chassis without the interconnect
looks exactly like this. `npu-smi info -t spod-info` answering "This device does
not support querying spod-info" is the same message from the SuperPod side.

#### Worked example: a PCIe-only A5 host (aisrv05, 2026-11-20)

A full hardware report from a machine that cannot run URMA, as a reference for
what to collect and what the answers look like. Every layer agrees.

| Check | Result |
| ----- | ------ |
| `npu-smi info` | 4× Ascend950PR, driver 25.7.rc1 |
| `npu-smi info -t board -i 0..3` | all identical: board `0x1c`, main board `0x6c(4P)`, PCB A, BOM 1, slots 6–9 |
| `npu-smi info -t topo` | `PIX` between 0↔1 and 2↔3, `PHB` across — no `UB` |
| `npu-smi info -t spod-info` | "This device does not support querying spod-info" |
| `lspci -d 19e5:` | 4 accelerator functions, no UB functions |
| `hccn_tool -g -ub_connect -i 0..3` | `link status: DOWN`, ports 4/5/6 `INITIAL` on every card |
| `hccn_tool -g -serdes -i 0 -u 0 -p 4` | port exists: 4 lanes, FIR taps programmed, **SNR 0** |
| `hccn_tool -g -optical` / `-speed` | `Cmd execute failed!` — no optical cages, so UB here would be copper |
| `/dev/ub*`, `lsmod`, `/lib/modules` | no ubcore/uburma nodes or modules (Ubuntu 22.04, 5.15.0-198-generic) |
| HCCL log | `HcclMainboardId::MAINBOARD_PCIE_STD`; `HcclRankGraphGetLinks` succeeds, `linkNum[2]` |
| pto-isa plog | `rank=0 no UBC_TP/CTP link to peer=1` — same on the 0,1 and 2,3 pairs |

Reading it: the chips **do** carry UB ports and the SerDes is configured, but no
port has a link partner, so HCCL's rank graph reports no UBC_TP/CTP link and
URMA domain allocation aborts with `code -4`. The product-name field differs
between cards (`NA` vs `A310-50-C00MM304A2`) but every other identifier matches,
so that is an unprogrammed EEPROM field, not a hardware difference.

Note the two distinct "UB" stacks, which are easy to conflate:

- **ubcore / uburma + UMDK** — the host-side UB fabric stack, carried by the
  openEuler kernel. Missing here, but *not* what these tests use.
- **Chip-to-chip UB links** (`UBC_TP`/`UB_CTP`) — driven through HCCL and the
  Ascend driver. This is the path the URMA provider takes, and the one that is
  down on this host.

For contrast, the same suites pass on the `npu-a5` CI runner (`238PR-npu-a5-2`,
also x86_64) — `TestUrmaMultiJettyDepth`, `SmallRequests`, `Senders` and
`QueueWrap` on devices `[2, 3]`. `TestUrmaMultiJettyBoundaries` fails there too,
with an unrelated `child teardown: pid … exited with code 1`, so do not use that
case as a first smoke test; prefer `TestUrmaMultiJettyDepth`.

A matrix showing only `PIX` / `PHB` (PCIe paths) with no `UB`, no `/dev/ub*`
nodes and no UB modules means the cards are PCIe-attached with no UB fabric,
and the URMA suites **cannot** pass there — no CANN version, build flag or
`docker run` mount changes it. The failure appears late and obscurely:
`alloc_domain: initialization failed with code -4` in the test output, with the
real reason only in `$ASCEND_PROCESS_LOG_PATH/debug/plog`:

```
[PTO_HOST URMA urma_workspace_manager.hpp] rank=0 no UBC_TP/CTP link to peer=1
[PTO_HOST URMA urma_workspace_channels.hpp] peer=1 has no layer-0 direct link;
  set PTO_URMA_PEER_ROUTE=uplink ... or use the SharedPool layout instead
```

`PTO_URMA_PEER_ROUTE=uplink` only helps where UB uplink ports to a UB switch
exist; on a PCIe-only board it fails identically. `HcclMainboardId::
MAINBOARD_PCIE_STD` in the HCCL log is the same signal. Note those URMA
diagnostics use pto-isa's own logger: they go to the plog file unless you set
`PTO_ISA_SLOG_PRINT_TO_STDOUT=1` (**not** the `ASCEND_*` log variables).

Host prerequisites worth checking before a long pull: `npu-smi info` should
report `Ascend950*`, and all cards should read `Health: OK`. The container
brings its own CANN, so the host's CANN version does not matter; the host
*driver* does, and is mounted read-only from `/usr/local/Ascend/driver`.
