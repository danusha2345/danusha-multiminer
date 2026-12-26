# danusha Multi-Miner 1.3.8

**Русский** · [English](README_EN.md)

Майнер для NVIDIA на Windows и Linux x64. Встроены Quantus, NOID, Conflux и NEB. Комиссия разработчика 1% времени.

**Скачать** · [GitHub](https://github.com/danusha2345/danusha-multiminer/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-multiminer/-/releases)

## Запуск

Распакуйте архив целиком. Укажите адрес пула с протоколом и портом вместо `POOL_URL`, адрес кошелька вместо `WALLET`. Первая команда для Windows, вторая для Linux.

```powershell
.\danusha-multiminer.exe -a quantus -o POOL_URL -u WALLET -w rig01
```

```bash
./danusha-multiminer -a quantus -o POOL_URL -u WALLET -w rig01
```

Укажите алгоритм через `-a` — `quantus`, `noid`, `cfx` или `neb`. Для проверки без пула используйте `--gpu-selftest quantus`.

Для майнинга **NEB** скачайте `neb-datasets.bin` из [релизов NEB](https://github.com/SilasEigen/neb/releases) и сохраните как `bin/neb-datasets.bin`.

**Keryx (KRX)** требует отдельного [Keryx Miner](https://github.com/Keryx-Labs/keryx-miner/releases). Для него действуют условия комиссии внешнего майнера. Multi-Miner дополнительную комиссию не берёт. Проверьте конфигурацию перед запуском. Для подключения уберите `--dry-run`.

```bash
./danusha-multiminer -a krx -d 0 -o POOL_URL -u keryx:ADDRESS --keryx-miner /path/to/keryx-miner --keryx-tier very-light --dry-run
```

## Настройка

- `--preset perf-watt` для настольной RTX 5090 задаёт 2100 МГц для CFX и 1650 МГц для остальных встроенных алгоритмов. В CFX и NEB проверка результатов идёт параллельно с вычислениями.
- Для автоподбора на одном алгоритме используйте `--eff-tune --eff-tune-max-drop 3`. Допустимая потеря скорости составляет 3%.
- Для ручной настройки доступны `--cclk`, `--mclk`, `--pl` и андервольт через `--vcore-target` на поддерживаемых картах Windows. Выберите один режим настройки.

В локальном тесте на RTX 5090 профиль повысил КПД CFX на **5,8%**, NEB на **4,8%** при тех же частотах. Потребление выросло. [Замеры и условия](BENCHMARKS.md)
