# danusha Multi-Miner 1.3.13

[Русский](README.md) · **English**

NVIDIA GPU miner for Windows and Linux x64. Built-in algorithms include Quantus, NOID, Conflux and NEB. The developer fee is 1% of mining time.

**Download** · [GitHub](https://github.com/danusha2345/danusha-multiminer/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-multiminer/-/releases)

**New in 1.3.13:**
- **CFX:** pipelined parallel lane address generation `ParAddr` (`DANUSHA_CFX_PAR_ADDR=auto|0|1`, `0` spills, `121–128` regs); RTX 3090 (`1200/5001 +90`, A–B–B–A): `106.989` → **`108.067 MH/s` (`+1.01%`)**, peak power `186` → `183.5 W` — enabled by default on `sm_86`.
- **Quantus:** CUDA `mul64_add_two64_red_fast` (`62r / 0 spills`, RTX 3090 `1350/810 +90`: `330.580` → **`331.517 MH/s`, `+0.28%`**); upgraded OpenCL backend for Intel Arc and AMD Radeon (`opencl:1002:gfx1036`, `batch=8192`: `2.642` → **`2.854 MH/s`, `+8.0%`**, `1024/1024` bit-exact). Experimental `DANUSHA_QUANTUS_FAST_V2=1` stays opt-in (`-1.92%`).
- **NOID:** new zero-SDK OpenCL backend (`--backend opencl` / `DANUSHA_NOID_BACKEND=opencl`, including live IPC, pure 32-bit SWAR4 Tower `GF(2^128)`, `512/512` bit-exact and `GENESIS_NONCE=28170` on AMD Radeon `gfx1036`, `78.93 KH/s`); opt-in CUDA 48 KB Split-Pipe `DANUSHA_NOID_LUT3=1` (`2 CTAs/SM`, `64r/0s`; `LUT=1` stays default on RTX 3090: `39.188` vs `35.706 MH/s`).
- **NEB:** `__funnelshift_l/r`, `ev_done` (`DANUSHA_GPU_BLOCKING_WAIT=1`), and coalesced pinned D2H readback (`29.039` → **`29.044 MH/s`, `+0.02%`**, `0` spills).
- **Keryx (legacy simulator):** `__dp4a` + transposed `smem_panel` (`73,856 B` dynamic SMEM, `47r/0 spill`): RTX 3090 `9.740` → **`214.095 H/s` (`+2,098.1%`, 22.0×)**.
- **OpenCL routing:** added `AMD (0x1002)` alongside `Intel (0x8086)` in `gpu-control` and `orchestrator`.

Verify the archive against `SHA256SUMS.txt` before extracting it.

## Quick start

Extract the entire archive. Replace `POOL_URL` with the pool URL including scheme and port, and `WALLET` with your wallet address. Use the first command on Windows and the second on Linux.

```powershell
.\danusha-multiminer.exe -a quantus -o POOL_URL -u WALLET -w rig01
```

```bash
./danusha-multiminer -a quantus -o POOL_URL -u WALLET -w rig01
```

Set `-a` to `quantus`, `noid`, `cfx` or `neb`. Use `--help` for a summary or `--gpu-selftest quantus` for an offline check.

To mine **NEB**, download `neb-datasets.bin` from [NEB releases](https://github.com/SilasEigen/neb/releases) and save it as `bin/neb-datasets.bin`. Check it with `./bin/algo-neb --check-dataset` or `bin\algo-neb.exe --check-dataset`. An absolute path in `DANUSHA_NEB_DATASET` overrides the default. If that path is invalid the worker stops.

**Keryx (KRX)** requires a separate [Keryx Miner](https://github.com/Keryx-Labs/keryx-miner/releases) installation. Its own fees apply. Multi-Miner adds no fee. Replace `KRX_WALLET` with a mainnet Keryx wallet and enter the absolute executable path. Check the configuration first, then remove `--dry-run` to connect.

```bash
./danusha-multiminer -a krx -d 0 -o POOL_URL -u KRX_WALLET --keryx-miner /path/to/keryx-miner --keryx-tier very-light --dry-run
```

## Tuning

- On RTX 3090, try `NOID_CLMAD_THREADS=640` for NOID. Set it before launch and unset it to restore automatic selection. In our tests speed rose 3.7% while efficiency changed by less than 0.4%. Test `NOID_BLOCKING_WAIT=1` separately.
- Set `DANUSHA_POOL_DIAG=1` to match pool submissions and replies by session and request ID. Keep raw logs private.
- `--preset perf-watt` sets the desktop RTX 5090 core to 2100 MHz for CFX or 1650 MHz for the other built-in algorithms. CFX and NEB verify results in parallel with GPU work.
- Use `--eff-tune --eff-tune-max-drop 3` to tune a single algorithm with a 3% speed loss limit.
- Manual controls include `--cclk`, `--mclk`, `--coff`, `--moff` and `--pl`. Manual voltage control via `--vcore-target` is inactive in 1.3.13.

On a desktop RTX 5090, `perf-watt` improved CFX efficiency by 5.8% and NEB by 4.8% in local tests of 1.3.8 at fixed clocks. Board power increased. [Test conditions](BENCHMARKS.md) · [Interactive results](https://danusha2345.github.io/danusha-pearl-miner/#benchmarks)

<details>
<summary><strong>All command-line options and limitations in 1.3.13</strong></summary>

Short and long forms are equivalent. These tables cover launcher options, including those omitted from `--help`.

### Offline diagnostics and tests

Run each command from the extracted directory in PowerShell.

```powershell
.\danusha-multiminer.exe --version
.\danusha-multiminer.exe --help
.\danusha-multiminer.exe --list-algos
.\danusha-multiminer.exe --list-devices
```

On Linux use `./danusha-multiminer` with the same options.

| Option | Purpose |
|---|---|
| `-h`, `--help` | Show the built-in help |
| `-V`, `--version` | Show launcher version |
| `--list-algos` | List installed worker files. Run a self-test to check GPU compatibility |
| `--list-devices` | List detected GPUs for the selected backend |
| `--dry-run` | Preview the plan. No mining, GPU reset, benchmark or self-test is started. Keryx checks arguments and paths |
| `--gpu-selftest ALGO` | Run an offline worker check. Can load the GPU. Keryx checks only the inner PoM v5 witness or runs a simulator |
| `--bench ALGO` | Benchmark a worker via IPC |
| `--gpu-bench` | Benchmark CUDA. Specify the algorithm with `--bench` or `-a`. On Linux, clock controls for a standalone test require one dedicated CUDA GPU. |
| `--duration SEC` | Benchmark length, default 15 s, minimum 1 s |

**Linux CUDA benchmark.** Example for one idle GPU at stock settings.

```bash
./danusha-multiminer --gpu-bench -a quantus -d 0 --duration 30 --cclk 1500
```

Use single values for `--cclk` (300–3600 MHz), `--mclk` (405–20000 MHz) and `--coff` (−500 to +2000 MHz). These are parser limits. Check hardware support first. Do not mix with other manual controls. Requested clock locks return to driver defaults, and the previous P0 offset is restored. To inspect the loaded CFX CUDA library, run `./bin/algo-cfx --cuda-build`.

### Algorithm and devices

| Option | Purpose |
|---|---|
| `-a`, `--algo NAME` | Set explicitly. Built-in choices are `quantus`, `noid`, `cfx` and `neb`. Example dual pair — `quantus+cfx`. NEB mainnet requires `bin/neb-datasets.bin` |
| `-d`, `--devices LIST` | Comma-separated GPU IDs, e.g. `0,2` |
| `--backend NAME` | Use `auto` or `cuda`. The launcher recognizes `hip` and `xmx`, but both archives ship only CUDA libraries |
| `--dual ALGO` | Companion algorithm. This release includes `cfx` for this role |
| `--dual-intensity %` | Primary algorithm's share in dual mode, 10–90%, default 70% |
| `--allow-experimental` | Allow eligible experimental workers. Built-in Keryx remains offline only |

### Clocks, voltage and power

Clocks and offsets take one MHz value or a comma-separated list for multiple GPUs. Support varies by OS, driver and card. Ranges below describe accepted inputs.

| Option | Purpose |
|---|---|
| `--preset MODE` | Select `quiet`, `eco`, `balanced`, `max`, `safe-12v` (also `safe`) or `perf-watt` |
| `--cclk MHz`, `--mclk MHz` | Lock the core and memory clocks respectively |
| `--coff MHz`, `--moff MHz` | Set core and memory offsets respectively |
| `--pl W` | Set the power limit |
| `--power-save LEVEL` | Per-GPU level 0–3. Passed through the environment. The bundled 1.3.12 workers do not read this setting |
| `--force-low-mclk` | Bypass the profile's low memory clock restriction. May reduce speed or stability |
| `--reset-gpus` | To restore stock settings, select a GPU with `-d 0` or all GPUs with `-d all`. Check the selection with `--dry-run` first. An incomplete reset returns an error. |

**perf-watt restrictions.** Desktop RTX 5090, CUDA, single algorithm. Select one card for a GPU benchmark. Only `--cclk` can override clocks or limits. Disable automatic tuning, profit switching, API control and GPU handoff.

### Cooling and monitoring

| Option | Purpose |
|---|---|
| `--fan %` | Fixed fan speed |
| `--fan-eco` | Automatic fan control |
| `--target-temp °C` | Target temperature for automatic fan control |
| `--fan-min %`, `--fan-max %` | Minimum and maximum fan speeds |
| `--max-temp °C` | Temperature threshold for pausing |
| `--watchdog SEC` | Timeout, default 45 s. Positive values below 5 are raised to 5. Zero disables the watchdog |
| `--no-watchdog` | Disable the watchdog |
| `--yield-gpu` | Pause when an external workload is detected |

### Efficiency tuning and profit switching

| Option | Purpose |
|---|---|
| `--eff-tune` | Tune one algorithm for efficiency using NVML telemetry |
| `--eff-tune-max-drop %` | Maximum allowed speed loss, default 3% |
| `--uv-margin MHz` | Core offset margin during tuning, default 30 MHz |
| `--save-profile FILE` | Save verified tuning results to this path |
| `--profit-switch` | Switch by profitability. Set the starting algorithm with `-a` |
| `--profit-quotes-file FILE` | JSON array of `ProfitQuote` entries |
| `--profit-min-gain %` | Minimum gain required to switch, default 5% |
| `--profit-min-dwell SEC` | Minimum time between switches, default 600 s |
| `--elec-cost PRICE` | Electricity cost in USD per kWh, default 0.10 |

### Connection and fee settings

| Option | Purpose |
|---|---|
| `-o`, `--pool URL` | Primary and backup pools. Repeat or use a comma-separated list |
| `-u`, `--wallet VALUE` | Wallet for the main coin |
| `-w`, `--worker NAME` | Worker name |
| `-p`, `--password VALUE` | Pool worker password. Never enter your wallet password |
| `--dual-pool URL` | Pools for the second coin |
| `--dual-wallet VALUE`, `--dual-worker NAME` | Wallet and worker for the second coin |
| `--dual-pass VALUE`, `--dual-password VALUE` | Pool worker password for the second coin |
| `--pool-auto-ping` | Sort failover pools by latency |
| `--proxy URL` | SOCKS5 proxy |
| `--agent STRING` | Client identifier sent to the pool |
| `--tls-insecure` | Weaken TLS certificate validation |
| `--dev-fee-pool URL`, `--dev-fee-wallet VALUE` | Override the pool and wallet during developer fee intervals |
| `--dev-fee-slice-secs SEC` | Fee interval length, 2–120 s, default 10 s |
| `--quiet-dev-fee` | Hide fee switch messages. The fee still applies |

### Web dashboard

| Option | Purpose |
|---|---|
| `--api-port PORT` | HTTP API and dashboard. Disabled at 0 by default. Listens on all IPv4 interfaces when enabled. Restrict external access |
| `--api-control`, `--oc-live` | With the API enabled, allow control commands including GPU setting changes |

### External Keryx

Pool mining requires `-a krx`, `-o`, `-u` and `--keryx-miner`. Optional flags are `-d`, `--dry-run`, `--models-dir` and `--keryx-tier`. Provide one pool with a port and no embedded credentials. Supported schemes are `grpc`, `stratum+tcp`, `stratum+tls` and `stratum+ssl`. By default all visible CUDA GPUs are used. Multi-Miner clock settings do not apply.

| Option | Purpose |
|---|---|
| `--keryx-miner PATH` | Absolute path to a separate Keryx Miner executable |
| `--models-dir DIR` | Existing absolute model directory |
| `--keryx-tier LEVEL` | `very-light`, `light`, `default`, `high`, `very-high`, `ultra`, `very-ultra`, `max`, `very-max` |

### Inactive and legacy options

In normal mining mode 1.3.12 accepts voltage and Fabric settings without applying them to hardware. Automatic tuning with `--eff-tune` runs separately.

| Option | Limitation in 1.3.12 |
|---|---|
| `--vcore-target mV` | Core voltage target. Manual control is inactive |
| `--override-voltage-cap` | Remove the software floor during voltage parsing. Does not change the actual voltage |
| `--xbar-ratio RATIO`, `--fabric-clock-ratio RATIO` | Fabric/XBAR ratio, 0.45–1.00. Not applied |
| `--fabric-min-mv mV` | MSVDD floor, 575–1000 mV. Not applied |
| `--profile FILE` | The launcher accepts the path without loading the profile |
| `--vf-lock-mv mV` | Voltage is not applied. The flag affects compatibility checks and cleanup |
| `--neb-slots LIST` | Legacy NEB slot filter, ignored from block 30420 |
| `--neb-kepler-cclk MHz`, `--neb-kepler-mclk MHz` | Legacy slot 0 core and memory clocks before block 30420 |
| `--neb-tess-cclk MHz`, `--neb-tess-mclk MHz` | Legacy slot 1 core and memory clocks before block 30420 |

</details>
