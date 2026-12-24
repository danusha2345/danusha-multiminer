# danusha Multi-Miner

Модульный мультиалгоритмный GPU-майнер для NVIDIA (**Windows x64 + Linux x64**, CUDA 12.8 `-cudart static`: `sm_80` / `sm_86` Ampere, `sm_89` Ada Lovelace, `sm_90` Hopper, `sm_120` Blackwell + `compute_80` PTX, Linux `GLIBC <= 2.34`).

- **Скачать** · [GitHub](https://github.com/danusha2345/danusha-multiminer/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-multiminer/-/releases) | [English README](./README_EN.md) | [Бенчмарки](./BENCHMARKS.md)
- **Исходный код**: закрытый (в данном репозитории размещены только документация, бенчмарки и готовые релизные сборки).
- **Комиссия (dev fee)**: 1% на всех поддерживаемых алгоритмах.
- **danusha Pearl Miner** · [GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

---

## Что нового в `v1.3.6`

- **Quantus (`quantus`, SM 120 Linux):** встроен `qmb_v52_2x_reg56_noreuse_nomerc.cubin` (`REG:56`, `2x-ILP`, без проблемных `.reuse`-битов, `npt=1`, `467/467` bit-exact `--gpu-selftest`). На **RTX 5090** (`575 W`, Kryptex): **`1.6412 GH/s` raw / `1.6248 GH/s` net @ `560.97 W`** (**`+39%`** к `v1.3.4`!). На `sm_80/86/89/90` (и Windows) сохранено проверенное CUDA-ядро `v1.3.4` (`0` spills).
- **NOID (`poseidon2b`):** ускорение в **`1.88×–2.26×`** на всех 4 картах (`100%` bit-exact selftest): RTX 5090 **`182.77 MH/s @ 480 W`** (`+103.5%`), RTX 5080 **`106.99 MH/s @ 302 W`** (`+125.8%`), RTX 4090 **`121.83 MH/s @ 353 W`** (`+88.4%`), RTX 3090 eco **`36.71 MH/s @ 160 W`** (`+91.4%`).
- **NEB (`neb_v2`, post-30420):** быстрее `BzMiner v101.00` на **`+71%..+285%`** — RTX 5090 **`119.76`** dense / **`295.10 MH/s`** trained-sim, RTX 5080 **`77.66 / 174.63 MH/s`** (vs `45.33`), RTX 4090 **`92.58 / 213.36 MH/s`** (vs `120.76`), RTX 3090 eco **`74.38 MH/s`** (`+26.0%`).
- **Conflux Octopus (`cfx`):** быстрее `BzMiner v101.00` на **`+24%..+111%`** — RTX 5090 **`418.90 MH/s @ 480 W`** (vs `198.74`), RTX 5080 **`222.47 MH/s @ 302 W`** (vs `123.91`), RTX 4090 **`334.30 MH/s @ 382 W`**, RTX 3090 eco **`115.28 MH/s @ 209.85 W`** (vs `92.81 @ 286.55 W`, **`+69.5%` MH/W**).
- Подробности замеров и полные многоточечные кривые (root KVM-VM `RTX 5090` / `RTX 4090` + bare-metal `RTX 3090`, 23.12.2026) — в [BENCHMARKS.md](./BENCHMARKS.md).

### Лучшие точки КПД `v1.3.6` (Stock → Tuned)

| GPU (драйвер) | Quantus (`quantus`) | NOID (`poseidon2b`) | NEB (`neb_v2`) | CFX (`octopus`) |
| :--- | :--- | :--- | :--- | :--- |
| **RTX 5090** *(VM, `580.196.07`)* | `1761.4 @ 575 W` → `1500/810`: **`994.8 @ 251.5 W`** (**`3.956 MH/W`, `+29.2%`**) | `204.8 @ 575.6 W` → `1500/810`: **`108.5 @ 212.5 W`** (**`0.511 MH/W`, `+43.6%`**) | `137.9 @ 568.6 W` → `1500/810`: **`82.0 @ 271.1 W`** (**`0.303 MH/W`, `+24.7%`**) | `465.1 @ 575.2 W` → `1800`: **`320.7 @ 341.9 W`** (**`0.938 MH/W`, `+16.0%`**) |
| **RTX 4090** *(VM, `535.183.01`)* | `999.7 @ 451 W` → `2100/810`: **`801.9 @ 243.8 W`** (**`3.289 MH/W`, `+48.4%`**) | *(на drv `580+`: `121.8 @ 353 W`)* | `98.0 @ 450.5 W` → `2100/810`: **`81.9 @ 265.7 W`** (**`0.308 MH/W`, `+41.6%`**) | `350.9 @ 450.6 W` → `2100`: **`290.3 @ 286.8 W`** (**`1.012 MH/W`, `+30.0%`**) |
| **RTX 3090** *(bare-metal, `621.47`)* | `427.3 @ 349 W` → `1350/810`: **`331.7 @ 148.8 W`** (**`2.229 MH/W`, `+82.1%`**) | `28.4 @ 332.5 W` → `1200/810`: **`18.1 @ 95.3 W`** (**`0.190 MH/W`, `+122.3%`**) | `36.7 @ 348.7 W` → `PL260`: **`32.1 @ 259.2 W`** (`0.124`) / `1350/810`: **`14.3 @ 108.4 W`** (**`0.132`**) | `151.0 @ 348.8 W` → `1350`: **`121.8 @ 231.1 W`** (**`0.527 MH/W`, `+21.8%`**) |

## Что нового в v1.3.4

Обновлено CUDA-ядро Quantus для SM 120. В парных тестах на RTX 5090 под Linux новый воркер с профилем максимальной пропускной способности оказался **на 1,9–4,3% быстрее** версии 1.3.3. Результат зависит от настроек карты и характера нагрузки. [Условия замеров](./BENCHMARKS.md).

Для частой смены заданий перед запуском майнера задайте `DANUSHA_QUANTUS_INTENSITY=75` и `DANUSHA_QUANTUS_BATCH_CAP=6963200`. На RTX 5090 при 400 Вт медиана времени до завершения короткого задания после переключения снизилась с 8,66 до 4,65 мс по сравнению с профилем 90 / 13926400. В обоих режимах скорость составила около 1054 MH/s.

Настройки действуют на все воркеры Quantus, запущенные одним процессом майнера. На отдельный тест `--gpu-bench` они не влияют. Для возврата к штатным настройкам уберите обе переменные.

## Что нового в `v1.3.3`

- **NOID (`poseidon2b`, `GF(2^128)`): `+66.5..67.3%` ускорение (`0` spills `sm_80..sm_120`):** **`28.79 MH/s @ 331.61W` (`0.0868 MH/W`)** на RTX 3090 и **`95.84 MH/s @ 514.96W` (`0.1861 MH/W`)** на RTX 5090 (`3→4 blk/SM`, `24 KB` SMEM, `−69.2%` SMEM-операций).
- **Quantus (`quantus`, Poseidon2-Goldilocks): новый рекорд `1,288.56 MH/s` на RTX 5090 и `428.23 MH/s` на RTX 3090** (`62` regs / `8 blk/SM` на `sm_80/86/89`, `94` regs / `0` spills на `sm_120`).
- **NEB (`neb_v2`, хардфорк блока `30420`):** полная поддержка комбинированного тикета post-30420 (`MAINNET_COMBINED_FROM_HEIGHT = 30420`), исправлен критический баг endianness цели (`LE256` в `target_hex_from_difficulty`), добавлен конвейер `INFLIGHT=4` + кэширование APW (`60/60` ядер `0` spills `sm_80..sm_120`), **`141.23 MH/s @ 600.55W`** на RTX 5090 и **`35.43 MH/s @ 325.98W`** на RTX 3090.
- **Conflux Octopus (`cfx`, унаследовано из `v1.3.2`):** побитово-точный INT8 Tensor Core `EVAL_TC` (`207.87 MH/s @ 454.3W = 0.458 MH/W` на живом 9.5 GB DAG RTX 5090, `117.18 MH/s` на RTX 4090, `99.80 MH/s @ 161.4W` на RTX 3090 `-lgc 1500`).
- **Stratum & CLI фиксы:** убран фантомный суффикс `.rig01` в `mining.authorize` для non-Pearl пулов при пустом `--worker` (теперь `authorize` и `submit` совпадают 1-в-1), очищены предупреждения `[EXPERIMENTAL / NON-CONSENSUS SCAFFOLD]` для Keryx, `118/118` unit-тестов PASS.

## Изменения в 1.3.0

- Quantus передаёт nonce и цель в явном шестнадцатеричном формате. Карты делят выданный пулом диапазон без пересечений. Для широких nonce сохраняется старшая часть, границы диапазона должны иметь одинаковую старшую часть.
- NEB поддерживает neb-pool/1, проверяет хеши моделей и набор данных основной сети. Для работы с пулом скачайте [neb-datasets.bin из релиза NEB](https://github.com/SilasEigen/neb/releases/download/v1.2.0/neb-datasets.bin) и положите в `bin/` рядом с `algo-neb`. SHA-256 файла — `57e22a4b8aacecb2ebae62f76307ddccb04198ed5c4ba15c1dee90ca7a7c2174`. Синтетические данные используются только для тестов.
- Keryx остаётся экспериментальным. Его тесты не подтверждают пригодность для добычи KRX. Результаты производительности ниже относятся к предыдущим версиям.

## Что нового в `v1.2.0`

- **Непрерывный CUDA-майнинг во всех 5 воркерах (`algo-quantus`, `algo-noid`, `algo-cfx`, `algo-neb`, `algo-keryx`):** асинхронный цикл GPU-солверов с поддержкой `--device`, `Pause`/`Resume`/`CancelJob`, проверкой кандидатов на CPU и живой телеметрией `1s` хешрейта.
- **Полная битность nonce на Stratum:** `512-bit` (Quantus), `128-bit` (NOID Poseidon2b + genesis `28170`), `64-bit` `0x` (Conflux Octopus v3.2.0 и Keryx), `32-bit` (NEB v2), строгая валидация hex-полей и дробной/большой сложности.
- **Исправление консенсуса и UAF в Conflux Octopus:** исправлено распределение `half_mix` (`chase_pointer_warp` по receiver `mix_idx`) и синхронизация `cfx_octopus_upload_header`; добавлена **100% побитовая GPU-vs-CPU проверка** для M5 и Dual ядер в `--gpu-selftest cfx`.
- **Оркестратор, dual-режим и надёжность:** строгий выбор/дедупликация GPU по индексу и PCI BUS ID (`-d`), pre-flight проверки до применения разгона, изоляция по `session_id` / `job_gen`, идемпотентный учёт `accepted`/`rejected` шар, авто-пауза при отказе `authorize`, живая проверка хешрейта в `--eff-tune`, multi-PID pause-aware watchdog и расширенный Dual (`--dual-pool/wallet/worker/pass`), `--profit-quotes-file`, `--dev-fee-pool`.
- **Пометка Keryx PoM:** алгоритм `keryx` помечен как **`[EXPERIMENTAL / NON-CONSENSUS SCAFFOLD]`** и требует явного флага `--allow-experimental`.

---

## Поддерживаемые алгоритмы (в комплекте `bin/`)

| Алгоритм (`-a`) | Монета | Профиль памяти | Воркер (`bin/`) | Примечание |
|---|---|---|---|---|
| `quantus` | **Quantus (QTC)** | `CoreOnly` | `algo-quantus` | 512-битный nonce, чистая Goldilocks/Poseidon2 CUDA-реализация |
| `cfx` / `cfx_octopus` | **Conflux (CFX)** | `MemoryHard` (`64-bit` nonce) | `algo-cfx` | Octopus v3.2.0 (`64-bit`), 2-стадийный `MultiEval` + `Chase` конвейер (`0` spills) |
| `neb` / `neb_v2` | **NEB / NebHash v2** | `CoreOnly` | `algo-neb` | 4-битная упаковка `mma.sync.aligned.m16n8k16` Tensor Cores + 8-weight SWAR |
| `noid` / `noid_poseidon2b` | **Parano1d (NOID)** | `CoreOnly` | `algo-noid` | 4-lane SoA-SMEM bit-sliced `GF(2^128)`, 256 nonces/warp (`168` regs, `0` spills) |
| `keryx` / `keryx_pom` | **Keryx (KRX)** `[EXPERIMENTAL]` | `VramResidentModel` | `algo-keryx` | `[NON-CONSENSUS SCAFFOLD]` Proof-of-Model (OPoI), требует `--allow-experimental` |

*(Оркестратор `--list-algos` также поддерживает дуал-режим и внешние воркеры `pearl_v3`/`pearl_v4`/`tari_c29`/`ergo_autolykos2` при их наличии в `bin/`.)*

---

## Проверенные мульти-GPU бенчмарки (Windows Dual RTX 3090 + Linux Ada/Blackwell CUDA 12.8)

На каждой из протестированных карт пройдены **5/5 `--gpu-selftest` (`rc=0`)** и живой Stratum/Dual E2E (`v1.2.0`), потребление замерено по **NVML** (`Net MH/W = (Hashrate / W) × 0.99`). Подробности и сравнение с конкурентами — в [BENCHMARKS.md](./BENCHMARKS.md).

| Карта (ОС / Архитектура / Версия) | Quantus (`quantus`) | Conflux (`cfx`) | NEB v2 (`KEP1`) | NOID (`poseidon2b`) | Keryx (`keryx_pom`, scaffold) |
|---|---|---|---|---|---|
| **RTX 5060 Ti 16 GB** *(Linux `sm_120`, Stock, `v1.2.0`)* | **291.98 MH/s** @ 164.76 W (`1.754` Net MH/W) | **53.42 MH/s** @ 148.76 W (`0.355` Net MH/W) | **29.27 MH/s** @ 180.03 W (`0.161` Net MH/W) | **7.10 MH/s** @ 86.22 W (`0.081` Net MH/W) | **20.39 H/s** @ 56.49 W |
| **RTX 4070 12 GB** *(Linux `sm_89`, Stock, `v1.2.0`)* | **360.90 MH/s** @ 198.40 W (`1.801` Net MH/W) | **66.64 MH/s** @ 179.93 W (`0.367` Net MH/W) | **26.57 MH/s** @ 192.89 W (`0.136` Net MH/W) | **13.59 MH/s** @ 106.07 W (`0.127` Net MH/W) | **19.76 H/s** @ 56.79 W |
| **RTX 3090 GPU 0** *(Win `sm_86`, Stock, `v1.2.0` bench; Dual live `821.50 MH/s`)* | **414.59 MH/s** *(Eco `406.86 MH/s`)* | **73.47 MH/s** | **28.92 MH/s** | **16.95 MH/s** | **13.98 H/s** |
| **RTX 5090** *(Linux `sm_120`, Stock, `v1.0.0`)* | **1137.96 MH/s** @ 499.98 W (`2.2532` Net MH/W) | **238.43 MH/s** @ 500.00 W (`0.4721` Net MH/W) | **95.95 MH/s** @ 499.99 W (`0.1900` Net MH/W) | **39.14 MH/s** @ 441.48 W (`0.0878` Net MH/W) | **21.24 H/s** @ 141.23 W |
| **RTX 4090** *(Linux `sm_89`, Stock, `v1.0.0`)* | **821.39 MH/s** @ 300.02 W (`2.7104` Net MH/W) | **161.38 MH/s** @ 300.56 W (`0.5316` Net MH/W) | **61.11 MH/s** @ 300.06 W (`0.2016` Net MH/W) | **25.00 MH/s** @ 252.76 W (`0.0979` Net MH/W) | **19.50 H/s** @ 100.80 W |
| **RTX 4070 Ti SUPER** *(Linux `sm_89`, Stock, `v1.0.0`)* | **498.17 MH/s** @ 220.29 W (`2.2388` Net MH/W) | **96.30 MH/s** @ 220.20 W (`0.4330` Net MH/W) | **40.16 MH/s** @ 220.11 W (`0.1806` Net MH/W) | **13.62 MH/s** @ 166.21 W (`0.0811` Net MH/W) | **20.90 H/s** @ 86.80 W |
| **RTX 3090** *(Win `sm_86`, Stock + NVML, `v1.1.0`)* | **400.70 MH/s** @ 338.62 W (`1.1715` Net MH/W) | **79.84 MH/s** @ 348.07 W (`0.2271` Net MH/W) | **32.11 MH/s** @ 345.17 W (`0.0921` Net MH/W) | **17.06 MH/s** @ 314.91 W (`0.0536` Net MH/W) | **14.28 H/s** @ 179.03 W |
| **RTX 3090** *(Win `sm_86`, Eco `--cclk 1500 --mclk 405`, `v1.1.0`)* | **355.30 MH/s** @ 183.43 W (**`1.9176` Net** / пик **`1.9539` Net** @ 179.92 W) | — | **8.66 MH/s** @ 106.26 W (`0.0807` Net MH/W) | **13.20 MH/s** @ 111.76 W (`0.1169` Net MH/W) | — |

---

## Быстрый старт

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

## Основные флаги CLI (`danusha-multiminer 1.3.6`)

- **Алгоритмы, дуал и бенчмарк**: `-a, --algo`, `--dual`, `--dual-intensity`, `--bench`, `--gpu-bench`, `--duration`, `--gpu-selftest`, `--list-algos`, `--allow-experimental`
- **Профит-свитчер и автотюн**: `--profit-switch`, `--profit-quotes-file <PATH>`, `--profit-min-gain <PCT>`, `--profit-min-dwell <S>`, `--elec-cost <USD/KWH>`, `--eff-tune`, `--eff-tune-max-drop <PCT>`
- **Разгон, андервольт и суб-пороговые рельсы**: `--preset <quiet|eco|balanced|max|safe-12v>`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, `--vcore-target`, `--xbar-ratio`, `--fabric-min-mv`, `--power-save <0..3>`, `--fan-eco`, `--fan`, `--yield-gpu`, `--max-temp`, `--reset-gpus`, `--dry-run`
- **Сеть, дуал-пул, Dev-Fee и API**: `-o, --pool`, `--pool-auto-ping`, `--proxy`, `-u, --wallet`, `-w, --worker`, `--dual-pool`, `--dual-wallet`, `--dual-worker`, `--dual-pass`, `--dev-fee-pool`, `--api-port`, `--api-control`, `--list-devices`
