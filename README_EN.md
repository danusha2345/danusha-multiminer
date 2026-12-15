# danusha multiminer v1

Modular multi-algorithm NVIDIA GPU miner orchestrator + CUDA workers (**Windows x64 + Linux x64**, CUDA 12.8 `-cudart static`: `sm_86` Ampere, `sm_89` Ada Lovelace, `sm_120` Blackwell, Linux `GLIBC <= 2.34`).

- **Binary Releases**: [Releases (`v1.0.0`)](https://github.com/danusha2345/danusha-multiminer/releases)
- **Source Code**: closed/private (this public repository hosts documentation, verified benchmarks, and compiled binary releases only).
- **Dev fee**: **1%**
- **Dedicated Pearl miner (`pearl_v3` / `pearl_v4`)**: [danusha-pearl-miner](https://github.com/danusha2345/danusha-pearl-miner)

---

## Bundled Algorithms (`bin/`)

| Algorithm (`-a`) | Coin | Memory Profile | Worker Binary | Notes |
|---|---|---|---|---|
| `quantus` | **Quantus (QTC)** | `CoreOnly` | `algo-quantus` | 512-bit nonce, custom Goldilocks/Poseidon2 CUDA kernel |
| `cfx` / `cfx_octopus` | **Conflux (CFX)** | `MemoryHard` (`64-bit` nonce) | `algo-cfx` | Octopus v3.2.0 (`64-bit`), 2-stage pipelined `MultiEval` + `Chase` |
| `neb` / `neb_v2` | **NEB / NebHash v2** | `CoreOnly` | `algo-neb` | INT8 Tensor Cores (`mma.sync.aligned.m16n8k16`), pre/post-30420 support |
| `noid` / `noid_poseidon2b` | **Parano1d (NOID)** | `CoreOnly` | `algo-noid` | Zero-SMEM 8-lane bit-sliced `GF(2^128)` tower-basis, 128 nonces/warp |
| `keryx` / `keryx_pom` | **Keryx (KRX)** | `VramResidentModel` | `algo-keryx` | Proof-of-Model (OPoI) + VRAM tiering |

*(The `--list-algos` / `--dual` orchestrator also supports `pearl_v3`, `pearl_v4`, `tari_c29`, and `ergo_autolykos2` if companion workers are placed in `bin/`.)*

---

## Verified Multi-GPU Benchmarks (Windows RTX 3090 + Linux Vast.ai CUDA 12.8)

All 4 GPUs passed **5/5 `--gpu-selftest` (`rc=0`)**, measured with real **NVML** board power (`Net MH/W = (Hashrate / W) × 0.99`). See [BENCHMARKS.md](./BENCHMARKS.md) for detailed metrics and RTX 3090 competitor comparisons.

| GPU (OS / Arch) | Quantus (`quantus`) | Conflux (`cfx`) | NEB v2 (`KEP1`) | NOID (`poseidon2b`) | Keryx (`keryx_pom`) |
|---|---|---|---|---|---|
| **RTX 5090** *(Linux `sm_120`, Stock)* | **1137.96 MH/s** @ 499.98 W (`2.2532` Net MH/W) | **238.43 MH/s** @ 500.00 W (`0.4721` Net MH/W) | **95.95 MH/s** @ 499.99 W (`0.1900` Net MH/W) | **39.14 MH/s** @ 441.48 W (`0.0878` Net MH/W) | **21.24 H/s** @ 141.23 W |
| **RTX 4090** *(Linux `sm_89`, Stock)* | **821.39 MH/s** @ 300.02 W (`2.7104` Net MH/W) | **161.38 MH/s** @ 300.56 W (`0.5316` Net MH/W) | **61.11 MH/s** @ 300.06 W (`0.2016` Net MH/W) | **25.00 MH/s** @ 252.76 W (`0.0979` Net MH/W) | **19.50 H/s** @ 100.80 W |
| **RTX 4070 Ti SUPER** *(Linux `sm_89`, Stock)* | **498.17 MH/s** @ 220.29 W (`2.2388` Net MH/W) | **96.30 MH/s** @ 220.20 W (`0.4330` Net MH/W) | **40.16 MH/s** @ 220.11 W (`0.1806` Net MH/W) | **13.62 MH/s** @ 166.21 W (`0.0811` Net MH/W) | **20.90 H/s** @ 86.80 W |
| **RTX 3090** *(Win `sm_86`, Stock)* | **405.28 MH/s** @ 348.55 W *(cooled)* / *366.51 MH/s @ 295.04 W* | **79.52 MH/s** @ 348.12 W (`0.2261` Net MH/W) | **30.62 MH/s** @ 346.20 W (`0.0876` Net MH/W) | **12.19 MH/s** @ 314.78 W (`0.0384` Net MH/W) | **14.28 H/s** @ 179.24 W |
| **RTX 3090** *(Win `sm_86`, Eco `--cclk 1500 --mclk 405`)* | **350.21 MH/s** @ 181.80 W (**`1.9070` Net MH/W**) | — | **7.62 MH/s** @ 108.09 W (`0.0697` Net MH/W) | **9.97 MH/s** @ 110.41 W (`0.0894` Net MH/W) | — |

---

## Quick Start

### Windows x64 (`danusha_multiminer-v1.0.0-win-x64.zip`)
```cmd
danusha-multiminer.exe --list-devices
danusha-multiminer.exe --gpu-selftest quantus
danusha-multiminer.exe --bench quantus --gpu-bench --duration 15
danusha-multiminer.exe -a quantus -o <POOL_URL> -u <WALLET> -w rig01 --preset eco
```

### Linux x64 (`danusha_multiminer-v1.0.0-linux-x64.tar.gz`, `GLIBC <= 2.34`)
```bash
tar -xzf danusha_multiminer-v1.0.0-linux-x64.tar.gz
cd danusha-multiminer-linux-x64
./danusha-multiminer --list-devices
./danusha-multiminer --gpu-selftest quantus
./danusha-multiminer --bench quantus --gpu-bench --duration 15
./danusha-multiminer -a quantus -o <POOL_URL> -u <WALLET> -w rig01 --preset eco
```

---

## CLI Reference (`danusha-multiminer 0.2.0`)

- **Algorithms & Benchmark**: `-a, --algo`, `--dual`, `--dual-intensity`, `--bench`, `--gpu-bench`, `--duration`, `--gpu-selftest`, `--list-algos`
- **Profitability & Auto-Tuner**: `--profit-switch`, `--profit-min-gain <PCT>`, `--profit-min-dwell <S>`, `--elec-cost <USD/KWH>`, `--eff-tune`, `--eff-tune-max-drop <PCT>`
- **Hardware OC & Sub-Floor Rails**: `--preset <quiet|eco|balanced|max|safe-12v>`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, `--vcore-target`, `--xbar-ratio`, `--fabric-min-mv`, `--power-save <0..3>`, `--fan-eco`, `--fan`, `--yield-gpu`, `--max-temp`, `--reset-gpus`, `--dry-run`
- **Network & API**: `-o, --pool`, `--pool-auto-ping`, `--proxy`, `-u, --wallet`, `-w, --worker`, `--api-port`, `--api-control`, `--list-devices`
