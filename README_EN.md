# danusha Multi-Miner 1.3.8

[Русский](README.md) · **English**

NVIDIA GPU miner for Windows and Linux x64. Built-in algorithms include Quantus, NOID, Conflux and NEB. The developer fee is 1% of mining time.

**Download** · [GitHub](https://github.com/danusha2345/danusha-multiminer/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-multiminer/-/releases)

## Quick start

Extract the entire archive. Replace `POOL_URL` with the pool URL including scheme and port, and `WALLET` with your wallet address. Use the first command on Windows and the second on Linux.

```powershell
.\danusha-multiminer.exe -a quantus -o POOL_URL -u WALLET -w rig01
```

```bash
./danusha-multiminer -a quantus -o POOL_URL -u WALLET -w rig01
```

Set `-a` to `quantus`, `noid`, `cfx` or `neb`. Use `--gpu-selftest quantus` for an offline check.

To mine **NEB**, download `neb-datasets.bin` from [NEB releases](https://github.com/SilasEigen/neb/releases) and save it as `bin/neb-datasets.bin`.

**Keryx (KRX)** requires a separate [Keryx Miner](https://github.com/Keryx-Labs/keryx-miner/releases) installation. Its own fees apply. Multi-Miner adds no fee. Check the configuration first, then remove `--dry-run` to connect.

```bash
./danusha-multiminer -a krx -d 0 -o POOL_URL -u keryx:ADDRESS --keryx-miner /path/to/keryx-miner --keryx-tier very-light --dry-run
```

## Tuning

- `--preset perf-watt` sets the desktop RTX 5090 core to 2100 MHz for CFX or 1650 MHz for the other built-in algorithms. CFX and NEB verify results in parallel with GPU work.
- Use `--eff-tune --eff-tune-max-drop 3` to tune a single algorithm with a 3% speed loss limit.
- Manual controls include `--cclk`, `--mclk`, `--pl` and `--vcore-target` for undervolting on supported Windows systems. Choose one tuning mode at a time.

In local RTX 5090 tests at matched clocks, the preset improved efficiency by **5.8% for CFX** and **4.8% for NEB**. Board power increased. [Results and test conditions](BENCHMARKS.md)
