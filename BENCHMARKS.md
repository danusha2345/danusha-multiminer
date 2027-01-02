# danusha Multi-Miner Benchmarks

All numbers below are our own verified hardware measurements with real-time NVML board power (`nvidia-smi`, excluding host CPU).

## 1.3.16 · RTX 3090 Quantus `v61d_ns_r64` paired A–B–B–A

Single RTX 3090 (GPU 0, NVML locked clocks `1350/810 MHz`, `PL 350 W`, core offset `+90 MHz`, bit-exact `--gpu-selftest quantus` PASS).

| Workload | 1.3.15 → 1.3.16 | Watts | Eff (MH/J) | Delta |
|---|---:|---:|---:|---:|
| **Quantus CUDA `v61d_ns_r64` (`sm_86`/`sm_89`)** | **466.63 → 467.58 MH/s** | **155.97 W** | **2.998** | **+0.20%** (+3.38% vs 1.3.14) |

## 1.3.15 · RTX 3090 Quantus `v60b_ns` paired A–B–B–A

Single RTX 3090 (GPU 0, NVML locked clocks `1350/810 MHz`, `PL 350 W`, core offset `+90 MHz`, bit-exact `--gpu-selftest quantus` PASS).

| Workload | 1.3.14 → 1.3.15 | Delta |
|---|---:|---:|
| **Quantus CUDA `v60b_ns` (`sm_86`/`sm_89`)** | **452.29 → 466.58 MH/s** | **+3.16%** |

## 1.3.14 · RTX 3090 Quantus `v59b_ns` paired A–B–B–A

Single RTX 3090 (GPU 0, locked `1350/810 MHz`, `PL 350 W`, `+90 MHz`).

| Workload | 1.3.13 → 1.3.14 | Watts | Eff (MH/J) | Delta |
|---|---:|---:|---:|---:|
| Quantus CUDA `v59b_seq` (`DANUSHA_QUANTUS_NO_NS=1`) | 331.49 → 436.47 MH/s | 150.69 W | 2.896 | +31.67% |
| **Quantus CUDA `v59b_ns`** | **331.49 → 450.60 MH/s** | **152.19 W** | **2.961–3.037** | **+35.93%** |

## 1.3.13 · RTX 3090 & AMD Radeon paired A–B–B–A

| Workload | Device / Clocks | 1.3.12 → 1.3.13 | Delta |
|---|---|---:|---:|
| Quantus OpenCL (`batch=8192`) | AMD Radeon `gfx1036` | 2.642 → **2.854 MH/s** | **+8.0%** |
| NOID OpenCL (`batch=2048`) | AMD Radeon `gfx1036` | **78.93 KH/s** | NEW |
| CFX CUDA `ParAddr` (`0` spills) | RTX 3090 `1200/5001` | 106.989 → **108.067 MH/s** | **+1.01%** |
| NEB CUDA (`--trained-sim`) | RTX 3090 `1350/5001` | 78.38 → **78.82 MH/s** (168.3 W) | **+0.56%** |

## 1.3.8 · Desktop RTX 5090 `--preset perf-watt`

Local Stratum, Ubuntu 22.04, driver `580.95.05`, `13801 MHz` memory.

| Workload | Core target | MH/s off → on | Watts off → on | MH/J gain |
|---|---:|---:|---:|---:|
| CFX (full DAG, epoch 310) | 2100 MHz | 128.49 → 161.91 | 296 → 353 | +5.8% |
| NEB (two sparse models) | 1650 MHz | 113.71 → 134.34 | 236 → 266 | +4.8% |

## Multi-Point Efficiency Sweeps (CUDA 12.8)

### RTX 5090 (`600 W`, drv `580.196.07`)

| Algo | Point | Hashrate | Power | Gross MH/W |
|---|---|---:|---:|---:|
| Quantus | `stock` | 1,761.40 MH/s | 575.04 W | 3.0631 |
| Quantus | **`1500 / 810`** *(best eff)* | **994.79 MH/s** | **251.45 W** | **3.9562** |
| NOID | `stock` | 204.77 MH/s | 575.57 W | 0.3558 |
| NOID | **`1500 / 810`** *(best eff)* | **108.53 MH/s** | **212.45 W** | **0.5109** |
| NEB | `stock` | 137.94 MH/s | 568.63 W | 0.2426 |
| NEB | **`1500 / 810`** *(best eff)* | **82.02 MH/s** | **271.14 W** | **0.3025** |
| CFX | `stock` | 465.12 MH/s | 575.20 W | 0.8086 |
| CFX | **`1800 / stock`** *(best eff)* | **320.65 MH/s** | **341.94 W** | **0.9377** |

### RTX 4090 (`450 W`)

| Algo | Point | Hashrate | Power | Gross MH/W |
|---|---|---:|---:|---:|
| Quantus | `stock` | 999.69 MH/s | 451.03 W | 2.2165 |
| Quantus | **`2100 / 810`** *(best eff)* | **801.93 MH/s** | **243.81 W** | **3.2891** |
| NEB | `stock` | 98.03 MH/s | 450.52 W | 0.2176 |
| NEB | **`2100 / 810`** *(best eff)* | **81.89 MH/s** | **265.68 W** | **0.3082** |
| CFX | `stock` | 350.88 MH/s | 450.59 W | 0.7787 |
