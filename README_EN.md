# danusha multiminer v1

Modular multi-algorithm NVIDIA GPU miner orchestrator + CUDA workers (`CUDA 12.8`: `sm_86` Ampere, `sm_89` Ada Lovelace, `sm_120` Blackwell).

- **Binary Releases**: [Releases (`v1.0.0`)](https://github.com/danusha2345/danusha-multiminer/releases)
- **Source Code**: closed/private (this public repository hosts documentation, verified benchmarks, and compiled binary releases only).
- **Dev fee**: **1%**
- **Dedicated Pearl miner (`pearl_v3` / `pearl_v4`)**: [danusha-pearl-miner](https://github.com/danusha2345/danusha-pearl-miner)

---

## Bundled Algorithms (`bin/`)

| Algorithm (`-a`) | Coin | Memory Profile | Worker Binary | Notes |
|---|---|---|---|---|
| `quantus` | **Quantus (QTC)** | `CoreOnly` | `algo-quantus.exe` | 512-bit nonce, custom Goldilocks/Poseidon2 CUDA kernel |
| `cfx` / `cfx_octopus` | **Conflux (CFX)** | `MemoryHard` (`64-bit` nonce) | `algo-cfx.exe` | Octopus v3.2.0 (`64-bit`), 2-stage pipelined `MultiEval` + `Chase` |
| `neb` / `neb_v2` | **NEB / NebHash v2** | `CoreOnly` | `algo-neb.exe` | INT8 Tensor Cores (`mma.sync.aligned.m16n8k16`), pre/post-30420 support |
| `noid` / `noid_poseidon2b` | **Parano1d (NOID)** | `CoreOnly` | `algo-noid.exe` | Zero-SMEM 8-lane bit-sliced `GF(2^128)` tower-basis, 128 nonces/warp |
| `keryx` / `keryx_pom` | **Keryx (KRX)** | `VramResidentModel` | `algo-keryx.exe` | Proof-of-Model (OPoI) + VRAM tiering |

*(The `--list-algos` / `--dual` orchestrator also supports `pearl_v3`, `pearl_v4`, `tari_c29`, and `ergo_autolykos2` if companion workers are placed in `bin/`.)*

---

## Verified Benchmarks (`NVIDIA GeForce RTX 3090`, GPU 0, CUDA 12.8)

All runs executed on an idle RTX 3090 (`0%` background utilization), measured with real **NVML** board power, and verified with **5/5 `--gpu-selftest` PASS (`rc=0`)**. See [BENCHMARKS.md](./BENCHMARKS.md) for competitor tables.

| Algorithm | Mode | Hashrate | NVML Power | Net Eff. (after 1% fee) | Competitor Context (RTX 3090) |
|---|---|---:|---:|---:|---|
| **Quantus** (`quantus`) | **Eco** (`--cclk 1500 --mclk 405`) | **350.21 MH/s** | **181.80 W** | **`1.9070` MH/W** | Beats `BzMiner v100.97` (`1.8990` Net @ `272.9 W`) at **91.1 W less** & `WildRig 1.0.13` (`1.7731` Gross @ `318.8 W`) |
| **Quantus** (`quantus`) | **Stock** *(cooled `42→79°C` / warm `80.2°C`)* | **405.28 MH/s** / *366.51 MH/s* | 348.55 W / *295.04 W* | `1.1511` / `1.2298` MH/W | `WildRig 1.0.13`: `565.18 MH/s @ 318.76 W`, `BzMiner`: `528.83 MH/s @ 272.90 W` |
| **Conflux** (`cfx`) | **Stock** | **79.52 MH/s** | **348.12 W** | **`0.2261` MH/W** | **79.8%** of `WildRig 1.0.13` (`99.67 MH/s @ 354.38 W`) |
| **NEB v2** (`neb`, `KEP1`) | **Stock** | **30.62 MH/s** | **346.20 W** | **`0.0876` MH/W** | Matches `FreeForGem 1.8.14` (`31.23 MH/s @ 333.88 W`); `BzMiner`: `145.64 MH/s @ 259.52 W` |
| **NEB v2** (`neb`) | **Eco** (`--cclk 1500 --mclk 405`) | **7.62 MH/s** | **108.09 W** | **`0.0697` MH/W** | `-238 W` board power reduction vs Stock |
| **NOID** (`noid`) | **Stock** | **12.19 MH/s** | **314.78 W** | **`0.0384` MH/W** | `WildRig 1.0.13`: `75.37 MH/s @ 304.20 W` |
| **NOID** (`noid`) | **Eco** (`--cclk 1500 --mclk 405`) | **9.97 MH/s** | **110.41 W** | **`0.0894` MH/W** | **193.8 W less power** than `WildRig` Stock |
| **Keryx** (`keryx`) | **Stock** | **14.28 H/s** | **179.24 W** | `SM 1980 MHz` | End-to-end CUDA verified (`--gpu-selftest PASS`) |

---

## Quick Start (Windows x64)

1. Download `danusha_multiminer-v1.0.0-win-x64.zip` from [Releases](https://github.com/danusha2345/danusha-multiminer/releases) and extract it (preserving `danusha-multiminer.exe` alongside `bin\` containing `algo-*.exe` and `algo_*_cuda.dll`).
2. Verify GPUs, run kernel self-tests, or benchmark offline:
   ```cmd
   danusha-multiminer.exe --list-devices
   danusha-multiminer.exe --list-algos
   danusha-multiminer.exe --gpu-selftest quantus
   danusha-multiminer.exe --bench quantus --gpu-bench --duration 15
   ```
3. Edit and run one of the bundled `start-*.bat` templates or invoke directly:
   ```cmd
   danusha-multiminer.exe -a quantus -o <POOL_URL> -u <WALLET> -w rig01 --preset eco
   ```

---

## CLI Reference (`danusha-multiminer 0.2.0`)

- **Algorithms & Benchmark**: `-a, --algo`, `--dual`, `--dual-intensity`, `--bench`, `--gpu-bench`, `--duration`, `--gpu-selftest`, `--list-algos`
- **Profitability & Auto-Tuner**: `--profit-switch`, `--profit-min-gain <PCT>`, `--profit-min-dwell <S>`, `--elec-cost <USD/KWH>`, `--eff-tune`, `--eff-tune-max-drop <PCT>`
- **Hardware OC & Sub-Floor Rails**: `--preset <quiet|eco|balanced|max|safe-12v>`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, `--vcore-target`, `--xbar-ratio`, `--fabric-min-mv`, `--power-save <0..3>`, `--fan-eco`, `--fan`, `--yield-gpu`, `--max-temp`, `--reset-gpus`, `--dry-run`
- **Network & API**: `-o, --pool`, `--pool-auto-ping`, `--proxy`, `-u, --wallet`, `-w, --worker`, `--api-port`, `--api-control`, `--list-devices`
