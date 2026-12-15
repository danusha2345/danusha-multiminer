# danusha multiminer v1

Модульный мультиалгоритмный GPU-майнер для NVIDIA (CUDA 12.8: `sm_86` Ampere / `sm_89` Ada Lovelace / `sm_120` Blackwell).

- **Бинарные релизы**: [Releases (`v1.0.0`)](https://github.com/danusha2345/danusha-multiminer/releases)
- **Исходный код**: закрытый (в данном репозитории размещены только документация, бенчмарки и готовые релизные сборки).
- **Dev fee**: **1%**
- **Отдельный майнер для Pearl (`pearl_v3` / `pearl_v4`)**: [danusha-pearl-miner](https://github.com/danusha2345/danusha-pearl-miner)

---

## Поддерживаемые алгоритмы (в комплекте `bin/`)

| Алгоритм (`-a`) | Монета | Профиль памяти | Воркер (`bin/`) | Примечание |
|---|---|---|---|---|
| `quantus` | **Quantus (QTC)** | `CoreOnly` | `algo-quantus.exe` | 512-битный nonce, чистая Goldilocks/Poseidon2 CUDA-реализация |
| `cfx` / `cfx_octopus` | **Conflux (CFX)** | `MemoryHard` (`64-bit` nonce) | `algo-cfx.exe` | Octopus v3.2.0 (`64-bit`), 2-стадийный `MultiEval` + `Chase` конвейер |
| `neb` / `neb_v2` | **NEB / NebHash v2** | `CoreOnly` | `algo-neb.exe` | INT8 Tensor Cores (`mma.sync.aligned.m16n8k16`), поддержка pre/post-30420 |
| `noid` / `noid_poseidon2b` | **Parano1d (NOID)** | `CoreOnly` | `algo-noid.exe` | Zero-SMEM 8-lane bit-sliced `GF(2^128)` tower-basis, 128 nonces/warp |
| `keryx` / `keryx_pom` | **Keryx (KRX)** | `VramResidentModel` | `algo-keryx.exe` | Proof-of-Model (OPoI) + VRAM tiering |

*(Оркестратор `--list-algos` также поддерживает дуал-режим и внешние воркеры `pearl_v3`/`pearl_v4`/`tari_c29`/`ergo_autolykos2` при их наличии в `bin/`.)*

---

## Проверенные бенчмарки (`NVIDIA GeForce RTX 3090`, GPU 0, CUDA 12.8)

Все замеры выполнены на полностью свободной RTX 3090 (`0%` фоновой нагрузки), реальное потребление по **NVML**, 5/5 `--gpu-selftest` пройдены (`rc=0`). Подробная таблица с конкурентами — в [BENCHMARKS.md](./BENCHMARKS.md).

| Алгоритм | Режим | Скорость | NVML Мощность | Net Eff. (после 1% fee) | Сравнение с конкурентами (RTX 3090) |
|---|---|---:|---:|---:|---|
| **Quantus** (`quantus`) | **Eco** (`--cclk 1500 --mclk 405`) | **350.21 MH/s** | **181.80 W** | **`1.9070` MH/W** | **Быстрее/экономичнее конкурентов по Eff/W**: превосходит `BzMiner v100.97` (`1.8990` Net @ `272.9 W`) на **-91.1 W** и `WildRig 1.0.13` (`1.7731` Gross @ `318.8 W`) |
| **Quantus** (`quantus`) | **Stock** *(охлаждённый `42→79°C` / тёплый `80.2°C`)* | **405.28 MH/s** / *366.51 MH/s* | 348.55 W / *295.04 W* | `1.1511` / `1.2298` MH/W | `WildRig 1.0.13`: `565.18 MH/s @ 318.76 W`, `BzMiner`: `528.83 MH/s @ 272.90 W` |
| **Conflux** (`cfx`) | **Stock** | **79.52 MH/s** | **348.12 W** | **`0.2261` MH/W** | **79.8%** от `WildRig 1.0.13` (`99.67 MH/s @ 354.38 W`) |
| **NEB v2** (`neb`, `KEP1`) | **Stock** | **30.62 MH/s** | **346.20 W** | **`0.0876` MH/W** | На уровне `FreeForGem 1.8.14` (`31.23 MH/s @ 333.88 W`); `BzMiner`: `145.64 MH/s @ 259.52 W` |
| **NEB v2** (`neb`) | **Eco** (`--cclk 1500 --mclk 405`) | **7.62 MH/s** | **108.09 W** | **`0.0697` MH/W** | Снижение потребления на `-238 W` |
| **NOID** (`noid`) | **Stock** | **12.19 MH/s** | **314.78 W** | **`0.0384` MH/W** | `WildRig 1.0.13`: `75.37 MH/s @ 304.20 W` |
| **NOID** (`noid`) | **Eco** (`--cclk 1500 --mclk 405`) | **9.97 MH/s** | **110.41 W** | **`0.0894` MH/W** | На **-193.8 W** экономичнее `WildRig` Stock (`0.0894` Net MH/W) |
| **Keryx** (`keryx`) | **Stock** | **14.28 H/s** | **179.24 W** | `SM 1980 MHz` | Верифицирован end-to-end на CUDA (`--gpu-selftest PASS`) |

---

## Быстрый старт (Windows x64)

1. Скачайте `danusha_multiminer-v1.0.0-win-x64.zip` со страницы [Releases](https://github.com/danusha2345/danusha-multiminer/releases) и распакуйте архив (должны быть `danusha-multiminer.exe` и папка `bin\` с `algo-*.exe` и `algo_*_cuda.dll`).
2. Проверьте карты и самодиагностику ядер:
   ```cmd
   danusha-multiminer.exe --list-devices
   danusha-multiminer.exe --list-algos
   danusha-multiminer.exe --gpu-selftest quantus
   danusha-multiminer.exe --bench quantus --gpu-bench --duration 15
   ```
3. Запустите майнинг через готовые `.bat` шаблоны из архива или напрямую из командной строки:
   ```cmd
   danusha-multiminer.exe -a quantus -o <POOL_URL> -u <WALLET> -w rig01 --preset eco
   ```

---

## Основные флаги CLI (`danusha-multiminer 0.2.0`)

### Алгоритмы, бенчмарк и профит-свитчер
- `-a, --algo <NAME>` — алгоритм или пара (`quantus`, `neb`, `noid`, `cfx`, `keryx`, `pearl_v3`, `pearl_v4`, `tari`, `ergo`, `neb+cfx`)
- `--dual <COMPANION>` / `--dual-intensity <PCT>` — память-интенсивный второй алгоритм (`cfx`, `tari`, `ergo`) и доля GPU `[10..90]` (по умолчанию `70`)
- `--bench <ALGO> --gpu-bench --duration <SECS>` — оффлайн-бенчмарк CUDA-ядра через `bin/algo-<name>`
- `--gpu-selftest <ALGO>` — битовая самопроверка GPU-против-CPU
- `--list-algos` / `--list-devices` — список алгоритмов и GPU
- `--profit-switch`, `--profit-min-gain <PCT>` (`5.0`), `--profit-min-dwell <S>` (`600`), `--elec-cost <USD/KWH>` (`0.10`) — авто-переключение по чистой доходности
- `--eff-tune` / `--eff-tune-max-drop <PCT>` (`3.0`) — 4-этапный параллельный автотюн эффективности (`Hash/W`)

### Управление железом, андервольт и суб-пороговые рельсы
- `--preset <MODE>` — пресет разгона/энергосбережения: `quiet | eco | balanced | max | safe-12v`
- `--cclk <MHZ>` / `--mclk <MHZ>` — фиксация частоты ядра / памяти (единое значение или CSV по GPU)
- `--coff <MHZ>` / `--moff <MHZ>` — смещение V/F кривой ядра / памяти
- `--pl <WATTS>` — лимит мощности в ваттах
- `--vcore-target <MV>` — целевое суб-пороговое напряжение ядра NVAPI VF+ClockBoostLock
- `--xbar-ratio <RATIO>` — коэффициент XBAR/Fabric `[0.45..1.00]` (RMControl Linux/Win)
- `--fabric-min-mv <MV>` — нижний порог рельса MSVDD в мВ `[575..1000]`
- `--power-save <0..3>` — уровень энергосбережения ядра
- `--fan-eco` / `--fan` — PI-автоуправление вентиляторами или фикс `%`
- `--yield-gpu` / `--max-temp <C>` — автопауза при сторонней AI/3D-нагрузке или перегреве
- `--reset-gpus` / `--dry-run` — сброс частот/лимитов или проверка плана без применения к GPU

### Сеть и API
- `-o, --pool <URL>` — адрес stratum-пула (можно указывать несколько для failover)
- `--pool-auto-ping` — автосортировка пулов по минимальному пингу + NET-DIAG
- `--proxy <URL>` — `socks5://[user:pass@]host:port`
- `-u, --wallet <ADDR>`, `-w, --worker <NAME>` — кошелёк и имя воркера
- `--api-port <PORT>`, `--api-control` — HTTP JSON API и Web Dashboard (опционально с живым управлением OC/паузой/алгоритмом)
