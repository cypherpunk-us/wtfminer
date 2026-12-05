# wtfminer

**An efficient NVIDIA miner for SVY (Solvyren, SMW-16/2048 v1)**, built for hashes per watt.

- **More hashes per watt.** *Recompute* mode needs almost no memory bandwidth, so you can lock the memory clock at its minimum and give the power budget to the core.
- **No bad shares.** The CPU re-checks every share before it is sent. An unstable overclock shows up as a `HW` count in the log; the pool never sees a bad share.
- **The official pool and stratum.** wtfminer connects to the official Solvyren pool (SMW/1 over TLS), to stratum pools over TCP or TLS, and to the SVY Home Pool bridge.
- **CMP 50HX ready.** Turing and CMP get their own kernel path. An optional HiveOS helper locks CMP memory at 405 MHz.
- **No wasted work on a new block.** GPUs drop the batches they are running for the old job the moment a new block arrives.
- **Transparent 2% dev fee.** The fee is measured in hashes, marked in the log, and kept out of your share counts (see [Dev fee](#dev-fee)).

## Measured results

Your results depend on silicon, cooling, driver and overclock. Figures are GPU-reported board power, mining live on a pool.

| GPU | Mode | Hashrate | Power | kH/W |
|---|---|---|---|---|
| RTX 4070 Ti SUPER | recompute, memory locked 810 MHz | 1.37 MH/s | 175 W | 7.8 |
| RTX 4070 Ti | recompute, memory locked 810 MHz | 1.16 MH/s | 147 W | 7.9 |
| RTX 4070 | recompute, memory locked 810 MHz | 0.94 MH/s | 138 W | 6.9 |
| CMP 50HX ¹ | recompute, memory 405 MHz, core 1605 | 0.58 MH/s | 101 W | 5.8 |

¹ CMP figures are from driver 610.43.03 with the CMP issue-rate limit lifted. On stock CMP drivers, expect less.

**Same 6-GPU RTX 40 rig, same overclock headroom:**

| Miner | Total | Power | kH/W |
|---|---|---|---|
| wtfminer (recompute, memory 810) | 6.52 MH/s | 868 W | **7.50** |
| suprminer | 7.08 MH/s | 975 W | 7.26 |

suprminer gets more raw hashrate from that rig; wtfminer gets more hashes per watt. When power is a large share of your revenue, efficiency is the number that pays.

## Requirements

- Linux x86-64 with an NVIDIA driver for CUDA 13 (R580 or newer; HiveOS works).
- Machine code is built for RTX 20 / CMP (Turing), RTX 30, RTX 40 and RTX 50 cards. RTX 30 and RTX 50 have not been measured yet: reports are welcome.

## Quick start

Official pool (pays your wallet directly):

```sh
./wtfminer -o tls://pool.solvyren.com:18444 -u SVY5YourWalletAddress.rig1
```

Stratum pool or SVY Home Pool bridge:

```sh
./wtfminer -o stratum+ssl://pool.example.com:port -u your_login.rig1 -p x
./wtfminer -o stratum+tcp://192.168.1.50:18580 -u rig1
```

Benchmark without a pool (no fee is mined):

```sh
./wtfminer --bench 60
```

wtfminer checks the wallet's checksum before it connects, so a mistyped address is caught at startup and never mined to.

## Options

| Option | Meaning |
|---|---|
| `-o URL` | Pool: `tls://host:port` (official SMW/1), `stratum+ssl://host:port`, `stratum+tcp://host:port` |
| `-u USER` | Official pool: `WALLET` or `WALLET.worker`. Stratum: your pool login |
| `-w NAME` | Worker name for the official pool (1–48 letters, digits, `_` or `-`) |
| `-p PASS` | Stratum password (default `x`) |
| `-d 0,1,2` | GPUs to use (default: all). Numbers match `nvidia-smi` when `CUDA_DEVICE_ORDER=PCI_BUS_ID` |
| `--mode` | `auto` (default), `recompute`, `half`, `store` (see below) |
| `-b N` | Nonces per kernel launch (default 512 per SM) |
| `--report S` | Seconds between hashrate lines (default 30) |
| `--stats-file F` | Write a JSON stats snapshot on every report |
| `--bench S` | Offline benchmark for S seconds |

## Modes, and how to tune for kH/W

| Mode | Memory traffic | Best for |
|---|---|---|
| `recompute` | almost none | **Best kH/W.** Lock the memory clock low (Ada: 810 MHz; CMP: 405 MHz) |
| `half` | moderate | Most raw hashrate on RTX 30/40 with the memory at stock |
| `store` | high | Rarely best; included for testing |
| `auto` | | `recompute` on Turing/CMP, `half` on newer cards |

Tuning recipe for RTX 40 in `recompute` mode:

1. Lock the memory at its minimum (810 MHz).
2. Lock the core around 2450–2625 MHz.
3. Add a core offset of +225 to +275.
4. Leave the power limit just above what the card draws.
5. Raise the offset in small steps (+25) and stop at the first `HW` error or driver error (Xid). Then step back one notch.

## HiveOS

Create a flight sheet with **Custom miner**:

| Field | Value |
|---|---|
| Miner name | `wtfminer` |
| Installation URL | the `wtfminer-0.3.0-hiveos.tar.gz` link from the [Releases](../../releases) page |
| Hash algorithm | `svy` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `tls://pool.solvyren.com:18444` |
| Extra config | optional: `--recompute`, `-d 0,1`, `--cmp-mem405` |

Hashrate, accepted/rejected shares, temperatures and fans appear in the HiveOS dashboard per GPU.

- **`--recompute`** turns on recompute mode. Lock the memory clock low in your OC profile to get the benefit.
- **Per-rig settings:** to set a mode on one rig only, put `export SVY_FUSED=0` (recompute) in `/home/user/wtfminer-rig.conf`.
- **`--cmp-mem405`** (CMP 50HX/70HX/90HX only, opt-in): locks CMP memory at 405 MHz once per boot, before mining starts. Measured on a CMP 50HX: about +6% hashrate and 7 W less per card.
  - It works only on driver **610.43.03**, the one it was tested on, and only on cards whose memory is in its boot state.
  - Leave the memory clock **empty** in the CMP OC profile; a HiveOS OC re-apply sends the memory back up until the next reboot.
  - It uses Kryptex's krig-miner for about one second and never mines with it. On first use it downloads krig-miner's official 1.8.2 release once (about 120 MB) and checks its SHA-256.
  - Log: `/var/log/miner/wtfminer/mem405.log`.

## Dev fee

wtfminer is free to use. **2% of all hashes** it computes are mined for the developer.

- **What it is measured in:** hashes, not time. The fee is exactly 2% of the work your GPUs do, at whatever hashrate they run.
- **How it runs:** 20 minutes after start, and then every 50 minutes, the GPUs switch to the official Solvyren pool (`tls://pool.solvyren.com:18444`, fallback `pool-eu`). They mine there to the developer's wallet until the fee reaches 2% of your hashes, about one minute. Then they switch back to your pool.
- **What you see in the log:**
  - every window starts with `[devfee] start` and ends with `[devfee] end`;
  - the `[stat]` line shows `(devfee)` while a window runs;
  - your accepted/rejected counts include your own shares only.
- **If the fee pool can't be reached:** the GPUs keep mining for you and try again 10 minutes later.
- **Your pool connection:** stratum users see it reconnect after each window.
- **Benchmarks:** `--bench` mines no fee.
- **Developer wallet:** `SVY5EbkJyEbkKMUPhaU9hw2NqPSBstbaUbupwGsrKJN6PisBxx7`

## Verifying downloads

Each release lists SHA-256 checksums in `SHA256SUMS`:

```sh
sha256sum -c SHA256SUMS
```

## Support

Open an issue with:
- your GPU model and driver version;
- the command line or flight sheet;
- the first 50 lines of the log.

## License

wtfminer is free to use and redistribute unmodified (see [LICENSE](LICENSE)). It is closed source.

Third-party components and their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
