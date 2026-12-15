# Verified Multi-GPU Benchmarks — `danusha multiminer v1`

**Test Conditions**
- CUDA Toolkit: `CUDA 12.8` (`-cudart static`, `sm_86`, `sm_89`, `sm_120`)
- Self-tests: **5/5** `--gpu-selftest` checks **PASS (`rc=0`)** on every tested GPU (`quantus`, `noid`, `neb`, `cfx`, `keryx`)
- Power Measurement: real-time **NVML** board power (`nvidia-smi` 1s sampling), `Net MH/W = (Hashrate / Power) × 0.99` (accounting for 1% dev fee)

---

## 1. Multi-GPU Linux Verified Benchmarks (Vast.ai Docker, Stock Board Clocks)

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

## 2. Clean Verified Windows `RTX 3090` GPU 0 (Stock + Eco `-lmc 405 -lgc 1500`)

| Algo | Mode & Clocks | Verified Rate | NVML Power | Gross MH/W | **Net MH/W (1% fee)** | Temp | Notes |
|---|---|---:|---:|---:|---:|---:|---|
| **Quantus** (`quantus`) | **Stock** *(cooled `42→79°C` / warm)* | **405.28 MH/s** / `366.51 MH/s` | 348.55 W / `295.04 W` | `1.1628` / `1.2422` | `1.1511` / `1.2298` | `79–80.2°C` | Sustained thermal boost vs warm SM `1526 MHz` |
| **Quantus** (`quantus`) | **Eco** (`-lmc 405 -lgc 1500`) | **350.21 MH/s** | **181.80 W** | **`1.9263`** | **`1.9070`** | `54.0°C` | Beats BzMiner (`1.8990` Net) & WildRig (`1.7731` Gross) |
| **Conflux** (`cfx_octopus`) | **Stock** (`1800 / 9501 MHz`) | **79.52 MH/s** | **348.12 W** | **`0.2284`** | **`0.2261`** | `64.2°C` | 2-stage pipelined `MultiEval` + `Chase` (`79.8%` of WildRig) |
| **NEB v2** (`neb_v2`, mainnet `KEP1`) | **Stock** (`1603 / 9501 MHz`) | **30.62 MH/s** | **346.20 W** | **`0.0885`** | **`0.0876`** | `64.5°C` | INT8 Tensor Core `m16n8k16` (`FreeForGem` parity) |
| **NEB v2** (`neb_v2`, mainnet `KEP1`) | **Eco** (`-lmc 405 -lgc 1500`) | **7.62 MH/s** | **108.09 W** | **`0.0705`** | **`0.0697`** | `50.7°C` | `-238.1 W` lower power vs Stock |
| **NOID** (`noid_poseidon2b`) | **Stock** (`1946 / 9501 MHz`) | **12.19 MH/s** | **314.78 W** | **`0.0387`** | **`0.0384`** | `68.3°C` | Zero-SMEM 8-lane bit-slice, 128 nonces/warp (`+39.5%` vs M4) |
| **NOID** (`noid_poseidon2b`) | **Eco** (`-lmc 405 -lgc 1500`) | **9.97 MH/s** | **110.41 W** | **`0.0903`** | **`0.0894`** | `49.9°C` | `+41.0%` speed & `+57.4%` Net MH/W vs M4; `-193.8 W` vs WildRig Stock |
| **Keryx** (`keryx_pom`) | **Stock** (`1980 / 9524 MHz`) | **14.28 H/s** | **179.24 W** | `0.0797 H/W` | `0.0789 H/W` | `53.9°C` | End-to-end CUDA PoM walk verified |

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
