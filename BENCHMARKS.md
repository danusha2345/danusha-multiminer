# danusha Multi-Miner benchmarks

## 1.3.14 · January 2 · RTX 3090 Quantus `v59b_ns` paired A–B–B–A checks

Single RTX 3090 (GPU 0, NVML locked clocks `1350/810 MHz`, `PL 350 W`, core offset `+90 MHz`).

| Workload | 1.3.13 → 1.3.14 | Watts | Eff (MH/J) | Delta |
|---|---:|---:|---:|---:|
| Quantus CUDA `v59b_seq` (`DANUSHA_QUANTUS_NO_NS=1`) | 331.49 → 436.47 MH/s | 150.69 W | 2.896 | +31.67% |
| **Quantus CUDA `v59b_ns` (default `sm_86`/`sm_89`)** | **331.49 → 450.60 MH/s** | **152.19 W** | **2.961–3.037** | **+35.93%** |

## 1.3.13 · December 29 · RTX 3090 & AMD Radeon paired A–B–B–A checks

Single RTX 3090 (GPU 0, NVML locked clocks, `PL 350 W`, core offset `+90 MHz`, max temp `63 °C`) and local AMD Radeon (`opencl:1002:gfx1036`).

| Workload | Device / Clocks | 1.3.12 → 1.3.13 | Delta | Decision |
|---|---|---:|---:|---|
| Quantus OpenCL (`batch=8192`) | AMD Radeon `gfx1036` | 2.642 → **2.854 MH/s** | **+8.0%** | Default (`1024/1024`) |
| NOID OpenCL (`batch=2048`) | AMD Radeon `gfx1036` | — → **78.93 KH/s** | NEW | Default (`512/512`, `28170`) |
| Quantus CUDA (`62r/0s`) | RTX 3090 `1350/810` | 330.580 → **331.517 MH/s** | **+0.28%** | Default (`4096/4096`) |
| Quantus CUDA `v2` (`16B spill`) | RTX 3090 `1350/810` | 331.414 → 325.038 MH/s | -1.92% | Opt-in (`FAST_V2=1`) |
| NOID CUDA `LUT=3` (48 KB Split) | RTX 3090 `1350/810` | 39.188 → 35.706 MH/s | -8.88% | Opt-in (`NOID_LUT3=1`) |
| CFX CUDA `ParAddr` (`0` spills) | RTX 3090 `1200/5001` | 106.989 → **108.067 MH/s** | **+1.01%** | Promoted (`sm_86`, 183.5 W) |
| NEB CUDA (`__funnelshift` + D2H) | RTX 3090 `1350/5001` | 29.039 → **29.044 MH/s** | +0.02% | Default (`0` spills) |
| Keryx CUDA `__dp4a` (legacy sim) | RTX 3090 `1350/5001` | 9.740 → **214.095 H/s** | **+2,098.1%** | Default (`47r/0 spill`) |

## 1.3.12 · December 29 · RTX 3090 paired A–B–B–A checks

Single RTX 3090 (GPU 0, `PL 350 W`, core offset `+90 MHz`). Board power excludes host CPU.

| Workload | Clocks (MHz) | 1.3.11 → 1.3.12 | Watts | Eff (MH/J) | Delta |
|---|---|---:|---:|---:|---|
| NEB `--trained-sim` | 1350 / 5001 | 78.38 → **78.82 MH/s** | 169.6 → 168.3 | 0.4621 → **0.4683** | **+0.56% / +1.35% eff** |
| NEB `dense` | 1350 / 5001 | 28.71 → **28.85 MH/s** | 188.4 → 188.3 | 0.1524 → **0.1532** | **+0.50% / +0.54% eff** |
| Quantus `base` vs `INT_ILP=1` | 1350 / 810 | **330.59** vs 328.28 MH/s | 139.7 vs 140.8 | **2.3667** vs 2.3314 | keep `base` default |
| CFX full DAG 311 (`DAG8/ldcs`) | 1200 / 5001 | 54.51 MH/s (`no_alloc` 54.53, `l2_first` 54.52) | 191.2 | 0.2851 | zero runtime-dispatch overhead |

All 11 hardware selftests (including `DANUSHA_NOID_PIPELINE=1` IPC genesis check, `DANUSHA_QUANTUS_INT_ILP=1`, `DANUSHA_NEB_SPARSE_NO_APW=1`, and CFX runtime cache policies) passed bit-exactly.

## December 27 · RTX 3090 pool checks

On Suprnova, the NOID release candidate submitted 73 shares across eight jobs in 154 seconds. All 73 were accepted. The worker reported a median 47.99 MH/s at 1455/810 MHz with a +90 MHz core offset. Average board power under load was 151 W. We used 640 threads and blocking waits. An earlier build had six rejects after a job change. This short run does not establish a long-term rejection rate.

In separate offline tests on two cards, 640 threads improved speed by about 3.7% over 512 at 1455 and 1500 MHz with memory at 810 MHz. Efficiency changed by less than 0.4%. The default stays unchanged.

## December 26 · RTX 3090, 4090 and 5070 Ti

[Interactive measurements](https://danusha2345.github.io/danusha-pearl-miner/#benchmarks) · [GitHub releases](https://github.com/danusha2345/danusha-multiminer/releases) · [GitLab releases](https://gitlab.com/pipecpriam/danusha-multiminer/-/releases)

These development tests cover CFX, Quantus, NEB, NOID and the Keryx walk benchmark. Experimental CUDA builds are labeled separately. They do not predict the speed of the default 1.3.9 binaries. The direct comparisons used a local Stratum fixture with CPU replay. Actual pool results depend on the workload, clocks, voltage curve, power limit and cooling.

## 1.3.8 · Desktop RTX 5090

Local Stratum, Ubuntu 22.04, driver 580.95.05, 13,801 MHz memory. The same build ran with `--preset perf-watt` and with its worker optimizations disabled at matching clocks. Board power excludes the host CPU. Rates come from unique submissions before fees.

| Workload | Core target | MH/s off → on | Watts off → on | MH/J gain |
|---|---:|---:|---:|---:|
| CFX, full DAG, epoch 310 | 2100 MHz | 128.49 → 161.91 | 296 → 353 | +5.8% |
| NEB, two sparse models | 1650 MHz | 113.71 → 134.34 | 236 → 266 | +4.8% |

CFX ran twice per setting in reverse order. NEB ran once per setting with a new job every 8 seconds. CPU replay verified all 12,559 submissions, including warm-up. These short tests measure the preset at a fixed workload. Pool difficulty and job frequency can change the gain.

## Earlier releases

**Test Conditions**
- CUDA Toolkit: `CUDA 12.8` (`-cudart static`, `sm_80`, `sm_86`, `sm_89`, `sm_90`, `sm_120` + `compute_80` PTX)
- Self-tests: **5/5** `--gpu-selftest` checks **PASS (`rc=0`)** on every tested GPU (`quantus`, `noid`, `neb`, `cfx` bit-exact CPU-vs-GPU M5 & Dual parity, `keryx` `[EXPERIMENTAL / NON-CONSENSUS SCAFFOLD]`)
- Power Measurement: real-time **NVML** board power (`nvidia-smi`), `Net MH/W = (Hashrate / Power) × 0.99` (accounting for 1% dev fee)

---

## v1.3.7 · Root-VM & Bare-Metal Multi-Point Efficiency Sweeps (Dec 23, 2026)

All points measured with real `nvidia-smi -pl / -lgc / -lmc` control (`--gpu-bench --duration 10`, RTX 3090 `--duration 12`, 1s NVML power sampling).

### RTX 5090 (Vast.ai root KVM-VM, drv `580.196.07`, `600 W`)

| Algo | Point | Hashrate | Power | Gross MH/W | SM / MEM / Temp |
|---|---|---:|---:|---:|---|
| **Quantus** | `stock` | **1,761.40 MH/s** | 575.04 W | 3.0631 | `2647 / 13801 MHz / 61.0°C` |
| **Quantus** | `pl450` | 1,535.88 MH/s | 450.02 W | 3.4129 | `2304 / 13801 MHz / 57.4°C` |
| **Quantus** | `2400 / 810` | 1,586.03 MH/s | 470.16 W | 3.3734 | `2385 / 810 MHz / 59.2°C` |
| **Quantus** | `2100 / 810` | 1,379.24 MH/s | 380.80 W | 3.6220 | `2077 / 810 MHz / 57.0°C` |
| **Quantus** | `1800 / 810` | 1,192.84 MH/s | 319.79 W | 3.7301 | `1792 / 810 MHz / 55.3°C` |
| **Quantus** | **`1500 / 810`** *(best eff)* | **994.79 MH/s** | **251.45 W** | **3.9562** | `1492 / 810 MHz / 53.0°C` |
| **NOID** | `stock` | **204.77 MH/s** | 575.57 W | 0.3558 | `2821 / 13801 MHz / 62.7°C` |
| **NOID** | `pl450` | 188.69 MH/s | 450.33 W | 0.4190 | `2606 / 13801 MHz / 59.2°C` |
| **NOID** | `2400 / 810` | 172.71 MH/s | 378.08 W | 0.4568 | `2385 / 810 MHz / 58.0°C` |
| **NOID** | `2100 / 810` | 149.85 MH/s | 311.72 W | 0.4807 | `2075 / 810 MHz / 56.0°C` |
| **NOID** | `1800 / 810` | 130.44 MH/s | 263.42 W | 0.4952 | `1792 / 810 MHz / 55.0°C` |
| **NOID** | **`1500 / 810`** *(best eff)* | **108.53 MH/s** | **212.45 W** | **0.5109** | `1492 / 810 MHz / 53.0°C` |
| **NEB** | `stock` | **137.94 MH/s** | 568.63 W | 0.2426 | `2613 / 13801 MHz / 61.9°C` |
| **NEB** | `pl450` | 121.80 MH/s | 448.41 W | 0.2716 | `2136 / 13801 MHz / 58.8°C` |
| **NEB** | `2400 / 810` | 130.11 MH/s | 495.72 W | 0.2625 | `2377 / 810 MHz / 60.9°C` |
| **NEB** | `2100 / 810` | 114.45 MH/s | 412.34 W | 0.2776 | `2070 / 810 MHz / 58.9°C` |
| **NEB** | `1800 / 810` | 98.56 MH/s | 339.61 W | 0.2902 | `1792 / 810 MHz / 57.0°C` |
| **NEB** | **`1500 / 810`** *(best eff)* | **82.02 MH/s** | **271.14 W** | **0.3025** | `1492 / 810 MHz / 55.0°C` |
| **CFX** | `stock` | **465.12 MH/s** | 575.20 W | 0.8086 | `2616 / 13801 MHz / 65.0°C` |
| **CFX** | `pl450` | 399.30 MH/s | 450.04 W | 0.8873 | `2225 / 13801 MHz / 61.4°C` |
| **CFX** | `2400` *(stock mem)* | 425.60 MH/s | 501.69 W | 0.8483 | `2385 / 13801 MHz / 63.4°C` |
| **CFX** | `2100` *(stock mem)* | 371.61 MH/s | 409.94 W | 0.9065 | `2085 / 13801 MHz / 61.0°C` |
| **CFX** | **`1800`** *(best eff)* | **320.65 MH/s** | **341.94 W** | **0.9377** | `1792 / 13801 MHz / 59.0°C` |

### RTX 4090 (Vast.ai root KVM-VM, drv `535.183.01`, `450 W`)

*(Note: `NOID` returned `cudaError=200` on legacy driver `535.183.01`; use driver `570+`/`580+` for CUDA 12.8 PTX — on modern drivers RTX 4090 `NOID` runs at `121.83 MH/s @ 353 W`.)*

| Algo | Point | Hashrate | Power | Gross MH/W | SM / MEM / Temp |
|---|---|---:|---:|---:|---|
| **Quantus** | `stock` | **999.69 MH/s** | 451.03 W | 2.2165 | `2630 / 10251 MHz / 71.2°C` |
| **Quantus** | `pl320` | 887.94 MH/s | 319.87 W | 2.7759 | `2318 / 10251 MHz / 65.4°C` |
| **Quantus** | **`2100 / 810`** *(best eff)* | **801.93 MH/s** | **243.81 W** | **3.2891** | `2100 / 810 MHz / 62.0°C` |
| **Quantus** | `1800 / 810` | 687.36 MH/s | 212.55 W | 3.2339 | `1800 / 810 MHz / 59.9°C` |
| **Quantus** | `1500 / 810` | 572.81 MH/s | 176.92 W | 3.2377 | `1500 / 810 MHz / 57.0°C` |
| **NEB** | `stock` | **98.03 MH/s** | 450.52 W | 0.2176 | `2575 / 10251 MHz / 65.3°C` |
| **NEB** | `pl320` | 87.52 MH/s | 320.32 W | 0.2732 | `2283 / 10251 MHz / 62.8°C` |
| **NEB** | **`2100 / 810`** *(best eff)* | **81.89 MH/s** | **265.68 W** | **0.3082** | `2100 / 810 MHz / 61.1°C` |
| **NEB** | `1800 / 810` | 71.81 MH/s | 235.34 W | 0.3051 | `1800 / 810 MHz / 59.7°C` |
| **NEB** | `1500 / 810` | 63.49 MH/s | 208.60 W | 0.3044 | `1500 / 810 MHz / 57.9°C` |
| **CFX** | `stock` | **350.88 MH/s** | 450.59 W | 0.7787 | `2557 / 10251 MHz / 71.8°C` |
| **CFX** | `pl320` | 309.42 MH/s | 320.05 W | 0.9668 | `2237 / 10251 MHz / 66.0°C` |
| **CFX** | **`2100`** *(best eff)* | **290.32 MH/s** | **286.79 W** | **1.0123** | `2100 / 10251 MHz / 64.3°C` |
| **CFX** | `1800` *(stock mem)* | 249.62 MH/s | 250.55 W | 0.9963 | `1800 / 10251 MHz / 61.9°C` |

### RTX 3090 (Bare-metal Windows GPU 0, drv `621.47`, `350 W`)

| Algo | Point | Hashrate | Power | Gross MH/W | SM / MEM / Temp |
|---|---|---:|---:|---:|---|
| **Quantus** | `stock` | **427.26 MH/s** | 349.01 W | 1.2242 | `1733 / 9501 MHz / 64.5°C` |
| **Quantus** | `pl260` | 375.67 MH/s | 259.22 W | 1.4492 | `1517 / 9501 MHz / 63.0°C` |
| **Quantus** | `pl200` | 299.76 MH/s | 199.83 W | 1.5001 | `1227 / 9501 MHz / 58.4°C` |
| **Quantus** | `1650 / 810` | 405.20 MH/s | 241.89 W | 1.6752 | `1650 / 810 MHz / 64.0°C` |
| **Quantus** | `1500 / 810` | 368.51 MH/s | 188.81 W | 1.9518 | `1500 / 810 MHz / 58.2°C` |
| **Quantus** | **`1350 / 810`** *(best eff)* | **331.67 MH/s** | **148.81 W** | **2.2288** | `1350 / 810 MHz / 54.3°C` |
| **Quantus** | `1200 / 810` | 294.85 MH/s | 132.69 W | 2.2221 | `1200 / 810 MHz / 52.4°C` |
| **NOID** | `stock` | **28.38 MH/s** | 332.47 W | 0.0854 | `1887 / 9501 MHz / 70.9°C` |
| **NOID** | `pl260` | 26.13 MH/s | 257.97 W | 0.1013 | `1722 / 9501 MHz / 69.2°C` |
| **NOID** | `pl200` | 22.89 MH/s | 199.96 W | 0.1145 | `1504 / 9501 MHz / 60.7°C` |
| **NOID** | `1650 / 810` | 24.82 MH/s | 161.35 W | 0.1538 | `1650 / 810 MHz / 55.5°C` |
| **NOID** | `1500 / 810` | 22.60 MH/s | 129.21 W | 0.1749 | `1500 / 810 MHz / 52.1°C` |
| **NOID** | `1350 / 810` | 20.30 MH/s | 107.30 W | 0.1892 | `1350 / 810 MHz / 49.8°C` |
| **NOID** | **`1200 / 810`** *(best eff)* | **18.08 MH/s** | **95.31 W** | **0.1898** | `1200 / 810 MHz / 47.6°C` |
| **NEB** | `stock` | **36.74 MH/s** | 348.68 W | 0.1054 | `1725 / 9501 MHz / 63.8°C` |
| **NEB** | `pl260` | 32.11 MH/s | 259.18 W | 0.1239 | `1442 / 9501 MHz / 64.1°C` |
| **NEB** | `1650 / 810` | 15.13 MH/s | 146.85 W | 0.1030 | `1650 / 810 MHz / 55.6°C` |
| **NEB** | `1500 / 810` | 14.73 MH/s | 124.77 W | 0.1180 | `1500 / 810 MHz / 51.3°C` |
| **NEB** | **`1350 / 810`** *(best eff)* | **14.27 MH/s** | **108.40 W** | **0.1317** | `1350 / 810 MHz / 49.1°C` |
| **CFX** | `stock` | **150.95 MH/s** | 348.81 W | 0.4327 | `1667 / 9501 MHz / 69.2°C` |
| **CFX** | `pl260` | 130.90 MH/s | 259.41 W | 0.5046 | `1442 / 9501 MHz / 68.8°C` |
| **CFX** | `1650` *(stock mem)* | 137.31 MH/s | 300.42 W | 0.4571 | `1492 / 9501 MHz / 80.4°C` |
| **CFX** | `1500` *(stock mem)* | 134.52 MH/s | 279.65 W | 0.4810 | `1500 / 9501 MHz / 75.0°C` |
| **CFX** | **`1350`** *(best eff)* | **121.78 MH/s** | **231.06 W** | **0.5271** | `1350 / 9501 MHz / 65.2°C` |

---

## v1.3.7 · Verified 4-GPU H2H Highlights (Dec 23, 2026)

| GPU | Algo | Hashrate (Raw) | Power | Comparison / Notes |
|---|---|---:|---:|---|
| **RTX 5090** *(Vast.ai, `575 W`, drv `590.48.01`)* | **Quantus** (`v52_reg56` SM120) | **1,641.2 MH/s** *(net `1,624.8`)* | 560.97 W | **`+39%`** vs v1.3.4; `467/467` bit-exact; SRBMiner v3.9.9: `1,974.9` raw / `1,935.4` net @ `574.98 W` |
| **RTX 5090** *(`480 W`)* | **NOID** (`poseidon2b`) | **182.77 MH/s** | 480.05 W | **`+103.5%`** vs v1.3.4; selftest PASS |
| **RTX 5090** *(`480 W`)* | **NEB** (`post-30420`) | **119.76** dense / **295.10** trained MH/s | 479.96 W | **`+38.8%`** trained vs v1.3.4 |
| **RTX 5090** *(`480 W`)* | **CFX** (`octopus`) | **418.90 MH/s** | 480.00 W | **`+110.8%`** vs BzMiner v101.00 (`198.74 MH/s`) |
| **RTX 5080** *(`302 W`)* | **NOID** (`poseidon2b`) | **106.99 MH/s** | 302.38 W | **`+125.8%`** vs v1.3.4 |
| **RTX 5080** *(`302 W`)* | **NEB** (`post-30420`) | **77.66** dense / **174.63** trained MH/s | 302.39 W | **`+71.3%..+285%`** vs BzMiner v101.00 (`45.33 MH/s`) |
| **RTX 5080** *(`302 W`)* | **CFX** (`octopus`) | **222.47 MH/s** | 302.33 W | **`+79.5%`** vs BzMiner v101.00 (`123.91 MH/s`) |
| **RTX 4090** *(`353–382 W`)* | **NOID** (`poseidon2b`) | **121.83 MH/s** | 353.18 W | **`+88.4%`** vs v1.3.4 |
| **RTX 4090** *(`381 W`)* | **NEB** (`post-30420`) | **92.58** dense / **213.36** trained MH/s | 381.37 W | **`+76.7%`** trained vs BzMiner v101.00 (`120.76 MH/s`) |
| **RTX 4090** *(`382 W`)* | **CFX** (`octopus`) | **334.30 MH/s** | 381.94 W | Live verified |
| **RTX 3090** *(eco)* | **NOID** (`poseidon2b`) | **36.71 MH/s** | 160.33 W | **`+91.4%`** vs v1.3.4 |
| **RTX 3090** *(eco)* | **NEB** (`post-30420`) | **74.38 MH/s** (trained) | eco | **`+26.0%`** vs v1.3.4 (`-24.3 W` in dense) |
| **RTX 3090** *(eco)* | **CFX** (`octopus`) | **115.28 MH/s** | 209.85 W | **`+24.2%`**, **`-76.7 W`**, **`+69.5%` MH/W** vs BzMiner v101.00 (`92.81 @ 286.55 W`) |

*Note: Linux `libalgo_quantus_cuda.so` embeds `qmb_v52_2x_reg56_noreuse_nomerc.cubin` for `sm_120` (`npt=1` auto-adaptation). On `sm_80/86/89/90` and Windows, the proven `v1.3.4` CUDA kernel (`0` spills) is retained (an experimental `sm_89` rewrite passed `467/467` but measured `847.5 MH/s` vs `v1.3.4` `958 MH/s` and was discarded).*

---

## v1.3.4 · Quantus on RTX 5090

These Linux measurements used the pre-release SM 120 worker. Each comparison used one card and the same sequence of fixed-size jobs. The results describe worker throughput before fees. The standalone GPU benchmark uses a different batch planner.

| Power limit | v1.3.3 | Updated worker, intensity 90 and cap 13926400 | Speed change | Change in MH/s per watt |
|---|---:|---:|---:|---:|
| 575 W | 1216.54 MH/s | 1239.58 MH/s | +1.89% | +2.16% |
| 600 W | 1205.50 MH/s | 1257.78 MH/s | +4.34% | +4.36% |

On a third card at 400 W, intensity 75 with a cap of 6963200 gave 1054.29 MH/s against 1054.45 MH/s for 90 and 13926400. In 100 replacement tests per profile, the median time to finish a 1,048,576-nonce probe after replacing a long job fell from 8.66 to 4.65 ms. The 95th percentile fell from 13.70 to 7.68 ms. These measurements do not establish a pool-side stale share rate.

## Archived `v1.3.3` benchmarks (Dec 20, 2026)

Efficiency in this table is calculated from the displayed hashrate and power, then rounded to four decimal places.

| GPU | OS / Arch / Driver | Algo | Hashrate | NVML Power | Gross MH/W | **Net MH/W (1% fee)** | SM / Temp |
|---|---|---|---:|---:|---:|---:|---|
| **RTX 5090** | Linux `sm_120` / `595.91.07` | **Quantus** (`quantus`) | **1,288.56 MH/s** | 600.04 W | 2.1475 | **2.1260** | `2764 MHz` / `68.2°C` |
| **RTX 5090** | Linux `sm_120` / `595.91.07` | **NEB v2** (`post-30420`) | **141.23 MH/s** | 600.55 W | 0.2352 | **0.2328** | `2626 MHz` / `68.2°C` |
| **RTX 5090** | Linux `sm_120` / `595.91.07` | **NOID** (`poseidon2b`) | **95.84 MH/s** | 514.96 W | 0.1861 | **0.1843** | `2879 MHz` / `65.6°C` |
| **RTX 5090** | Linux `sm_120` (`v1.3.2` live 9.5GB DAG) | **Conflux (`cfx` INT8 TC)** | **207.87 MH/s** | 454.30 W | 0.4576 | **0.4530** | Beats Rigel 1.23.2 |
| **RTX 4090** | Linux `sm_89` (`v1.3.2` live 9.5GB DAG) | **Conflux (`cfx` INT8 TC)** | **117.18 MH/s** | 351.60 W | 0.3333 | **0.3299** | Beats Rigel 1.23.2 |
| **RTX 3090** | Win `sm_86` (Stock GPU 0) | **Quantus** (`quantus`) | **428.23 MH/s** | 348.55 W | 1.2286 | **1.2163** | `1732 MHz` / `66.4°C` |
| **RTX 3090** | Win `sm_86` (Stock GPU 0) | **NOID** (`poseidon2b`) | **28.79 MH/s** | 331.61 W | 0.0868 | **0.0860** | `1908 MHz` / `61.9°C` |
| **RTX 3090** | Win `sm_86` (Stock GPU 0) | **NEB v2** (`post-30420`) | **35.43 MH/s** | 325.98 W | 0.1087 | **0.1076** | `1498 MHz` / `83.9°C` |
| **RTX 3090** | Win `sm_86` (`-lgc 1500`, live 9.5GB DAG) | **Conflux (`cfx` INT8 TC)** | **99.80 MH/s** | 161.40 W | 0.6183 | **0.6122** | ~2× Rigel 1.23.2 |

---

## 0. Verified Multi-Gen Linux & Windows `v1.2.0` Benchmarks

### Linux `x64` (`GLIBC <= 2.34`, SaladCloud Container Runtime, Driver `621.47`, `5/5` Selftest + Live Quantus / CFX / Dual E2E PASS)

| GPU | Arch / Driver | Algo | Hashrate | NVML Power | Gross MH/W | **Net MH/W (1% fee)** | SM / MEM / Temp |
|---|---|---|---:|---:|---:|---:|---|
| **RTX 5060 Ti 16 GB** | `sm_120` / `621.47` | **Quantus** | **291.98 MH/s** | 164.76 W | 1.7722 | **1.7544** | `2752` / `13801` MHz / `68.3°C` |
| **RTX 5060 Ti 16 GB** | `sm_120` / `621.47` | **Conflux (`cfx`)** | **53.42 MH/s** | 148.76 W | 0.3591 | **0.3555** | `2767` / `13801` MHz / `65.9°C` |
| **RTX 5060 Ti 16 GB** | `sm_120` / `621.47` | **NEB v2 (`KEP1`)** | **29.27 MH/s** | 180.03 W | 0.1626 | **0.1610** | `2677` / `13801` MHz / `68.8°C` |
| **RTX 5060 Ti 16 GB** | `sm_120` / `621.47` | **NOID (`poseidon2b`)** | **7.10 MH/s** | 86.22 W | 0.0823 | **0.0815** | `2820` / `13801` MHz / `58.2°C` |
| **RTX 5060 Ti 16 GB** | `sm_120` / `621.47` | **Keryx (`keryx_pom`, scaffold)** | **20.39 H/s** | 56.49 W | — | — | `2827` / `13801` MHz / `53.1°C` |
| **RTX 4070 12 GB** | `sm_89` / `621.47` | **Quantus** | **360.90 MH/s** | 198.40 W | 1.8191 | **1.8009** | `2715` / `10251` MHz / `64.7°C` |
| **RTX 4070 12 GB** | `sm_89` / `621.47` | **Conflux (`cfx`)** | **66.64 MH/s** | 179.93 W | 0.3704 | **0.3667** | `2730` / `10251` MHz / `65.4°C` |
| **RTX 4070 12 GB** | `sm_89` / `621.47` | **NEB v2 (`KEP1`)** | **26.57 MH/s** | 192.89 W | 0.1378 | **0.1364** | `2715` / `10251` MHz / `66.0°C` |
| **RTX 4070 12 GB** | `sm_89` / `621.47` | **NOID (`poseidon2b`)** | **13.59 MH/s** | 106.07 W | 0.1281 | **0.1268** | `2730` / `10251` MHz / `55.3°C` |
| **RTX 4070 12 GB** | `sm_89` / `621.47` | **Keryx (`keryx_pom`, scaffold)** | **19.76 H/s** | 56.79 W | — | — | `2745` / `10251` MHz / `50.3°C` |

- Live E2E Stratum & Dual verification (`v1.2.0` Linux): `RTX 5060 Ti` (`Quantus` 4 shares, `CFX` 6 shares, `Dual quantus+cfx` 9+12 shares); `RTX 4070` (`Quantus` 5 shares, `CFX` 11 shares, `Dual quantus+cfx` 14+12 shares inside 12 GB VRAM).

### Windows `Dual RTX 3090` (`sm_86`, `v1.2.0`, `5/5` Selftest + 5/5 Stratum & Dual E2E PASS)

- **Quantus GPU 0 Stock (`--gpu-bench --duration 5`):** `414.59 MH/s` | **Eco (`--cclk 1500 --mclk 405`):** `406.86 MH/s` | **Dual 2× RTX 3090 (`-d 0,1` Live Stratum):** **`821.50 MH/s`**
- **Conflux Octopus GPU 0 Stock:** `73.47 MH/s` (Bit-exact CPU-vs-GPU M5 & Dual selftest PASS; live `Dual quantus+cfx` on `-d 0,1` PASS across 4 concurrent workers)
- **NEB v2 (`KEP1`) GPU 0 Stock:** `28.92 MH/s` | **NOID (`poseidon2b`):** `16.95 MH/s` | **Keryx (scaffold):** `13.98 H/s`

---

## 1. Multi-GPU Linux Verified Benchmarks (Stock Board Clocks, `v1.0.0`)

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
