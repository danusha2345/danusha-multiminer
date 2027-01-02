# danusha Multi-Miner 1.3.16

[Русский](README.md) · **English**

NVIDIA GPU miner for Windows and Linux x64. Built-in algorithms: Quantus, NOID, Conflux, and NEB. Developer fee: 1% of mining time.

**Download:** [GitHub Releases](https://github.com/danusha2345/danusha-multiminer/releases) · [GitLab Releases](https://gitlab.com/pipecpriam/danusha-multiminer/-/releases)  
Verify the archive against `SHA256SUMS.txt` before extracting.

## What's new in 1.3.16

- **Quantus (`v61d_ns_r64`):** refined `sbox_12x` scheduling for `sm_86`/`sm_89` (`REG:64`, `STACK:0`, `2bank_conf=0.04%`, `IMADW_bc=0`) — RTX 3090 (`1350/810 +90`, paired A–B–B–A, bit-exact `--gpu-selftest quantus` PASS): `466.63` → **`467.58 MH/s @ 155.97 W` (`2.998 MH/J`, `+0.20%` vs 1.3.15 / `+3.38%` vs 1.3.14)**.
- Includes all `1.3.15` improvements: `set_vf_lock`/`set_nvrm` OC wiring, poolside hashrate + pool RTT + `/api/status`, Stratum block candidate reporting, and per-GPU `--core-delay`.

## Quick start

Extract the full archive. Replace `POOL_URL` with the pool URL (scheme + port) and `WALLET` with your wallet address.

```powershell
.\danusha-multiminer.exe -a quantus -o POOL_URL -u WALLET -w rig01
```

```bash
./danusha-multiminer -a quantus -o POOL_URL -u WALLET -w rig01
```

Set `-a` to `quantus`, `noid`, `cfx`, or `neb` (dual: `quantus+cfx`). Offline check: `--gpu-selftest quantus`, help: `--help`.  
For **NEB**, place `neb-datasets.bin` from [NEB releases](https://github.com/SilasEigen/neb/releases) in `bin/neb-datasets.bin` (or set `DANUSHA_NEB_DATASET`).  
For **Keryx (KRX)**, pass the external executable via `--keryx-miner /path/to/keryx-miner` (no extra Multi-Miner fee).

## Key options

| Option | Purpose |
|---|---|
| `-a`, `--algo` · `--dual` | Algorithm (`quantus`, `noid`, `cfx`, `neb`) and companion (`cfx`), `--dual-intensity 10..90` |
| `-d`, `--devices` | Select GPUs by index (`0,1`), PCI BDF, or `all` |
| `-o`, `-u`, `-w`, `-p` | Pool (repeatable for failover), wallet, worker, password; `--pool-auto-ping`, `--proxy socks5://...` |
| `--preset` | Profile: `quiet`, `eco`, `balanced`, `max`, `safe-12v` (`safe`), `perf-watt` (RTX 5090) |
| `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl` | Lock clocks (MHz), offsets (MHz), power limit (W); scalar or per-GPU CSV |
| `--vcore-target` (`--vcore-lock`), `--vf-lock-mv` | Target core voltage (575–1150 mV; 700 mV floor unless `--override-voltage-cap`) |
| `--xbar-ratio` (`--fabric-ratio`), `--fabric-min-mv` | RMControl XBAR ratio (0.45–1.00) and MSVDD floor (575–1000 mV) |
| `--core-delay` | Delay core/voltage OC per GPU (`15`, `*,30,10s`) |
| `--eff-tune`, `--save-profile`, `--profile` | Online efficiency tuner (`--eff-tune-max-drop 3`) and JSON profile save/load |
| `--fan`, `--fan-eco`, `--target-temp`, `--max-temp` | Fan control and thermal pause threshold |
| `--watchdog`, `--yield-gpu`, `--reset-gpus` | Hang watchdog (45 s), external-load auto-pause, stock reset (`-d ID` / `-d all`) |
| `--api-port`, `--api-control`, `--oc-live` | HTTP API (`/api/status`, `/api/v1/stats`) and web dashboard (disabled by default) |

[Benchmarks](BENCHMARKS.md) · [Interactive results](https://danusha2345.github.io/danusha-pearl-miner/#benchmarks)
