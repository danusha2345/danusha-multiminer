# danusha Multi-Miner 1.3.15

**Русский** · [English](README_EN.md)

Майнер для NVIDIA на Windows и Linux x64. Встроены Quantus, NOID, Conflux и NEB. Комиссия разработчика — 1% времени.

**Скачать:** [GitHub Releases](https://github.com/danusha2345/danusha-multiminer/releases) · [GitLab Releases](https://gitlab.com/pipecpriam/danusha-multiminer/-/releases)  
Перед распаковкой сверьте архив с `SHA256SUMS.txt`.

## Что нового в 1.3.15

- **Quantus (`v60b_ns`):** обновлённое SASS-ядро для `sm_86`/`sm_89` — на RTX 3090 (`1350/810 +90`, парный A–B–B–A): `452,29` → **`466,58 MH/s` (`+3,16%`)**.
- **Исправление OC (`set_vf_lock` / `set_nvrm`):** подключены `NvapiVfCurveLock` и `NvrmXbarController` в оркестраторе — флаги `--vcore-target` (`--vcore-lock`), `--vf-lock-mv`, `--xbar-ratio` (`--fabric-ratio`) и `--fabric-min-mv` (`--fabric-min-voltage`) теперь применяются на GPU.
- **Телеметрия пула и `/api/status`:** добавлены расчёт пулового хешрейта по принятым шарам, средняя/последняя задержка пула (ping, мс), периодическая сводка в консоли (15 с) и алиас `/api/status` в Web API.
- **Кандидаты блоков Stratum:** при наличии `network_diff` / `block_target` / `nbits` фиксируются `block_candidates` и `blocks_found` в консоли и `/api/status`.
- **Задержка разгона `--core-delay`:** отложенное применение частот/напряжения по каждой карте (`--core-delay 15` или `*,30,10s`) для стабильной инициализации CUDA/DAG.

## Быстрый старт

Распакуйте архив целиком. Замените `POOL_URL` на адрес пула с протоколом и портом, `WALLET` — на адрес кошелька.

```powershell
.\danusha-multiminer.exe -a quantus -o POOL_URL -u WALLET -w rig01
```

```bash
./danusha-multiminer -a quantus -o POOL_URL -u WALLET -w rig01
```

Алгоритмы `-a`: `quantus`, `noid`, `cfx`, `neb` (дуал: `quantus+cfx`). Автономная проверка: `--gpu-selftest quantus`, справка: `--help`.  
Для **NEB** сохраните `neb-datasets.bin` из [релизов NEB](https://github.com/SilasEigen/neb/releases) в `bin/neb-datasets.bin` (или задайте путь в `DANUSHA_NEB_DATASET`).  
Для **Keryx (KRX)** укажите путь к внешнему бинарнику через `--keryx-miner /path/to/keryx-miner` (без дополнительной комиссии Multi-Miner).

## Основные параметры

| Параметр | Назначение |
|---|---|
| `-a`, `--algo` · `--dual` | Алгоритм (`quantus`, `noid`, `cfx`, `neb`) и второй алгоритм (`cfx`), доля `--dual-intensity 10..90` |
| `-d`, `--devices` | Выбор GPU по индексу (`0,1`), PCI BDF или `all` |
| `-o`, `-u`, `-w`, `-p` | Пул (повторяется для резервных), кошелёк, воркер, пароль; `--pool-auto-ping`, `--proxy socks5://...` |
| `--preset` | Профиль: `quiet`, `eco`, `balanced`, `max`, `safe-12v` (`safe`), `perf-watt` (RTX 5090) |
| `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl` | Фиксация частот (МГц), смещения (МГц), лимит мощности (Вт), скаляр или CSV |
| `--vcore-target` (`--vcore-lock`), `--vf-lock-mv` | Целевое напряжение ядра (575–1150 мВ, порог 700 мВ без `--override-voltage-cap`) |
| `--xbar-ratio` (`--fabric-ratio`), `--fabric-min-mv` | Коэффициент XBAR (0.45–1.00) и порог MSVDD (575–1000 мВ) через RMControl |
| `--core-delay` | Задержка применения OC по GPU (`15`, `*,30,10s`) |
| `--eff-tune`, `--save-profile`, `--profile` | Онлайн-подбор по КПД (`--eff-tune-max-drop 3`) и сохранение/загрузка JSON-профиля |
| `--fan`, `--fan-eco`, `--target-temp`, `--max-temp` | Управление вентиляторами и температурная пауза |
| `--watchdog`, `--yield-gpu`, `--reset-gpus` | Контроль зависаний (45 с), автопауза под внешнюю нагрузку, сброс GPU (`-d ID` / `-d all`) |
| `--api-port`, `--api-control`, `--oc-live` | HTTP API (`/api/status`, `/api/v1/stats`) и веб-панель (по умолчанию выключено) |

[Бенчмарки](BENCHMARKS.md) · [Интерактивные замеры](https://danusha2345.github.io/danusha-pearl-miner/#benchmarks)
