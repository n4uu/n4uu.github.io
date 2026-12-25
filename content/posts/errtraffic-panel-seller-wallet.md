---
title: "The ClickFix panel a DPRK team rents is run from the seller's own wallet"
date: 2026-12-25
draft: false
slug: "errtraffic-panel-seller-wallet"
description: "OtterCandy's team1 buys ClickFix traffic from ErrTraffic. The Polygon contract that tells the fake captcha where its panel is was deployed by the wallet Ctrl-Alt-Intel tied to ErrTraffic's seller, only that wallet can change it, and it changes it in the same minutes as the panels of other customers, Vidar among them."
tldr: "`admin()` on `0xB6bC9e1D…c1f2`, the panel contract behind team1's ClickFix lure, returns `0xcaf2c54e…7abf`, the wallet Ctrl-Alt-Intel identified as LenAI's, the actor selling ErrTraffic and Aeternum Loader. That wallet sent all 136 of the contract's updates. On 28 November and 14 December it moved team1's panel and other panels of its own to the same domain family within one to two minutes; in April it wrote `js-server[.]beer`, which ThreatFox lists as Vidar, into eight contracts in two minutes. Scanning Polygon for the template's event finds 146 contracts written by 35 wallets since December 2025, 54 of them by this one, five still active in December."
iocs: "/iocs/errtraffic-panel-seller-wallet.csv"
---

The [fake-interview operator's team1](/2026/ottercandy-polygon-address-book/) gets part of its victims from ClickFix overlays on compromised WordPress sites. [Newton Paul](https://newtonpaul.com/blog/dprk-contagious-interview-polygon-loader/) matched those overlays to ErrTraffic, a kit Push Security describes as sold as a service, and [Security Alliance](https://radar.securityalliance.org/tracing-contagious-interviews-git-and-clickfix-attacks-to-the-same-ottercandy-infrastructure/) concluded that "the operator rents the delivery". Separately, [Ctrl-Alt-Intel](https://ctrlaltintel.com/research/Aeternum-Part-1/) found the panel of Aeternum Loader, sold by the same actor as ErrTraffic, LenAI, and tied LenAI to a Polygon wallet, `0xcaf2c54e400437da717cf215181b170f65187abf`.

Nobody had put the two together. The contract team1's overlay reads its panel from belongs to that wallet, and that wallet is the one moving the panel, along with other customers' panels, often in the same minute.

## What the contract says

The overlay's script asks contract `0xB6bC9e1D0b2fB96Ab7C47E04Cb0BE477410bC1f2` for its panel address (I went through the overlay [last week](/2026/ottercandy-wallet-module-swaps-recipients/#the-wordpress-side)). The contract is a small variant of the template Ctrl-Alt-Intel documented for Aeternum: `getDomain()`, `updateDomain(string)`, an `admin()` that names the only address allowed to update, and an event, `DomainUpdated(string,string)`, with the old and the new value.

- `admin()` returns `0xcaf2c54e…7abf`.
- That wallet deployed it on 5 June 2026, after 907 earlier transactions.
- It sent every update I checked: the first (9 June), the last (14 December) and twelve picked at random from the 136 the contract has logged.

So the domain behind team1's lure is not set by team1. The seller sets it.

## The same hand, the same minutes

The wallet updates several panels in one sitting, and team1's is one of them:

| When (UTC) | team1's panel (`0xB6bC9e1D`) | The same wallet, other panels |
| --- | --- | --- |
| 28 Nov 02:38–02:39 | `codes-veri[.]beer` at 02:39:16 | `0x13574da2…21cf` to `rtc.codes-veri[.]beer` at 02:38 |
| 14 Dec 06:51–06:53 | `browser.older-codes[.]beer` at 06:51:52 | `0x1d7f164a…dc1c`, `0x4166d888…a161`, `0x8ff1ae79…901f` to `fgr.older-codes[.]beer` at 06:53, eight blocks apart |
| 17 Apr 10:11–10:13 | (not deployed yet) | `js-server[.]beer` into eight contracts in two minutes |

ThreatFox has `js-server[.]beer` as Vidar, which fits Sekoia's finding that one of ErrTraffic's Polygon clusters delivered Vidar. The panels are not independent rentals that each customer configures. They are one operation's infrastructure, rotated by its owner, with a DPRK operation as one of the tenants.

That doesn't say LenAI knows who the customer is, and SEAL's observation that the same overlay sent Windows and macOS visitors to different payloads suggests one panel can split traffic between customers. What it does say is that a crimeware vendor is running, by hand and on a public ledger, part of the delivery chain of a state-backed theft campaign.

## The wider picture

To see how far this goes, I scanned Polygon for the template's event with [`prowl topics`](https://github.com/n4uu/prowl#blockchain-dead-drops), with no address filter, from block 80,000,000 (8 December 2025) to 25 December 2026. The scan runs from a GitHub runner, where the public node answers, and the output is on prowl's [`scans` branch](https://github.com/n4uu/prowl/tree/scans/scans).

- 146 contracts emitted `DomainUpdated`. Ctrl-Alt-Intel counted 394 deployed with the same bytecode by February; most were never used.
- 121 of them share one 2,431-byte bytecode, among them the Aeternum contract Ctrl-Alt-Intel started from, `0x4d70C339…64B0`, also written by this wallet. team1's panel has its own, 1,489 bytes.
- 35 wallets wrote to them. `0xcaf2c54e…7abf` wrote to 54 of them, 418 updates, more than any other by far; the next writes 18.
- Five of its contracts changed in the last thirty days, all within the two sittings above.
- What the others store varies: plain panel domains, encrypted command strings like the Aeternum ones Ctrl-Alt-Intel decrypted, Cloudflare Workers hosts, a panel on a bare IP, a GitHub gist, and one Telegram bot URL.

## Watching it

The [live page](/deaddrops/#errtraffic) already follows team1's panel contract from its events, and the [indicators](/iocs/errtraffic-panel-seller-wallet.csv) list the wallet and its active contracts. For anyone tracking ErrTraffic, the wallet is the better watch point than any one contract: a new customer panel or a rotation shows up as a transaction from it, before any domain is seen in an overlay.

## Indicators

| Indicator | Role |
| --- | --- |
| `0xcaf2c54e400437da717cf215181b170f65187abf` (Polygon) | LenAI's wallet per Ctrl-Alt-Intel; `admin()` of team1's panel contract and writer of 54 `DomainUpdated` contracts |
| `0xB6bC9e1D0b2fB96Ab7C47E04Cb0BE477410bC1f2` (Polygon) | panel contract of the ErrTraffic overlay that hands out team1's command |
| `0x13574da2542f75980f2d3163851b2fcab5bb21cf`, `0x1d7f164a74cec1042a9b3117794e6b93752adc1c`, `0x4166d8888380faea0932e0156c11e0e75856a161`, `0x8ff1ae790b65549ced90e0d7608fe2b68357901f` (Polygon) | the same wallet's other panels active in November and December |
| `fgr.older-codes[.]beer`, `rtc.codes-veri[.]beer` | their current values, already on ThreatFox as `js.iclickfix` |

All 146 contracts with their writer, bytecode hash, first and last event and last value are in the [CSV](/iocs/errtraffic-panel-seller-wallet.csv).

## Sources

- Ctrl-Alt-Intel, [Aeternum Loader: When your C2 lives forever](https://ctrlaltintel.com/research/Aeternum-Part-1/) and [ErrTraffic](https://ctrlaltintel.com/research/ErrTraffic/)
- Newton Paul, ["DPRK's Contagious Interview Meets ErrTraffic"](https://newtonpaul.com/blog/dprk-contagious-interview-polygon-loader/) (29 October 2026)
- Security Alliance, ["Tracing Contagious Interview's Git and ClickFix attacks to the same OtterCandy infrastructure"](https://radar.securityalliance.org/tracing-contagious-interviews-git-and-clickfix-attacks-to-the-same-ottercandy-infrastructure/)
- Sekoia, [ErrTraffic](https://www.sekoia.com/blog/unveiling-errtraffic-inside-a-growing-clickfix-malware-distribution-framework)
- Polygon logs through the public Tenderly and dRPC nodes
