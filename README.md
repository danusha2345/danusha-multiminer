# danusha multiminer v1

Модульный мультиалгоритмный GPU-майнер для NVIDIA (**Windows x64 + Linux x64**, CUDA 12.8 `-cudart static`: `sm_86` Ampere / `sm_89` Ada Lovelace / `sm_120` Blackwell, Linux `GLIBC <= 2.34`).

- **Бинарные релизы**: [Releases (`v1.1.0`)](https://github.com/danusha2345/danusha-multiminer/releases/tag/v1.1.0)
- **Исходный код**: закрытый (в данном репозитории размещены только документация, бенчмарки и готовые релизные сборки).
- **Dev fee**: **1%**
- **Отдельный майнер для Pearl (`pearl_v3` / `pearl_v4`)**: [danusha-pearl-miner](https://github.com/danusha2345/danusha-pearl-miner)

---

## Поддерживаемые алгоритмы (в комплекте `bin/`)

| Алгоритм (`-a`) | Монета | Профиль памяти | Воркер (`bin/`) | Примечание |
|---|---|---|---|---|
| `quantus` | **Quantus (QTC)** | `CoreOnly` | `algo-quantus` | 512-битный nonce, чистая Goldilocks/Poseidon2 CUDA-реализация |
| `cfx` / `cfx_octopus` | **Conflux (CFX)** | `MemoryHard` (`64-bit` nonce) | `algo-cfx` | Octopus v3.2.0 (`64-bit`), 2-стадийный `MultiEval` + `Chase` конвейер (`0` spills) |
| `neb` / `neb_v2` | **NEB / NebHash v2** | `CoreOnly` | `algo-neb` | 4-битная упаковка `mma.sync.aligned.m16n8k16` Tensor Cores + 8-weight SWAR |
| `noid` / `noid_poseidon2b` | **Parano1d (NOID)** | `CoreOnly` | `algo-noid` | 4-lane SoA-SMEM bit-sliced `GF(2^128)`, 256 nonces/warp (`168` regs, `0` spills) |
| `keryx` / `keryx_pom` | **Keryx (KRX)** | `VramResidentModel` | `algo-keryx` | Proof-of-Model (OPoI) + VRAM tiering |

*(Оркестратор `--list-algos` также поддерживает дуал-режим и внешние воркеры `pearl_v3`/`pearl_v4`/`tari_c29`/`ergo_autolykos2` при их наличии в `bin/`.)*

---

## Проверенные мульти-GPU бенчмарки (Windows RTX 3090 + Linux Vast.ai CUDA 12.8)

На каждой из 4 карт пройдены **5/5 `--gpu-selftest` (`rc=0`)**, потребление замерено по **NVML** (`Net MH/W = (Hashrate / W) × 0.99`). Подробности и сравнение с конкурентами — в [BENCHMARKS.md](./BENCHMARKS.md).

| Карта (ОС / Архитектура) | Quantus (`quantus`) | Conflux (`cfx`) | NEB v2 (`KEP1`) | NOID (`poseidon2b`) | Keryx (`keryx_pom`) |
|---|---|---|---|---|---|
| **RTX 5090** *(Linux `sm_120`, Stock, v1.0.0)* | **1137.96 MH/s** @ 499.98 W (`2.2532` Net MH/W) | **238.43 MH/s** @ 500.00 W (`0.4721` Net MH/W) | **95.95 MH/s** @ 499.99 W (`0.1900` Net MH/W) | **39.14 MH/s** @ 441.48 W (`0.0878` Net MH/W) | **21.24 H/s** @ 141.23 W |
| **RTX 4090** *(Linux `sm_89`, Stock, v1.0.0)* | **821.39 MH/s** @ 300.02 W (`2.7104` Net MH/W) | **161.38 MH/s** @ 300.56 W (`0.5316` Net MH/W) | **61.11 MH/s** @ 300.06 W (`0.2016` Net MH/W) | **25.00 MH/s** @ 252.76 W (`0.0979` Net MH/W) | **19.50 H/s** @ 100.80 W |
| **RTX 4070 Ti SUPER** *(Linux `sm_89`, Stock, v1.0.0)* | **498.17 MH/s** @ 220.29 W (`2.2388` Net MH/W) | **96.30 MH/s** @ 220.20 W (`0.4330` Net MH/W) | **40.16 MH/s** @ 220.11 W (`0.1806` Net MH/W) | **13.62 MH/s** @ 166.21 W (`0.0811` Net MH/W) | **20.90 H/s** @ 86.80 W |
| **RTX 3090** *(Win `sm_86`, Stock, v1.1.0)* | **400.70 MH/s** @ 338.62 W (`1.1715` Net MH/W) | **79.84 MH/s** @ 348.07 W (`0.2271` Net MH/W) | **32.11 MH/s** @ 345.17 W (`0.0921` Net MH/W) | **17.06 MH/s** @ 314.91 W (`0.0536` Net MH/W) | **14.28 H/s** @ 179.03 W |
| **RTX 3090** *(Win `sm_86`, Eco `--cclk 1500 --mclk 405`, v1.1.0)* | **355.30 MH/s** @ 183.43 W (**`1.9176` Net** / пик **`1.9539` Net** @ 179.92 W) | — | **8.66 MH/s** @ 106.26 W (`0.0807` Net MH/W) | **13.20 MH/s** @ 111.76 W (`0.1169` Net MH/W) | — |

---

## Быстрый старт

### Windows x64 (`danusha_multiminer-v1.1.0-win-x64.zip`)
```cmd
danusha-multiminer.exe --list-devices
danusha-multiminer.exe --gpu-selftest quantus
danusha-multiminer.exe --bench quantus --gpu-bench --duration 15
danusha-multiminer.exe -a quantus -o <POOL_URL> -u <WALLET> -w rig01 --preset eco
```

### Linux x64 (`danusha_multiminer-v1.1.0-linux-x64.tar.gz`, `GLIBC <= 2.34`)
```bash
tar -xzf danusha_multiminer-v1.1.0-linux-x64.tar.gz
cd danusha-multiminer-linux-x64
./danusha-multiminer --list-devices
./danusha-multiminer --gpu-selftest quantus
./danusha-multiminer --bench quantus --gpu-bench --duration 15
./danusha-multiminer -a quantus -o <POOL_URL> -u <WALLET> -w rig01 --preset eco
```

---

## Основные флаги CLI (`danusha-multiminer 1.1.0`)

- **Алгоритмы и бенчмарк**: `-a, --algo`, `--dual`, `--dual-intensity`, `--bench`, `--gpu-bench`, `--duration`, `--gpu-selftest`, `--list-algos`
- **Профит-свитчер и автотюн**: `--profit-switch`, `--profit-min-gain <PCT>`, `--profit-min-dwell <S>`, `--elec-cost <USD/KWH>`, `--eff-tune`, `--eff-tune-max-drop <PCT>`
- **Разгон, андервольт и суб-пороговые рельсы**: `--preset <quiet|eco|balanced|max|safe-12v>`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, `--vcore-target`, `--xbar-ratio`, `--fabric-min-mv`, `--power-save <0..3>`, `--fan-eco`, `--fan`, `--yield-gpu`, `--max-temp`, `--reset-gpus`, `--dry-run`
- **Сеть и API**: `-o, --pool`, `--pool-auto-ping`, `--proxy`, `-u, --wallet`, `-w, --worker`, `--api-port`, `--api-control`, `--list-devices`
