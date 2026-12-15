# Verified Multi-GPU Benchmarks — `danusha multiminer v1`

**Test Conditions**
- CUDA Toolkit: `CUDA 12.8` (`-cudart static`, `sm_86`, `sm_89`, `sm_120`)
- Self-tests: **5/5** `--gpu-selftest` checks **PASS (`rc=0`)** on every tested GPU (`quantus`, `noid`, `neb`, `cfx`, `keryx`)
- Power Measurement: real-time **NVML** board power (`nvidia-smi` 1s sampling), `Net MH/W = (Hashrate / Power) × 0.99` (accounting for 1% dev fee)

---

## 1. Multi-GPU Linux Verified Benchmarks (Vast.ai Docker, Stock Board Clocks, `v1.0.0`)

| GPU | Arch / Driver | Algo | Hashrate | NVML Power | Gross MH/W | **Net MH/W (1% fee)** | SM / MEM / Temp |
|---|---|---|---:|---:|---:|---:|---|
| **RTX 5090** | `sm_120` / `580.178.04` | **Quantus** | **1137.96 MH/s** | 499.98 W | 2.2760 | **2.2532** | `2582` / `13801` MHz / `49.9°C` |
| **RTX 5090** | `sm_120` / `580.178.04` | **Conflux (`cfx`)** | **238.43 MH/s** | 500.00 W | 0.4769 | **0.4721** | `2629` / `13801` MHz / `52.2°C` |
| **RTX 5090** | `sm_120` / `580.178.04` | **NEB v2 (`KEP1`)** | **95.95 MH/s** | 499.99 W | 0.1919 | **0.1900** | `2434` / `13801` MHz / `52.8°C` |
| **RTX 5090** | `sm_120` / `580.178.04` | **NOID (`poseidon2b`)** | **39.14 MH/s** | 441.48 W | 0.0887 | **0.0878** | `2916` / `13801` MHz / `53.8°C` |
| **RTX 5090** | `sm_120` / `580.178.04` | **Keryx (`keryx_pom`)** | **21.24 H/s** | 141.23 W | — | — | `2936` / `13819` MHz / `42.5°C` |
| **RTX 4090** | `sm_89` / `595.91.07` | **Quantus** | **821.39 MH/s** | 300.02 W | 2.7378 | **2.7104** | `2259` / `10251` MHz / `61.7°C` |
| **RTX 4090** | `sm_89` / `595.91.07` | **Conflux (`cfx`)** | **161.38 MH/s** | 300.56 W | 0.5369 | **0.5316** | `2368` / `10251` MHz / `62.8°C` |
| **RTX 4090** | `sm_89` / `595.91.07` | **NEB v2 (`KEP1`)** | **61.11 MH/s** | 300.06 W | 0.2036 | **0.2016** | `2113` / `10251` MHz / `62.0°C` |
| **RTX 4090** | `sm_89` / `595.91.07` | **NOID (`poseidon2b`)** | **25.00 MH/s** | 252.76 W | 0.0989 | **0.0979** | `2715` / `10251` MHz / `60.9°C` |
| **RTX 4090** | `sm_89` / `595.91.07` | **Keryx (`keryx_pom`)** | **19.50 H/s** | 100.80 W | — | — | `2715` / `10251` MHz / `50.7°C` |
| **RTX 4070 Ti SUPER** | `sm_89` / `595.91.07` | **Quantus** | **498.17 MH/s** | 220.29 W | 2.2614 | **2.2388** | `2648` / `10251` MHz / `49.1°C` |
| **RTX 4070 Ti SUPER** | `sm_89` / `595.91.07` | **Conflux (`cfx`)** | **96.30 MH/s** | 220.20 W | 0.4373 | **0.4330** | `2708` / `10251` MHz / `49.5°C` |
| **RTX 4070 Ti SUPER** | `sm_89` / `595.91.07` | **NEB v2 (`KEP1`)** | **40.16 MH/s** | 220.11 W | 0.1824 | **0.1806** | `2511` / `10251` MHz / `47.9°C` |
| **RTX 4070 Ti SUPER** | `sm_89` / `595.91.07` | **NOID (`poseidon2b`)** | **13.62 MH/s** | 166.21 W | 0.0819 | **0.0811** | `2880` / `10251` MHz / `44.5°C` |
| **RTX 4070 Ti SUPER** | `sm_89` / `595.91.07` | **Keryx (`keryx_pom`)** | **20.90 H/s** | 86.80 W | — | — | `2895` / `10251` MHz / `34.2°C` |

---

## 2. Clean Verified Windows `RTX 3090` GPU 0 (`v1.1.0` Stock + Eco `-lmc 405 -lgc 1500`)

| Algo | Mode & Clocks | Verified Rate | NVML Power | Gross MH/W | **Net MH/W (1% fee)** | Temp | Notes |
|---|---|---:|---:|---:|---:|---:|---|
| **Quantus** (`quantus`) | **Stock** (`1678 / 9501 MHz`, `72.8°C`) | **400.70 MH/s** *(v1.0.0 cooled `405.28`)* | 338.62 W | `1.1833` | `1.1715` | `72.8°C` | `+1.75%` higher MH/s per MHz (`reduce96_fast` + fused terminal RC) |
| **Quantus** (`quantus`) | **Eco** (`-lmc 405 -lgc 1500`) | **355.30 MH/s** *(peak `355.09 @ 179.92 W`)* | **183.43 W** | **`1.9370`** | **`1.9176`** *(`1.9539`)* | `54.4°C` | **#1 Efficiency**: Beats BzMiner (`1.8990` Net) & WildRig (`1.7731` Gross) |
| **Conflux** (`cfx_octopus`) | **Stock** (`1800 / 9501 MHz`) | **79.84 MH/s** | **348.07 W** | **`0.2294`** | **`0.2271`** | `64.4°C` | 2-stage `MultiEval` + `Chase`, `c_keccak_rc` const cache, `0` spills (`80.1%` of WildRig) |
| **NEB v2** (`neb_v2`, mainnet `KEP1`) | **Stock** (`1669 / 9501 MHz`) | **32.11 MH/s** | **345.17 W** | **`0.0930`** | **`0.0921`** | `62.0°C` | 4-bit nibble `m16n8k16` MMA (`+4.9%`, beats FreeForGem `31.23 MH/s`) |
| **NEB v2** (`neb_v2`, mainnet `KEP1`) | **Eco** (`-lmc 405 -lgc 1500`) | **8.66 MH/s** | **106.26 W** | **`0.0815`** | **`0.0807`** | `49.2°C` | `+13.6%` speedup & `+15.8%` Net MH/W vs `v1.0.0` |
| **NOID** (`noid_poseidon2b`) | **Stock** (`1929 / 9501 MHz`) | **17.06 MH/s** | **314.91 W** | **`0.0542`** | **`0.0536`** | `68.1°C` | 4-lane SoA-SMEM bit-slice, 256 nonces/warp (`+40.0%` vs `v1.0.0`, `168` regs, `0` spills) |
| **NOID** (`noid_poseidon2b`) | **Eco** (`-lmc 405 -lgc 1500`) | **13.20 MH/s** | **111.76 W** | **`0.1181`** | **`0.1169`** | `49.9°C` | `+32.4%` speedup & `+30.8%` Net MH/W vs `v1.0.0`; `-192.4 W` vs WildRig Stock |
| **Keryx** (`keryx_pom`) | **Stock** (`1980 / 9501 MHz`) | **14.28 H/s** | **179.03 W** | `0.0798 H/W` | `0.0790 H/W` | `54.0°C` | End-to-end CUDA PoM walk verified |

---

## 3. Competitor Reference (`RTX 3090` Stock, Same Test Bench)

| Miner | Algo | Dev Fee | Hashrate | NVML Power | Gross MH/W | Net MH/W |
|---|---|---:|---:|---:|---:|---:|
| **WildRig Multi `1.0.13`** | `quantus` | 0% | `565.18 MH/s` | `318.76 W` | `1.7731` | `1.7731` |
| **BzMiner `v100.97`** | `quantus` | 2% | `528.83 MH/s` | `272.90 W` | `1.9378` | `1.8990` |
| **WildRig Multi `1.0.13`** | `octopus` (`cfx`) | 0% | `99.67 MH/s` | `354.38 W` | `0.2812` | `0.2812` |
| **BzMiner `v100.97`** | `nebhash` (`KEP1`) | 1% | `145.64 MH/s` | `259.52 W` | `0.5612` | `0.5556` |
| **FreeForGem `1.8.14`** | `nebhash` (`KEP1`) | 0% | `31.23 MH/s` | `333.88 W` | `0.0935` | `0.0935` |
| **WildRig Multi `1.0.13`** | `poseidon2b` (`noid`) | 0% | `75.37 MH/s` | `304.20 W` | `0.2478` | `0.2478` |
