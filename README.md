<div align="center">

# Mouillay GPU Miner

**PEARL · QUANTUS · PARANO1D · PROXIMA · NEB · TENRAI**

Mine one coin across your rig or assign a different coin to each GPU.

[**Download the latest release**](https://github.com/poolmouillay/Mouillay-GPU-Miner/releases/latest) &nbsp; · &nbsp; [Setup guide](https://poolmouillay.com/miners/gpu/) &nbsp; · &nbsp; [GPU benchmarks](https://benchmark.poolmouillay.com/)

[Windows](#windows-gui) &nbsp; · &nbsp; [GPU compatibility](#gpu-compatibility) &nbsp; · &nbsp; [Terminal](#terminal) &nbsp; · &nbsp; [Crypto per GPU](#crypto-per-gpu) &nbsp; · &nbsp; [Docker](#docker) &nbsp; · &nbsp; [HiveOS](#hiveos)

</div>

[![Mouillay GPU Miner on Windows with TENRAI selected and two GPUs ready to start](https://poolmouillay.com/downloads/gpu/screenshots/gpu-interface-1.27.1.png)](https://poolmouillay.com/miners/gpu/#readme)

*Windows GUI 1.27.1 showing an RTX 5070 and an RTX 3070 before mining starts.*

## Downloads

| Platform | Package | Start here |
| --- | --- | --- |
| Windows x64 | [GUI and console](https://github.com/poolmouillay/Mouillay-GPU-Miner/releases/download/v1.27.5/Mouillay-GPU-Miner-1.27.5-windows.zip) | Extract the ZIP and open `MouillayGPUMinerGUI.exe` |
| Linux x86-64 | [Console](https://github.com/poolmouillay/Mouillay-GPU-Miner/releases/download/v1.27.5/Mouillay-GPU-Miner-1.27.5-linux-x86_64.tar.gz) | Extract the archive on a system with glibc 2.35 or later |
| Docker · Linux amd64 | [Container image](https://github.com/poolmouillay/Mouillay-GPU-Miner/releases/download/v1.27.5/Mouillay-GPU-Miner-1.27.5-docker-linux-amd64.tar.gz) | Load the image with [Docker](#docker) |
| HiveOS | [Custom miner](https://github.com/poolmouillay/Mouillay-GPU-Miner/releases/download/v1.27.5/mouillay-1.27.5.tar.gz) | Copy the [installation URL](#hiveos) into your Flight Sheet |

These packages are for **1.27.5**. The miner detects CPU capabilities automatically. GitHub’s “Source code” archives contain only the repository documentation.

## Windows GUI

1. **Choose a coin.** Select a tab at the top or open **Crypto per GPU** to assign coins individually.
2. **Set your payout address.** Enter a public wallet address for that coin and a worker name. Keep a preset pool or enter a compatible Stratum endpoint. A backup pool is optional.
3. **Select your GPUs and click Start.** Allow time for dataset preparation. Check **GPU statistics** for each card and **Pool shares** for accepted work.

**Hashrate** shows the last 10 seconds. **Compute** measures speed while the GPU is calculating. A gap between them can indicate time spent waiting for work. **Game mode** can pause or reduce mining while selected games run.

## GPU compatibility

| GPU family | Support |
| --- | --- |
| GeForce GTX 10 and 16, RTX 20, 30, 40 and 50 | PEARL, QUANTUS, PARANO1D, PROXIMA and NEB on compatible desktop and laptop models |
| Quadro RTX, RTX A-series, RTX Ada, RTX PRO Blackwell, Ampere A-series and Ada L-series | The same five coins on supported Turing cards and GPUs with CUDA compute capability 8.6, 8.9 or 12.0 |
| GeForce GTX 900, older Quadro and Tesla, A100-class and Hopper | PEARL portable mode where startup checks pass |
| AMD Radeon RX 400 and 500, Vega, RX 5000 through RX 9000 | Experimental OpenCL support on Windows and Linux |
| Intel integrated and discrete GPUs | Experimental OpenCL support on Windows and Linux |

**TENRAI (TenQ)** is experimental. It uses CUDA on supported NVIDIA cards or OpenCL on compatible AMD and NVIDIA cards. Availability depends on your driver, GPU and memory. Run `--list-devices` before choosing GPU IDs.

## Terminal

Open a terminal in the extracted folder. Run the first command to list devices. Then pick **one** mining command, replace the wallet placeholder and change `rig1` to your worker name. Stop with **Ctrl+C**.

### Windows PowerShell

```powershell
.\MouillayMiner.exe --list-devices
.\MouillayMiner.exe --algorithm TENRAI --devices all --user YOUR_TRAI_ADDRESS.rig1
.\MouillayMiner.exe --algorithm PEARL --devices 0 --pool poolmouillay.com:3360 --user YOUR_PEARL_ADDRESS.rig1
```

### Linux Bash

```bash
./MouillayMiner --list-devices
./MouillayMiner --algorithm TENRAI --devices all --user YOUR_TRAI_ADDRESS.rig1
./MouillayMiner --algorithm PEARL --devices 0 --pool poolmouillay.com:3360 --user YOUR_PEARL_ADDRESS.rig1
```

You can also edit `ALGORITHM`, `WALLET` and `POOL` in `START_MINER.bat` on Windows or `START_MINER.sh` on Linux. For a subset of cards, use `--devices 0,1`.

### Coins and pools

Use the values below with either executable. Other compatible pools work too. Follow your pool’s login format and port instructions.

| `--algorithm` | `--pool` | `--user` | HiveOS algorithm |
| --- | --- | --- | --- |
| `PEARL` | `poolmouillay.com:3360` | `YOUR_PEARL_ADDRESS.rig1` | `pearlhash` |
| `QUANTUS` | `poolmouillay.com:3370` | `YOUR_QUANTUS_ADDRESS.rig1` | `quantus` |
| `NOID` (PARANO1D) | Your NOID pool’s host and port | `YOUR_NOID_ADDRESS.rig1` | `noid` |
| `PROXIMA` | `poolmouillay.com:3400` | `a/YOUR_PROX_ADDRESS.rig1` | `proxima` |
| `NEB` | `poolmouillay.com:3460` | `YOUR_NEB_ADDRESS.rig1` | `neb` |
| `TENRAI` | `poolmouillay.com:28741` (TLS) | `YOUR_TRAI_ADDRESS.rig1` | `tenq` |

- **PEARL + NOCK** — For merge mining on a compatible pool, use `YOUR_PEARL_ADDRESS+YOUR_NOCK_ADDRESS.rig1`.
- **PROXIMA** — Use your 64-character hexadecimal address. The miner accepts it with or without the `a/` prefix.
- **TENRAI** — Use a `trai1` address. Omit `--pool` for PoolMouillay PPLNS or use `--pool solo` for solo mining. Add `--check` to validate the configuration offline.

## Crypto per GPU

To mine PEARL on GPU 0 and PROXIMA on GPU 1, save the following as `mixed-mining.json`. Replace both addresses and verify your device IDs.

```json
{
  "assignments": [
    {
      "algorithm": "PEARL",
      "devices": "0",
      "pool": "poolmouillay.com:3360",
      "user": "YOUR_PEARL_ADDRESS.rig1"
    },
    {
      "algorithm": "PROXIMA",
      "devices": "1",
      "pool": "poolmouillay.com:3400",
      "user": "a/YOUR_PROX_ADDRESS.rig1"
    }
  ]
}
```

Run `.\MouillayMiner.exe --mixed-config mixed-mining.json` on Windows or `./MouillayMiner --mixed-config mixed-mining.json` on Linux. Append `--check` to validate the assignments before mining.

## Docker

On a Linux host with NVIDIA GPU access configured for Docker, load the image and run TENRAI with your own wallet.

```bash
docker load -i Mouillay-GPU-Miner-1.27.5-docker-linux-amd64.tar.gz
docker run --rm --gpus all mouillay-gpu-miner:1.27.5 --algorithm TENRAI --devices all --user YOUR_TRAI_ADDRESS.rig1
```

## HiveOS

Select your wallet, set **Pool** to **Configure in miner** and choose **Custom** as the miner. This example uses PEARL.

| Flight Sheet field | Value |
| --- | --- |
| Miner name | `mouillay` |
| Installation URL | `https://poolmouillay.com/downloads/gpu/1.27.5/mouillay-1.27.5.tar.gz` |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `poolmouillay.com:3360` |
| Pass | `x` |
| Extra config arguments | Optional. Leave blank for this example. |

For another coin, change the wallet, algorithm and pool together using the [coin table](#coins-and-pools). If HiveOS cannot identify the coin, set the algorithm explicitly in **Extra config arguments**, for example `algorithm=PROXIMA`.

## Fees

The developer fee applies to active mining time across all six coins. It is **0.5% on PoolMouillay** and **1% on other pools**. Pool fees are separate.

[Compare GPU benchmarks](https://benchmark.poolmouillay.com/) · [Release history](https://poolmouillay.com/miners/gpu/#releases)
