# dprk-iocs

Open, sourced indicators of compromise for **North Korean (DPRK) state-linked cyber operations**: Lazarus, BlueNoroff/APT38, TraderTraitor, AppleJeus/Citrine Sleet, Andariel/APT45, Kimsuky/APT43, Konni, APT37/ScarCruft, Contagious Interview/Famous Chollima, Moonstone Sleet, UNC1069, plus OFAC-designated laundering facilitators. Maintained by [Cipher Cortex](https://ciphercortex.com/research) and updated daily.

Every row links to the public source that names it. Nothing here comes from private, TLP:AMBER/RED or employer data.

**Last updated:** 2026-12-23 · **Confirmed rows:** 14,805 · **Unconfirmed leads:** 1,009 · **Rows reported in the last 24 months:** 8,925

## Counts

| Type | Rows |
|---|---|
| sha256 | 3,022 |
| domain | 2,120 |
| package | 1,907 |
| email | 1,742 |
| ipv4 | 1,378 |
| wallet | 1,243 |
| url | 1,121 |
| md5 | 813 |
| sha1 | 779 |
| host | 672 |
| filename | 8 |

| Cluster | Aliases | Rows |
|---|---|---|
| [Contagious Interview](tables/contagious.md) | Famous Chollima, DeceptiveDevelopment, Void Dokkaebi, Tenacious Pungsan, DEV#POPPER, PurpleBravo, UNC5342, CL-STA-0240 (MITRE G1052) | 7,473 |
| [Kimsuky](tables/kimsuky.md) | APT43, Emerald Sleet, Velvet Chollima, THALLIUM, Black Banshee, TA427, Springtail, Sparkling Pisces (MITRE G0094) | 1,861 |
| [Lazarus Group](tables/lazarus.md) | Diamond Sleet, ZINC, Labyrinth Chollima, HIDDEN COBRA, NICKEL ACADEMY, Guardians of Peace (MITRE G0032) | 1,476 |
| [TraderTraitor](tables/tradertraitor.md) | Jade Sleet, Slow Pisces, UNC4899, Pukchong, TEMP.Hermit-adjacent | 976 |
| [UNC1069](tables/unc1069.md) | GTIG DPRK-nexus financially motivated cluster; overlaps CryptoCore/MASAN, BlueNoroff-adjacent | 644 |
| [Andariel](tables/andariel.md) | APT45, Onyx Sleet, Silent Chollima, PLUTONIUM, Stonefly, Jumpy Pisces (MITRE G0138) | 563 |
| [BlueNoroff](tables/bluenoroff.md) | APT38, Sapphire Sleet, Stardust Chollima, BeagleBoyz, COPERNICIUM, NICKEL GLADSTONE, CageyChameleon (MITRE G0082) | 435 |
| [DPRK (unspecified cluster)](tables/dprk.md) | Source attributes to North Korea without naming a cluster | 387 |
| [Konni](tables/konni.md) | Opal Sleet, TA406, Vedalia (overlaps Kimsuky/APT37) | 321 |
| [APT37](tables/apt37.md) | ScarCruft, Ricochet Chollima, InkySquid, Reaper, Group123, Moldy Pisces (MITRE G0067) | 256 |
| [AppleJeus](tables/applejeus.md) | Citrine Sleet, Gleaming Pisces, UNC4736, UNC1720, Golden Chollima (MITRE G1049) | 192 |
| [DPRK laundering network](WALLETS.md) | OFAC-designated facilitators of DPRK cyber-theft proceeds | 146 |
| [Moonstone Sleet](tables/moonstone.md) | Storm-1789 (MITRE G1036) | 75 |

Confidence: high 1,912, confirmed 7,009, medium 5,884. `high` = government source (OFAC, FBI, DOJ, CISA joint advisories, KrCERT/JPCERT); `confirmed` = security vendor research; `medium` = independent researcher, aggregator-listed or tracker data, or a vendor report that names DPRK without a specific cluster.

## Scope

- **In:** all DPRK state-linked clusters and their malware, infrastructure, malicious packages, and wallets used to steal or launder funds. Contagious Interview malware (BeaverTail, InvisibleFerret, OtterCookie, GolangGhost/PylangGhost, etc.) is in scope.
- **DPRK IT workers: excluded** unless a source ties the activity to malware, extortion, data theft, intrusion or other malicious activity beyond identity fraud and getting hired (cluster `DPRK IT workers (malicious)`, with the reason in Notes). OFAC IT-worker/revenue designations with no such tie are listed in [EXCLUSIONS.md](EXCLUSIONS.md), not in the IOC set.
- Wallets: OFAC SDN digital-currency addresses for DPRK cyber/laundering entries, FBI/DOJ statements (Harmony, Stake, Bybit, Binance), and on-chain reports. Addresses that a report labels as victim, exchange or recovery wallets are dropped.

## Files

- [iocs.csv](iocs.csv) / [iocs.json](iocs.json): every row, raw (not defanged). Fields: `type, indicator, cluster, aliases, date_reported, date_observed_first, date_observed_last, source_url, source_name, confidence, notes, added, section`.
- [tables/](tables/): one defanged Markdown table per cluster (IPs, domains, URLs, emails, hashes).
- [WALLETS.md](WALLETS.md), [PACKAGES.md](PACKAGES.md), [HOSTS.md](HOSTS.md) (Shodan-pinned hosts), [LEADS.md](LEADS.md) (unconfirmed/suspected).
- [ANALYSIS.md](ANALYSIS.md) and [analysis/](analysis/): computed metrics (blocks, ASNs, countries, clusters, source overlap, timeline, patterns, wallet chains).
- [CHANGELOG.md](CHANGELOG.md): daily sweep log.

**Dates.** `date_reported` = when the source published the indicator (earliest source if several). `date_observed_first/last` = first/last seen in activity **as the source states it** (e.g. ESET "first seen", FBI release dates, npm publish dates); blank when the source gives none. Never guessed.

## Sources

Top sources by rows: kmsec DPRK npm tracker (4,989), Socket Threat Research (1,196), FBI (916), CISA (joint advisory) (720), Shodan (host lookup) (672), Security Alliance (SEAL) (661), Genians (656), ReversingLabs (478), ENKI (346), Recorded Future (311), Cisco Talos (301), Validin (255), Kaspersky GReAT (253), wezard4u (Sakai) (247), ESET Research (235), Logpresso (213), Stormshield (201), Proofpoint (197), Symantec (187), GitLab Threat Intelligence (169), U.S. Treasury OFAC (154), AhnLab ASEC (148), Ransom-ISAC (133), Elastic Security Labs (129), Silent Push (126).

Government: OFAC SDN list, FBI/IC3, DOJ, CISA joint advisories AA20-239A, AA20-301A, AA21-048A, AA22-108A, AA22-187A, AA23-040A, AA24-207A. Vendor IOC repos: ESET malware-ioc, Cisco Talos IOCs, Elastic labs-releases, Volexity threat-intel, Unit 42 timely-threat-intel, SophosLabs, Neo23x0 signature-base. Report discovery for the last 24 months uses the [lazarus.day](https://lazarus.day) DPRK report index (CC BY-SA 4.0); every value taken from it was **re-checked against the original report text** and cites the original. Malicious npm packages: [kmsec DPRK npm tracker](https://dprk-research.kmsec.uk/) and Socket Threat Research.

## Coverage gaps

See the "Coverage gaps" section of [ANALYSIS.md](ANALYSIS.md).

## Analysis

Highlights (computed; full detail in [ANALYSIS.md](ANALYSIS.md)):

- **Volume by cluster:** Contagious Interview 7,473, Kimsuky 1,861, Lazarus Group 1,476, TraderTraitor 976, UNC1069 644, Andariel 563.
- **Hosting:** 1,382 unique IPv4s in 316 ASNs; top ASNs ROUTERHOSTING - RouterHosting LLC 94, NAMECHEAP-NET - Namecheap, Inc. 78, CLOUDFLARENET - Cloudflare, Inc. 67, HOSTWINDS - Hostwinds LLC. 48, TIER-NET - Tier.Net Technologies LLC 40. 65 /24s hold 3+ listed IPs.
- **Free infrastructure:** 135 hostnames on free DNS/hosting/PaaS; top kro.kr (KR free DNS) 23, o-r.kr (KR free DNS) 23, n-e.kr (KR free DNS) 15, linkpc.net 13.
- **URL ports:** 1224 (42), 8080 (7), 3000 (7), 27017 (7), 8443 (6), 8000 (6).
- **Packages:** 1,907 malicious packages; 1,330 already removed or replaced by npm security holders.
- **Wallets:** 1,243 addresses (ETH/EVM (867), BTC (295), TRX (74), SOL? (7)); by incident Binance (2026) (658), Harmony Horizon (2022) (255), other / unspecified (87), Bybit (2025) (56).
- **Agreement:** 137 indicators named by 3+ independent sources; 460 attributed to more than one cluster.
- **Timeline:** busiest recent months 2026-10 (1,060), 2025-10 (899), 2026-04 (763).

## Using this data

Defanged values in Markdown only. Before blocking, note that some DPRK infrastructure is compromised legitimate sites (called out in Notes), shared hosting or cloud services. Corrections and additions: open an issue with a public source link.

## License

MIT. Upstream sources keep their own terms; lazarus.day index data is CC BY-SA 4.0.
