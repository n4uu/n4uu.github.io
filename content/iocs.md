---
title: Indicators
build:
  list: never
---

Everything here was reported to [abuse.ch](https://abuse.ch/) (ThreatFox, URLhaus, MalwareBazaar) under this handle. Values are defanged; each post links a CSV.

## ErrTraffic panels on Polygon (2025-12 to 2026-12)

| Indicator | Role | Platform |
| --- | --- | --- |
| `0xcaf2c54e400437da717cf215181b170f65187abf` (Polygon) | `admin()` of the panel contract behind team1's ClickFix overlay; writer of 54 `DomainUpdated` contracts | [live page](/deaddrops/#errtraffic) |

Every `DomainUpdated` contract found since December 2025, with its writer and last value, is in the [CSV](/iocs/errtraffic-panel-seller-wallet.csv). The panel domains themselves were already on ThreatFox.

## OtterCandy ClickFix route and the December wallet module (2026-12)

| Indicator | Role | Platform |
| --- | --- | --- |
| `hxxps://updpkg[.]net/w/f4683ebb`, `hxxps://dist-cdn[.]net/w/f4683ebb` and the `/f4683ebb`, `/p/f4683ebb` paths | campaign `f4683ebb` staging | ThreatFox |
| `hxxps://kkhf7a.s[.]gy/172c692dd8ca26cc` | team1 loader fallback | ThreatFox |

The hashes, the wallet module's server paths and the 91 hosts the ErrTraffic panel contract has pointed to since June are in the [CSV](/iocs/ottercandy-wallet-module-swaps-recipients.csv).

## OtterCandy fake-interview chain and its Polygon resolvers (2026-09 to 2026-12)

| Indicator | Role | Platform |
| --- | --- | --- |
| `0x4917f0f44be927e6e8b5e4c904a9dd98bfae8b76`, `0x5c00998365a57cd53ab5ea2963689a158dff6301`, `0x1a9700e5d74f64429594df53efcb6bc8c3936cb5`, `0x05a071fcccb797cff4eedce28d0ae9c01444dc1a`, `0xf4da4843ded8e82f3e7bd25290f4445000a4c4dd` | Polygon C2 resolvers, team1, team2, team3, team9, team10 | [live page](/deaddrops/#polygon) |
| `0xb5a3db644aad5124b17bf96c3782d5d7623b89fd` | Polygon resolver read by PrintHost.exe | [live page](/deaddrops/#polygon) |
| `0x62306bbaac0508d3be1647adeadc74ca43cacb41` | paid the five team deployers | [live page](/deaddrops/#polygon) |
| `13.140.43[.]225:5000`, `13.140.43[.]237:5000`, `13.140.40[.]208:5000`, `13.140.40[.]214:5000`, `45.59.163[.]43:5000`, `165.140.86[.]57:5000`, `66.235.168[.]14:5000`, `66.235.168[.]152:7200` | earlier and current panels that were on no feed | ThreatFox |

The rest, every contract write with its block and transaction included, is in the [CSV](/iocs/ottercandy-polygon-address-book.csv) and the [live CSV](/iocs/ottercandy-resolvers-live.csv).

## PolinRider after TRON (2026-10 to 2026-11)

| Indicator | Role | Platform |
| --- | --- | --- |
| `0x596dcc9fda875309ff85eba09cf5a97d8c7691bb` | Ethereum index for BSC stages | [live page](/deaddrops/) |
| `0xf97062cb1b6ffa18b88e9faea373ed288a87ecd0` | pays gas for the NullReceiver wallets | [live page](/deaddrops/) |
| `95.135.181[.]84` | NullReceiver C2 from 12 November to 9 December; `95.135.181[.]103` since 10 December (on ThreatFox from another reporter) | ThreatFox |
| `198.105.127[.]210:443`, `:80` | loader C2 for numeric campaign tags, May to June 2026 (socket.io, uploads) | ThreatFox |
| `23.27.202[.]27:443`, `:27017` | loader C2 for the remaining campaign tags, May to June 2026 | ThreatFox |

Everything else, including every build hash with its publish time, is in the [CSV](/iocs/polinrider-tron-to-nullreceiver.csv).

## Contagious Interview git hook lure (2026-11)

| Indicator | Role | Platform |
| --- | --- | --- |
| `hxxps://parallelchain-labs[.]com/settings/mac?flag=2` | stage fetched by a post-checkout hook, piped to sh | URLhaus |
| `hxxps://parallelchain-labs[.]com/settings/linux?flag=2` | stage fetched by a post-checkout hook, piped to sh | URLhaus |
| `hxxps://parallelchain-labs[.]com/settings/windows?flag=2` | stage fetched by a post-checkout hook, piped to cmd | URLhaus |

## Contagious Interview raw TCP backdoor (2026-07)

| Indicator | Role | Platform |
| --- | --- | --- |
| `5.230.122[.]63:15152` | C2, plain TCP | ThreatFox |
| `144.172.105[.]138:15152` | C2 of an earlier build (April), plain TCP | ThreatFox |
| `hxxp://cleverstack-ext30341.vercel[.]app/api/handle` | follow-up payloads | ThreatFox, URLhaus |
| `hxxp://cleverstack-ext30341.vercel[.]app/api/g?st=...` | backdoor download | URLhaus |
| `hxxp://cleverstack-ext30341.vercel[.]app/api/package` | package.json staging | ThreatFox |
| [`281d4d60fc99cf7f54819defb1c7c14b9202d46890936c4c6b9ebe3ddc75dd2f`](https://bazaar.abuse.ch/sample/281d4d60fc99cf7f54819defb1c7c14b9202d46890936c4c6b9ebe3ddc75dd2f/) | backdoor | MalwareBazaar |
| [`6db4c3d2ab56227d36eff59d1dc9e13eadf9959996fab1e0b04591cc5e637d04`](https://bazaar.abuse.ch/sample/6db4c3d2ab56227d36eff59d1dc9e13eadf9959996fab1e0b04591cc5e637d04/) | backdoor | MalwareBazaar |
| [`f101fda6093f12758efae630bc265d6bad71479249685b7503c05e707424a276`](https://bazaar.abuse.ch/sample/f101fda6093f12758efae630bc265d6bad71479249685b7503c05e707424a276/) | batch dropper | MalwareBazaar |

## OtterCookie (2026-06)

| Indicator | Role | Platform |
| --- | --- | --- |
| `216.126.225[.]243:8085` | upload server | ThreatFox |
| `216.126.225[.]243:8086` | upload server | ThreatFox |
| [`049300aa5dd774d6c984779a0570f59610399c71864b5d5c2605906db46ddeb9`](https://bazaar.abuse.ch/sample/049300aa5dd774d6c984779a0570f59610399c71864b5d5c2605906db46ddeb9/) | main script | MalwareBazaar |
