# Third-party notices

wtfminer is closed source. It contains, or is distributed with, the third-party components below. Each component keeps its own license; nothing in wtfminer's LICENSE restricts them.

## NVIDIA CUDA Runtime

wtfminer statically links the CUDA Runtime library (`cudart_static`) from the NVIDIA CUDA Toolkit, as allowed by the redistribution terms of the [NVIDIA CUDA Toolkit EULA](https://docs.nvidia.com/cuda/eula/). The CUDA Runtime is © NVIDIA Corporation.

## krig-miner (optional, downloaded on demand)

wtfminer does not include krig-miner. When you add `--cmp-mem405` on a rig with CMP cards, the HiveOS scripts download the official **krig-miner 1.8.2** release from Kryptex (<https://github.com/kryptex/krig-miner/releases/tag/v1.8.2>) once and check its SHA-256. They run it for about one second per boot to lock CMP memory at 405 MHz; it is pointed at an unreachable pool and never mines. krig-miner is Kryptex's software under its own license.

## Rust crates

These crates are statically linked into the binary. Their full license texts are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

| Crate | Version | License |
|---|---|---|
| anstream | 1.0.1 | MIT OR Apache-2.0 |
| anstyle | 1.0.15 | MIT OR Apache-2.0 |
| anstyle-parse | 1.0.1 | MIT OR Apache-2.0 |
| anstyle-query | 1.1.6 | MIT OR Apache-2.0 |
| anyhow | 1.0.105 | MIT OR Apache-2.0 |
| blake2 | 0.11.0 | MIT OR Apache-2.0 |
| block-buffer | 0.12.1 | MIT OR Apache-2.0 |
| bytes | 1.12.2 | MIT |
| cfg-if | 1.0.5 | MIT OR Apache-2.0 |
| clap | 4.6.10 | MIT OR Apache-2.0 |
| clap_builder | 4.6.10 | MIT OR Apache-2.0 |
| clap_derive | 4.6.9 | MIT OR Apache-2.0 |
| clap_lex | 1.1.2 | MIT OR Apache-2.0 |
| cmov | 0.5.4 | Apache-2.0 OR MIT |
| colorchoice | 1.0.6 | MIT OR Apache-2.0 |
| const-oid | 0.10.3 | Apache-2.0 OR MIT |
| cpufeatures | 0.3.1 | MIT OR Apache-2.0 |
| crypto-common | 0.2.2 | MIT OR Apache-2.0 |
| ctutils | 0.4.8 | Apache-2.0 OR MIT |
| digest | 0.11.3 | MIT OR Apache-2.0 |
| errno | 0.3.15 | MIT OR Apache-2.0 |
| getrandom | 0.2.17 | MIT OR Apache-2.0 |
| heck | 0.5.0 | MIT OR Apache-2.0 |
| hex | 0.4.3 | MIT OR Apache-2.0 |
| hybrid-array | 0.4.15 | MIT OR Apache-2.0 |
| is_terminal_polyfill | 1.70.2 | MIT OR Apache-2.0 |
| itoa | 1.0.19 | MIT OR Apache-2.0 |
| libc | 0.2.191 | MIT OR Apache-2.0 |
| memchr | 2.8.3 | Unlicense OR MIT |
| mio | 1.2.5 | MIT |
| once_cell | 1.21.4 | MIT OR Apache-2.0 |
| pin-project-lite | 0.2.19 | Apache-2.0 OR MIT |
| proc-macro2 | 1.0.107 | MIT OR Apache-2.0 |
| quote | 1.0.47 | MIT OR Apache-2.0 |
| ring | 0.17.14 | Apache-2.0 AND ISC |
| rustls | 0.23.48 | Apache-2.0 OR ISC OR MIT |
| rustls-pki-types | 1.16.0 | MIT OR Apache-2.0 |
| rustls-webpki | 0.103.17 | ISC |
| serde_core | 1.0.229 | MIT OR Apache-2.0 |
| serde_json | 1.0.154 | MIT OR Apache-2.0 |
| sha2 | 0.11.3 | MIT OR Apache-2.0 |
| signal-hook-registry | 1.4.8 | MIT OR Apache-2.0 |
| socket2 | 0.6.5 | MIT OR Apache-2.0 |
| strsim | 0.11.1 | MIT |
| subtle | 2.6.1 | BSD-3-Clause |
| syn | 3.0.10 | MIT OR Apache-2.0 |
| tokio | 1.54.1 | MIT |
| tokio-macros | 2.7.2 | MIT |
| tokio-rustls | 0.26.6 | MIT OR Apache-2.0 |
| typenum | 1.20.1 | MIT OR Apache-2.0 |
| unicode-ident | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 |
| untrusted | 0.9.0 | ISC |
| utf8parse | 0.2.2 | Apache-2.0 OR MIT |
| webpki-roots | 1.0.12 | CDLA-Permissive-2.0 |
| zeroize | 1.9.2 | Apache-2.0 OR MIT |
| zmij | 1.0.23 | MIT |

`webpki-roots` contains Mozilla's root certificate list, licensed under CDLA-Permissive-2.0.

## Algorithm and protocol references

- **SMW-16/2048 v1 (MX10) and the SMW/1 pool protocol:** wtfminer implements them from the Solvyren reference implementation and documentation (NYCTEAM/solvyren-svy, released under the Unlicense). wtfminer contains no code from it.
- **IMAD-based additions:** the idea of doing integer additions on the GPU's multiply-add units, which frees the integer ALU for SHA-256 and BLAKE2s logic, came from [svyminer](https://github.com/Pro7as/svyminer) (MIT). wtfminer's kernels are its own implementation and contain no svyminer code.
