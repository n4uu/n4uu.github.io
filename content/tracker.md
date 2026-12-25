---
title: Contagious Interview tracker
build:
  list: never
---

Waves of the Contagious Interview campaign (also tracked as Famous Chollima, DeceptiveDevelopment, Void Dokkaebi) that I have either taken apart myself or seen reported with enough detail to place. Newest at the bottom. Values are defanged. Everything I analysed is also in the [CSV](/iocs/contagious-interview-tracker.csv).

"Analysed" means I had the samples and went through them statically. "Reported" means someone else published it and I have not checked it against samples yet.

Last updated 23 December 2026.

| First seen | Lure and delivery | Payload | Infrastructure | Status |
| --- | --- | --- | --- | --- |
| 2026-04-20 | not known | Node.js raw TCP backdoor, early build with an RC4 string array (`1bcf17ce…`) | `144.172.105[.]138:15152`, `cleverstack-ext30341.vercel[.]app` | Analysed, [post](/2026/raw-tcp-backdoor-cleverstack/#update-6-november-2026) |
| 2026-06 | not known | OtterCookie (socket.io RAT with upload modules) | `216.126.225[.]243:8085`, `:8086` | Analysed, [crumble validation](https://github.com/n4uu/crumble#validation-on-real-samples) |
| 2026-07-10 | cleverstack git hook lure; a Windows batch stage installs a portable Node.js and pulls the backdoor | Node.js raw TCP backdoor, newline-delimited JSON over plain TCP (`281d4d60…`, `6db4c3d2…`) | `5.230.122[.]63:15152`, `cleverstack-ext30341.vercel[.]app` | Analysed, [post](/2026/raw-tcp-backdoor-cleverstack/) |
| 2026-10-06 | PolinRider: the loaders stop reading TRON and read an Ethereum wallet whose 500-wei transactions point to a BSC block and a position in it | loader stages written by the same BSC account as the RAT builds | `0x596dcc9f…91bb` (Ethereum), BSC writer `0x9bc1…4509`; gas for the NullReceiver bot from `0xf97062cb…` | Analysed, [part 2](/2026/polinrider-tron-to-nullreceiver/), [live](/deaddrops/) |
| 2026-10-21 | Fake interview, `~/.vs_cache` loader that reads its C2 from a Polygon contract (EtherHiding); NetSupport client dropped later | OtterCandy RAT 1.5.5, wallet-patching module, PrintHost.exe collector, NetSupport Manager | six resolver contracts on Polygon, one per team plus the collector; current panels e.g. `80.190.73[.]17:5000`, `13.140.43[.]237:5000`, collector `150.241.203[.]68:7200` | Captured and reported by popkir ([SigmaHQ/sigma#6500](https://github.com/SigmaHQ/sigma/pull/6500)); analysed, [post](/2026/ottercandy-polygon-address-book/), [live](/deaddrops/#polygon) |
| 2026-11-01 | "Settle a payment": 13 fake coding tests, one per language, shipped as archives with `.git` included. A `post-checkout` hook fires on the `git checkout -b candidate/<your-name>` the README asks for | obfuscated loader carrying OtterCookie modules | `parallelchain-labs[.]com`; nine C2 hosts on ports 8085 to 8087, e.g. `144.172.94[.]202`, `172.86.125[.]98` | Analysed, [post](/2026/settle-a-payment-git-hook/) |
| 2026-11-07 | PolinRider / NullReceiver: EtherHiding JavaScript, some files posing as fonts | loader | `166.88.134[.]62:443` and others on ThreatFox | Reported by iljakrasnjanski, shmulc, Isk0o; six samples analysed, [part 2](/2026/polinrider-tron-to-nullreceiver/#nullreceiver-timed) |
| 2026-12-01 | OtterCookie-lineage "tiny loaders" stored in BSC calldata (TxDataHiding), XOR with a UUID key, reversed, `BCGZ1|` marker, base64 and gzip (scheme described by Red Asgard for DEV#POPPER) | loader fetching `/session/<token>` and running it in memory | `82.158.193[.]220:80` and `138.226.247[.]147:80`; written by two new BSC wallets, `0x8ae0a394…cb358` (7 transactions) and `0xf54c7aca…5837e` (8), 13 minutes apart | Reported by mboll_research; decoded, and [crumble v0.2.0](https://github.com/n4uu/crumble/releases/tag/v0.2.0) now deobfuscates and extracts them |
| 2026-12-04 | ErrTraffic ClickFix overlay on compromised WordPress sites, rented by the operator (Newton Paul, SEAL); campaign `f4683ebb`, staging on `updpkg[.]net` and `dist-cdn[.]net` | team1 loader, wallet module build 104 with transaction recipient swap, VantageSync 1.0.8 collector | team1 panel `13.140.43[.]237:5000`, `85.208.158[.]200:5000` since 11 December; ErrTraffic panel domain on Polygon `0xB6bC9e1D…c1f2` | Reported by Newton Paul and SEAL; module and collector analysed, [post](/2026/ottercandy-wallet-module-swaps-recipients/) |
| 2026-12-19 | PolinRider A10 in infected `next.config.mjs`, `postcss.config.mjs` and eslint configs, campaign tags `A10-*2955`, `A10-*1_2955`, `A10-*2_2955` | NullReceiver loader | same wallet, `0x1eEf0849…CEF3`, so the same C2 as the [live page](/deaddrops/#nullreceiver) (`95.135.181[.]103`) | Reported by Root0ne (eight files); read with [crumble v0.3.0](https://github.com/n4uu/crumble/releases/tag/v0.3.0), which now takes ES module configs and decodes the string blob |
