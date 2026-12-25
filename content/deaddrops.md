---
title: DPRK dead drops, live
build:
  list: never
---

Some DPRK loaders don't carry their C2. They read it from a public blockchain when they run, so the chain says where the operator's servers are right now, and every change the operator made is a dated transaction that can't be taken back. This page is that data, read straight from the chains each time the site builds, several times a day.

It is produced by [`prowl deaddrop`](https://github.com/n4uu/prowl#blockchain-dead-drops), which only talks to Blockscout, TronGrid and public BSC and Polygon nodes. Nothing here comes from the operator's servers, no stage is downloaded, and no address on this page has been contacted. The addresses are rented VPS IPs and get reassigned; use the dates.

- [PolinRider](#polinrider): NullReceiver wallets, the Ethereum index for BSC stages, the TRON indexes and the BSC writer. Background in [the on-chain changelog](/2026/polinrider-rat-changelog-on-chain/) and [part 2](/2026/polinrider-tron-to-nullreceiver/). CSV: [polinrider-c2-live.csv](/iocs/polinrider-c2-live.csv), one row per C2 period.
- [The fake-interview resolvers on Polygon](#polygon): six contracts holding each team's C2 and the collector's. Background in [One wallet, six contracts](/2026/ottercandy-polygon-address-book/). CSV: [ottercandy-resolvers-live.csv](/iocs/ottercandy-resolvers-live.csv), every write to every contract.

Both CSVs are not defanged; `current` marks the live value.

## PolinRider {#polinrider}

{{< deaddrops >}}

## The fake-interview resolvers on Polygon {#polygon}

Each contract maps a 31-character hex key, the one the loader and the RAT ask for, and a label for the operator, to the same URL.

{{< resolvers >}}

The full history is in two CSVs, rebuilt on every build: every [resolver write](/iocs/ottercandy-resolvers-live.csv) and every [ErrTraffic panel domain](/iocs/errtraffic-panel-domains-live.csv), each with its block and transaction.
