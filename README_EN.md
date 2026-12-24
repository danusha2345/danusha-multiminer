# danusha Multi-Miner

Modular multi-algorithm NVIDIA GPU miner orchestrator + CUDA workers (**Windows x64 + Linux x64**, CUDA 12.8 `-cudart static`: `sm_80` / `sm_86` Ampere, `sm_89` Ada Lovelace, `sm_90` Hopper, `sm_120` Blackwell + `compute_80` PTX, Linux `GLIBC <= 2.34`).

- **Downloads** · [GitHub](https://github.com/danusha2345/danusha-multiminer/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-multiminer/-/releases) | [Русский README](./README.md) | [Benchmarks](./BENCHMARKS.md)
- **Source Code**: closed/private (this public repository hosts documentation, verified benchmarks, and compiled binary releases only).
- **Dev Fee**: 1% across supported algorithms.
- **danusha Pearl Miner** · [GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

---

## What's New in `v1.3.6`

- **Quantus (`quantus`, SM 120 Linux):** embedded `qmb_v52_2x_reg56_noreuse_nomerc.cubin` (`REG:56`, `2x-ILP`, fixed `.reuse` penalty, `npt=1`, `467/467` bit-exact `--gpu-selftest`). On **RTX 5090** (`575 W`, Kryptex): **`1.6412 GH/s` raw / `1.6248 GH/s` net @ `560.97 W`** (**`+39%`** vs `v1.3.4`!). On `sm_80/86/89/90` (and Windows), the proven `v1.3.4` CUDA kernel (`0` spills) is retained.
- **NOID (`poseidon2b`):** **`1.88×–2.26×`** speedup across all 4 GPUs (`100%` bit-exact selftest): RTX 5090 **`182.77 MH/s @ 480 W`** (`+103.5%`), RTX 5080 **`106.99 MH/s @ 302 W`** (`+125.8%`), RTX 4090 **`121.83 MH/s @ 353 W`** (`+88.4%`), RTX 3090 eco **`36.71 MH/s @ 160 W`** (`+91.4%`).
- **NEB (`neb_v2`, post-30420):** beats `BzMiner v101.00` by **`+71%..+285%`** — RTX 5090 **`119.76`** dense / **`295.10 MH/s`** trained-sim, RTX 5080 **`77.66 / 174.63 MH/s`** (vs `45.33`), RTX 4090 **`92.58 / 213.36 MH/s`** (vs `120.76`), RTX 3090 eco **`74.38 MH/s`** (`+26.0%`).
- **Conflux Octopus (`cfx`):** beats `BzMiner v101.00` by **`+24%..+111%`** — RTX 5090 **`418.90 MH/s @ 480 W`** (vs `198.74`), RTX 5080 **`222.47 MH/s @ 302 W`** (vs `123.91`), RTX 4090 **`334.30 MH/s @ 382 W`**, RTX 3090 eco **`115.28 MH/s @ 209.85 W`** (vs `92.81 @ 286.55 W`, **`+69.5%` MH/W**).
- Full measurements and multi-point efficiency curves (root KVM-VM `RTX 5090` / `RTX 4090` + bare-metal `RTX 3090`, Dec 23, 2026) in [BENCHMARKS.md](./BENCHMARKS.md).

### Best Efficiency Points `v1.3.6` (Stock → Tuned)

| GPU (Driver) | Quantus (`quantus`) | NOID (`poseidon2b`) | NEB (`neb_v2`) | CFX (`octopus`) |
| :--- | :--- | :--- | :--- | :--- |
| **RTX 5090** *(VM, `580.196.07`)* | `1761.4 @ 575 W` → `1500/810`: **`994.8 @ 251.5 W`** (**`3.956 MH/W`, `+29.2%`**) | `204.8 @ 575.6 W` → `1500/810`: **`108.5 @ 212.5 W`** (**`0.511 MH/W`, `+43.6%`**) | `137.9 @ 568.6 W` → `1500/810`: **`82.0 @ 271.1 W`** (**`0.303 MH/W`, `+24.7%`**) | `465.1 @ 575.2 W` → `1800`: **`320.7 @ 341.9 W`** (**`0.938 MH/W`, `+16.0%`**) |
| **RTX 4090** *(VM, `535.183.01`)* | `999.7 @ 451 W` → `2100/810`: **`801.9 @ 243.8 W`** (**`3.289 MH/W`, `+48.4%`**) | *(drv `580+`: `121.8 @ 353 W`)* | `98.0 @ 450.5 W` → `2100/810`: **`81.9 @ 265.7 W`** (**`0.308 MH/W`, `+41.6%`**) | `350.9 @ 450.6 W` → `2100`: **`290.3 @ 286.8 W`** (**`1.012 MH/W`, `+30.0%`**) |
| **RTX 3090** *(bare-metal, `621.47`)* | `427.3 @ 349 W` → `1350/810`: **`331.7 @ 148.8 W`** (**`2.229 MH/W`, `+82.1%`**) | `28.4 @ 332.5 W` → `1200/810`: **`18.1 @ 95.3 W`** (**`0.190 MH/W`, `+122.3%`**) | `36.7 @ 348.7 W` → `PL260`: **`32.1 @ 259.2 W`** (`0.124`) / `1350/810`: **`14.3 @ 108.4 W`** (**`0.132`**) | `151.0 @ 348.8 W` → `1350`: **`121.8 @ 231.1 W`** (**`0.527 MH/W`, `+21.8%`**) |

## What’s new in v1.3.4

Quantus uses an updated CUDA kernel on SM 120 GPUs. On a Linux RTX 5090, the updated worker with the throughput profile processed **1.9–4.3% more work per second** than v1.3.3 in paired tests. Results depend on GPU settings and workload. See [measurements](./BENCHMARKS.md).

For frequent job changes, set `DANUSHA_QUANTUS_INTENSITY=75` and `DANUSHA_QUANTUS_BATCH_CAP=6963200` before starting the miner. On a 400 W RTX 5090, median time to complete a small job after switching dropped from 8.66 to 4.65 ms compared with the throughput profile (90 / 13926400). Both profiles sustained about 1054 MH/s.

These optional settings apply to Quantus mining workers launched by the same process. They do not affect the standalone GPU benchmark. Remove both variables to restore the previous defaults.

## What's New in `v1.3.3`

- **NOID (`poseidon2b`, `GF(2^128)`): `+66.5..67.3%` speedup (`0` spills `sm_80..sm_120`):** **`28.79 MH/s @ 331.61W` (`0.0868 MH/W`)** on RTX 3090 and **`95.84 MH/s @ 514.96W` (`0.1861 MH/W`)** on RTX 5090 (`3→4 blk/SM`, `24 KB` SMEM, `−69.2%` SMEM ops).
- **Quantus (`quantus`, Poseidon2-Goldilocks): new record `1,288.56 MH/s` on RTX 5090 & `428.23 MH/s` on RTX 3090** (`62` regs / `8 blk/SM` on `sm_80/86/89`, `94` regs / `0` spills on `sm_120`).
- **NEB (`neb_v2`, hard fork block `30420`):** full post-30420 combined-ticket support (`MAINNET_COMBINED_FROM_HEIGHT = 30420`), fixed critical `LE256` target endianness bug in `target_hex_from_difficulty`, added `INFLIGHT=4` pipelined ring + cached APW state (`60/60` kernels `0` spills `sm_80..sm_120`), **`141.23 MH/s @ 600.55W`** on RTX 5090 and **`35.43 MH/s @ 325.98W`** on RTX 3090.
- **Conflux Octopus (`cfx`, from `v1.3.2`):** bit-exact INT8 Tensor Core `EVAL_TC` (`207.87 MH/s @ 454.3W = 0.458 MH/W` on live 9.5 GB DAG RTX 5090, `117.18 MH/s` on RTX 4090, `99.80 MH/s @ 161.4W` on RTX 3090 `-lgc 1500`).
- **Stratum & CLI Fixes:** dropped phantom `.rig01` suffix on non-Pearl `mining.authorize` when `--worker` is empty (`authorize` matches `submit` verbatim), cleaned Keryx `[EXPERIMENTAL / NON-CONSENSUS SCAFFOLD]` warnings, `118/118` unit tests PASS.

## Changes in 1.3.0

- Quantus sends explicit hexadecimal nonces and targets. GPUs partition the pool range without overlap. Wide nonces preserve the high prefix, which must match at both endpoints.
- NEB implements neb-pool/1 and checks model commitments and the mainnet dataset. To use a pool, download [neb-datasets.bin from NEB](https://github.com/SilasEigen/neb/releases/download/v1.2.0/neb-datasets.bin) into `bin/` alongside `algo-neb`. The SHA-256 is `57e22a4b8aacecb2ebae62f76307ddccb04198ed5c4ba15c1dee90ca7a7c2174`. Synthetic data is for tests only.
- Keryx remains experimental. Its tests do not establish consensus compatibility. The benchmarks below describe earlier releases.

## What's New in `v1.2.0`

- **Continuous CUDA Solvers Across All 5 Workers (`algo-quantus`, `algo-noid`, `algo-cfx`, `algo-neb`, `algo-keryx`):** continuous async GPU mining loops honoring `--device`, `Pause`/`Resume`/`CancelJob`, CPU share verification, and 1s live hashrate telemetry.
- **Full Native Stratum Nonce Widths:** `512-bit` (Quantus), `128-bit` (NOID Poseidon2b + genesis `28170`), `64-bit` `0x` (Conflux Octopus v3.2.0 and Keryx), `32-bit` (NEB v2), strict hex validation, and fractional/large difficulty parsing.
- **Conflux Octopus Consensus & UAF Fix:** fixed per-receiver `mix_idx` selection in `chase_pointer_warp`, synchronized `cfx_octopus_upload_header` host buffers before return, and added **100% bit-exact CPU-vs-GPU parity verification** across M5 and Dual kernels in `--gpu-selftest cfx`.
- **Orchestrator, Dual Mining & Stability:** strict GPU PCI/index validation & dedup (`-d`), pre-flight checks prior to OC mutation, session/`job_gen` staleness isolation, idempotent share ACK accounting, auth rejection gating, live `rate_seq` validation in `--eff-tune`, multi-PID pause-aware watchdog, and active `--dual-pool/wallet/worker/pass`, `--profit-quotes-file`, and `--dev-fee-pool`.
- **Keryx Experimental Gate:** `keryx` is tagged `[EXPERIMENTAL / NON-CONSENSUS SCAFFOLD]` and requires explicit `--allow-experimental`.

---

## Bundled Algorithms (`bin/`)

| Algorithm (`-a`) | Coin | Memory Profile | Worker Binary | Notes |
|---|---|---|---|---|
| `quantus` | **Quantus (QTC)** | `CoreOnly` | `algo-quantus` | 512-bit nonce, custom Goldilocks/Poseidon2 CUDA kernel |
| `cfx` / `cfx_octopus` | **Conflux (CFX)** | `MemoryHard` (`64-bit` nonce) | `algo-cfx` | Octopus v3.2.0 (`64-bit`), 2-stage pipelined `MultiEval` + `Chase` (`0` spills) |
| `neb` / `neb_v2` | **NEB / NebHash v2** | `CoreOnly` | `algo-neb` | 4-bit nibble `mma.sync.aligned.m16n8k16` Tensor Cores + 8-weight SWAR |
| `noid` / `noid_poseidon2b` | **Parano1d (NOID)** | `CoreOnly` | `algo-noid` | 4-lane SoA-SMEM bit-sliced `GF(2^128)`, 256 nonces/warp (`168` regs, `0` spills) |
| `keryx` / `keryx_pom` | **Keryx (KRX)** `[EXPERIMENTAL]` | `VramResidentModel` | `algo-keryx` | `[NON-CONSENSUS SCAFFOLD]` Proof-of-Model (OPoI), requires `--allow-experimental` |

*(The `--list-algos` / `--dual` orchestrator also supports `pearl_v3`, `pearl_v4`, `tari_c29`, and `ergo_autolykos2` if companion workers are placed in `bin/`.)*

---

## Verified Multi-GPU Benchmarks (Windows Dual RTX 3090 + Linux Ada/Blackwell CUDA 12.8)

All tested GPUs passed **5/5 `--gpu-selftest` (`rc=0`)** and live Stratum / Dual E2E (`v1.2.0`), measured with real **NVML** board power (`Net MH/W = (Hashrate / W) × 0.99`). See [BENCHMARKS.md](./BENCHMARKS.md) for detailed metrics and RTX 3090 competitor comparisons.

| GPU (OS / Arch / Version) | Quantus (`quantus`) | Conflux (`cfx`) | NEB v2 (`KEP1`) | NOID (`poseidon2b`) | Keryx (`keryx_pom`, scaffold) |
|---|---|---|---|---|---|
| **RTX 5060 Ti 16 GB** *(Linux `sm_120`, Stock, `v1.2.0`)* | **291.98 MH/s** @ 164.76 W (`1.754` Net MH/W) | **53.42 MH/s** @ 148.76 W (`0.355` Net MH/W) | **29.27 MH/s** @ 180.03 W (`0.161` Net MH/W) | **7.10 MH/s** @ 86.22 W (`0.081` Net MH/W) | **20.39 H/s** @ 56.49 W |
| **RTX 4070 12 GB** *(Linux `sm_89`, Stock, `v1.2.0`)* | **360.90 MH/s** @ 198.40 W (`1.801` Net MH/W) | **66.64 MH/s** @ 179.93 W (`0.367` Net MH/W) | **26.57 MH/s** @ 192.89 W (`0.136` Net MH/W) | **13.59 MH/s** @ 106.07 W (`0.127` Net MH/W) | **19.76 H/s** @ 56.79 W |
| **RTX 3090 GPU 0** *(Win `sm_86`, Stock, `v1.2.0` bench; Dual live `821.50 MH/s`)* | **414.59 MH/s** *(Eco `406.86 MH/s`)* | **73.47 MH/s** | **28.92 MH/s** | **16.95 MH/s** | **13.98 H/s** |
| **RTX 5090** *(Linux `sm_120`, Stock, `v1.0.0`)* | **1137.96 MH/s** @ 499.98 W (`2.2532` Net MH/W) | **238.43 MH/s** @ 500.00 W (`0.4721` Net MH/W) | **95.95 MH/s** @ 499.99 W (`0.1900` Net MH/W) | **39.14 MH/s** @ 441.48 W (`0.0878` Net MH/W) | **21.24 H/s** @ 141.23 W |
| **RTX 4090** *(Linux `sm_89`, Stock, `v1.0.0`)* | **821.39 MH/s** @ 300.02 W (`2.7104` Net MH/W) | **161.38 MH/s** @ 300.56 W (`0.5316` Net MH/W) | **61.11 MH/s** @ 300.06 W (`0.2016` Net MH/W) | **25.00 MH/s** @ 252.76 W (`0.0979` Net MH/W) | **19.50 H/s** @ 100.80 W |
| **RTX 4070 Ti SUPER** *(Linux `sm_89`, Stock, `v1.0.0`)* | **498.17 MH/s** @ 220.29 W (`2.2388` Net MH/W) | **96.30 MH/s** @ 220.20 W (`0.4330` Net MH/W) | **40.16 MH/s** @ 220.11 W (`0.1806` Net MH/W) | **13.62 MH/s** @ 166.21 W (`0.0811` Net MH/W) | **20.90 H/s** @ 86.80 W |
| **RTX 3090** *(Win `sm_86`, Stock + NVML, `v1.1.0`)* | **400.70 MH/s** @ 338.62 W (`1.1715` Net MH/W) | **79.84 MH/s** @ 348.07 W (`0.2271` Net MH/W) | **32.11 MH/s** @ 345.17 W (`0.0921` Net MH/W) | **17.06 MH/s** @ 314.91 W (`0.0536` Net MH/W) | **14.28 H/s** @ 179.03 W |
| **RTX 3090** *(Win `sm_86`, Eco `--cclk 1500 --mclk 405`, `v1.1.0`)* | **355.30 MH/s** @ 183.43 W (**`1.9176` Net** / peak **`1.9539` Net** @ 179.92 W) | — | **8.66 MH/s** @ 106.26 W (`0.0807` Net MH/W) | **13.20 MH/s** @ 111.76 W (`0.1169` Net MH/W) | — |

---

## Quick Start

### Windows x64 (`danusha_multiminer-v1.3.6-win-x64.zip`)
```cmd
danusha-multiminer.exe --list-devices
danusha-multiminer.exe --gpu-selftest quantus
danusha-multiminer.exe --bench quantus --gpu-bench --duration 15
danusha-multiminer.exe -a quantus -o <POOL_URL> -u <WALLET> -w rig01 --preset eco
```

### Linux x64 (`danusha_multiminer-v1.3.6-linux-x64.tar.gz`, `GLIBC <= 2.34`)
```bash
tar -xzf danusha_multiminer-v1.3.6-linux-x64.tar.gz
cd danusha-multiminer-linux-x64
./danusha-multiminer --list-devices
./danusha-multiminer --gpu-selftest quantus
./danusha-multiminer --bench quantus --gpu-bench --duration 15
./danusha-multiminer -a quantus -o <POOL_URL> -u <WALLET> -w rig01 --preset eco
```

---

## CLI Reference (`danusha-multiminer 1.3.6`)

- **Algorithms, Dual & Benchmark**: `-a, --algo`, `--dual`, `--dual-intensity`, `--bench`, `--gpu-bench`, `--duration`, `--gpu-selftest`, `--list-algos`, `--allow-experimental`
- **Profitability & Auto-Tuner**: `--profit-switch`, `--profit-quotes-file <PATH>`, `--profit-min-gain <PCT>`, `--profit-min-dwell <S>`, `--elec-cost <USD/KWH>`, `--eff-tune`, `--eff-tune-max-drop <PCT>`
- **Hardware OC & Sub-Floor Rails**: `--preset <quiet|eco|balanced|max|safe-12v>`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, `--vcore-target`, `--xbar-ratio`, `--fabric-min-mv`, `--power-save <0..3>`, `--fan-eco`, `--fan`, `--yield-gpu`, `--max-temp`, `--reset-gpus`, `--dry-run`
- **Network, Dual Pool, Dev Fee & API**: `-o, --pool`, `--pool-auto-ping`, `--proxy`, `-u, --wallet`, `-w, --worker`, `--dual-pool`, `--dual-wallet`, `--dual-worker`, `--dual-pass`, `--dev-fee-pool`, `--api-port`, `--api-control`, `--list-devices`
