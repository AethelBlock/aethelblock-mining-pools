# AethelBlock Mining Pools

AethelBlock is an independent multi-coin mining pool. This catalog covers 16 proof-of-work coins and provides separate Stratum endpoints for PPLNS and SOLO mining.

[Pool website](https://www.aethelblock.com/) · [Public pool API](https://aethelblock.com/api/pools)

## Supported coins

The pool charges 1% in both modes for every coin in this table. Minimum payouts apply per coin and mode. The connection details were checked against the public API on 16 November 2026; NEB was added on 23 November 2026. Nember settings were checked on 8 December 2026.

| Coin | Algorithm | PPLNS host and port | SOLO host and port | Minimum payout |
| --- | --- | --- | --- | --- |
| [Aeternity (AE)](https://www.aethelblock.com/aeternity?lang=en) | Cuckoo Cycle | `ae-pool.aethelblock.com:3070` | `ae-solo.aethelblock.com:3071` | 10 AE |
| [Alephium (ALPH)](https://www.aethelblock.com/alephium?lang=en) | Blake3 | `alph-pool.aethelblock.com:3072` | `alph-solo.aethelblock.com:3073` | 0.1 ALPH |
| [Beam (BEAM)](https://www.aethelblock.com/beam?lang=en) | BeamHash III | `beam-pool.aethelblock.com:3064` | `beam-solo.aethelblock.com:3065` | 5 BEAM |
| [Bitcoin (BTC)](https://www.aethelblock.com/btc/?lang=en) | SHA-256 | `btc-pool.aethelblock.com:3076` | `btc-solo.aethelblock.com:3077` | 0.005 BTC |
| [Ergo (ERG)](https://www.aethelblock.com/ergo?lang=en) | Autolykos2 | `erg-pool.aethelblock.com:3056` | `erg-solo.aethelblock.com:3057` | 1 ERG |
| [Ethereum Classic (ETC)](https://www.aethelblock.com/ethereum-classic/?lang=en) | Etchash | `etc-pool.aethelblock.com:3074` | `etc-solo.aethelblock.com:3075` | 0.1 ETC |
| [Gaelium (GAEL)](https://www.aethelblock.com/gaelium/?lang=en) | KawPoW | `gael-pool.aethelblock.com:3078` | `gael-solo.aethelblock.com:3079` | 100 GAEL |
| [Nember (NEMB)](https://aethelblock.com/nember/index.html?mode=pplns&lang=en) | EmberPow | `nemb-pool.aethelblock.com:3086` | `nemb-solo.aethelblock.com:3087` | 1 NEMB |
| [Neural Engine Byte (NEB)](https://aethelblock.com/neb/?lang=en) | NEBHash v2 | `neb-pool.aethelblock.com:3084` | `neb-solo.aethelblock.com:3085` | 0.1 NEB |
| [NEX Chain (NEXC)](https://www.aethelblock.com/nex-chain/?lang=en) | Ethash | `nexc-pool.aethelblock.com:3082` | `nexc-solo.aethelblock.com:3083` | 1 NEXC |
| [Pearl (PRL)](https://www.aethelblock.com/pearl?lang=en) | PearlHash | `prl-pool.aethelblock.com:3333` | `prl-solo.aethelblock.com:3334` | 1 PRL |
| [Quantus (QTC)](https://www.aethelblock.com/quantus?lang=en) | QPoW / Poseidon2 | `quantus-pool.aethelblock.com:3068` | `quantus-solo.aethelblock.com:3069` | 0.1 QTC |
| [Ravencoin (RVN)](https://www.aethelblock.com/ravencoin?lang=en) | KawPoW | `rvn-pool.aethelblock.com:3060` | `rvn-solo.aethelblock.com:3061` | 10 RVN |
| [Monero (XMR)](https://www.aethelblock.com/monero/?lang=en) | RandomX | `xmr-pool.aethelblock.com:3080` | `xmr-solo.aethelblock.com:3081` | 0.01 XMR |
| [Neurai (XNA)](https://www.aethelblock.com/neurai?lang=en) | KawPoW | `xna-pool.aethelblock.com:3062` | `xna-solo.aethelblock.com:3063` | 1,000 XNA |
| [Zano (ZANO)](https://www.aethelblock.com/zano?lang=en) | ProgPoWZ | `zano-pool.aethelblock.com:3066` | `zano-solo.aethelblock.com:3067` | 0.3 ZANO |

## Nember (NEMB)

Nember uses EmberPow. PPLNS and SOLO each have a 1% fee and minimum payout of 1 NEMB. See the [Nember setup and statistics page](https://aethelblock.com/nember/index.html?mode=pplns&lang=en) and [dedicated Nember guide](https://github.com/AethelBlock/aethelblock-nemb-mining-pool). Public API IDs are `nemb-pplns` and `nemb-solo`.

## Neural Engine Byte (NEB)

NEB is available in PPLNS and SOLO modes with a 1% pool fee and a minimum payout of 0.1 NEB. Automatic hourly payouts apply once mature rewards reach the minimum.

See the [NEB pool page and Suprminer setup](https://aethelblock.com/neb/?lang=en) or our [dedicated NEB configuration repository](https://github.com/AethelBlock/aethelblock-neb-mining-pool).

## Connect your miner

1. Open the coin page and choose PPLNS or SOLO. PPLNS distributes pool block rewards according to eligible shares in the payout window. In SOLO, the miner who finds a valid block earns its reward under the pool terms.
2. Choose software that supports the coin and algorithm. Use the matching host and port, your public receiving address for that coin, and the worker and protocol settings shown on the coin page. Use the URL syntax required by your mining software.
3. Check your miner log for an accepted share, then look up the same address in the matching mode on the pool dashboard. The coin page also shows the payout terms and threshold.

## Public pool data

The [JSON API](https://aethelblock.com/api/pools) provides a separate record for each coin and payout mode. For example, NEX Chain appears as `nexc-pplns` and `nexc-solo`. Each record includes the coin and algorithm, Stratum endpoint, pool fee, minimum payout and available statistics. Use the API for current values.

For configuration questions, contact [AethelBlock support](mailto:soporte@aethelblock.com).

