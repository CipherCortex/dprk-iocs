# dprk-iocs analysis

Generated 2026-12-29 by `analyze.py` from the 14,940 confirmed rows in [iocs.csv](iocs.csv) (1,011 unconfirmed leads are excluded from every figure). ASN/country data: iptoasn.com. All numbers are computed; do not hand-edit. CSVs are in [analysis/](analysis/).

## 1. Clusters

| Cluster | Total | wallet | package | ipv4 | host | domain | url | email | sha256 | sha1 | md5 | filename |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Contagious Interview | 7521 | 42 | 1896 | 606 | 252 | 444 | 414 | 1575 | 1893 | 355 | 36 | 8 |
| Kimsuky | 1917 | 0 | 0 | 306 | 191 | 613 | 227 | 78 | 264 | 13 | 225 | 0 |
| Lazarus Group | 1479 | 301 | 11 | 152 | 61 | 165 | 194 | 5 | 301 | 189 | 100 | 0 |
| TraderTraitor | 1011 | 719 | 0 | 68 | 35 | 95 | 22 | 0 | 43 | 11 | 18 | 0 |
| UNC1069 | 573 | 1 | 0 | 87 | 78 | 368 | 7 | 1 | 29 | 1 | 1 | 0 |
| Andariel | 563 | 0 | 0 | 14 | 5 | 4 | 15 | 0 | 192 | 140 | 193 | 0 |
| BlueNoroff | 498 | 0 | 0 | 51 | 20 | 186 | 66 | 2 | 101 | 11 | 61 | 0 |
| Konni | 402 | 0 | 0 | 31 | 20 | 106 | 80 | 6 | 112 | 0 | 47 | 0 |
| DPRK (unspecified cluster) | 307 | 37 | 0 | 13 | 2 | 70 | 72 | 16 | 55 | 20 | 22 | 0 |
| APT37 | 256 | 0 | 0 | 31 | 16 | 44 | 24 | 3 | 44 | 15 | 79 | 0 |
| AppleJeus | 192 | 0 | 0 | 28 | 0 | 42 | 23 | 5 | 38 | 25 | 31 | 0 |
| DPRK laundering network | 146 | 146 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Moonstone Sleet | 75 | 0 | 0 | 2 | 1 | 25 | 20 | 0 | 26 | 0 | 1 | 0 |

Contagious Interview / Famous Chollima dominates by volume (50.3% of rows), driven by malicious npm packages, their publisher emails and file hashes. 479 indicators are attributed to more than one cluster by different sources; most common pairs: Contagious Interview; Lazarus Group (54), Lazarus Group; Konni (50), Kimsuky; Contagious Interview (49), Andariel; Lazarus Group (46), Kimsuky; Konni (31), Lazarus Group; Contagious Interview (25) ([cross_cluster_indicators.csv](analysis/cross_cluster_indicators.csv)).

## 2. Infrastructure: IPs, ASNs, blocks

1,393 unique IPv4s (1,389 listed as IPs plus 4 that appear only as URL hosts), in 318 ASNs and 70 countries. Top 10 ASNs hold 35.0%.

**Top ASNs**

| ASN | Org | IPs | % | Top clusters |
|---|---|---|---|---|
| AS14956 | ROUTERHOSTING - RouterHosting LLC | 94 | 6.7% | Contagious Interview:68, Lazarus Group:11, UNC1069:7 |
| AS22612 | NAMECHEAP-NET - Namecheap, Inc. | 78 | 5.6% | UNC1069:58, AppleJeus:8, Lazarus Group:7 |
| AS13335 | CLOUDFLARENET - Cloudflare, Inc. | 67 | 4.8% | Kimsuky:64, Lazarus Group:2, UNC1069:1 |
| AS54290 | HOSTWINDS - HostPapa | 48 | 3.4% | BlueNoroff:19, Kimsuky:14, Lazarus Group:10 |
| AS397423 | TIER-NET - Tier.Net Technologies LLC | 40 | 2.9% | Contagious Interview:37, DPRK (unspecified cluster):2, Lazarus Group:1 |
| AS24940 | HETZNER-AS Hetzner Online GmbH | 38 | 2.7% | Contagious Interview:28, Lazarus Group:5, Konni:4 |
| AS4766 | KIXS-AS-KR-KR - Korea Telecom | 33 | 2.4% | Kimsuky:24, Contagious Interview:10, APT37:3 |
| AS9009 | M247 M247 Europe SRL | 31 | 2.2% | Contagious Interview:15, TraderTraitor:8, Lazarus Group:3 |
| AS16276 | OVH OVH SAS | 29 | 2.1% | Contagious Interview:15, DPRK (unspecified cluster):4, Lazarus Group:3 |
| AS135377 | UCLOUD-HK-AS-AP - UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | 29 | 2.1% | Kimsuky:27, DPRK (unspecified cluster):2 |
| AS149440 | EVOXTSDNBHD-AS-AP - Evoxt Sdn. Bhd. | 28 | 2.0% | Contagious Interview:21, Lazarus Group:4, Kimsuky:3 |
| AS36352 | AS-COLOCROSSING - HostPapa | 25 | 1.8% | Contagious Interview:16, Lazarus Group:8, Kimsuky:2 |
| AS20473 | AS-VULTR - The Constant Company, LLC | 24 | 1.7% | Kimsuky:13, TraderTraitor:5, Lazarus Group:4 |
| AS3462 | HINET - Data Communication Business Group | 24 | 1.7% | Contagious Interview:20, Kimsuky:4 |
| AS45996 | DAOU-AS-KR-KR - DAOU TECHNOLOGY | 22 | 1.6% | Kimsuky:21, Andariel:1 |

**Countries:** US (653), KR (92), DE (73), GB (52), HK (41), RU (38), FR (35), RO (32), MY (29), NL (28), TW (25), LT (24).

Caveat: Cloudflare (67 IPs) and other CDN/shared-hosting addresses come from reports that list resolved IPs of attacker domains; they are front-end addresses, not attacker-owned servers, and should not be blocked on their own. Korea Telecom/KR hosting addresses are frequently compromised Korean servers (Kimsuky/APT37 tradecraft).

**Per-cluster hosting preference** (clusters with ≥10 IPs):

| Cluster | IPs | Top ASN orgs |
|---|---|---|
| Contagious Interview | 638 | ROUTERHOSTING - RouterHosting LLC (68); TIER-NET - Tier.Net Technologies LLC (37); HETZNER-AS Hetzner Online GmbH (28) |
| Kimsuky | 311 | CLOUDFLARENET - Cloudflare, Inc. (64); UCLOUD-HK-AS-AP - UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED (27); KIXS-AS-KR-KR - Korea Telecom (24) |
| Lazarus Group | 190 | ROUTERHOSTING - RouterHosting LLC (11); PETROSKY - PETROSKY CLOUD LLC (11); HOSTWINDS - HostPapa (10) |
| UNC1069 | 94 | NAMECHEAP-NET - Namecheap, Inc. (58); ROUTERHOSTING - RouterHosting LLC (7); HOSTWINDS - HostPapa (6) |
| TraderTraitor | 78 | M247 M247 Europe SRL (8); Sollutium-NL SOLLUTIUM EU Sp z.o.o. (8); AS-VULTR - The Constant Company, LLC (5) |
| BlueNoroff | 62 | HOSTWINDS - HostPapa (19); PETROSKY - PETROSKY CLOUD LLC (9); ASGHOSTNET GHOSTnet GmbH (5) |
| Konni | 45 | VDSINA SERVERS TECH FZCO (7); IS-AS-1 - Interserver, Inc (5); VDSINA-AS Hosting technology LTD (4) |
| APT37 | 33 | LGDACOM-KR - LG DACOM Corporation (6);  (5); HOSTWAY-AS-KR-KR - Hostway IDC (3) |
| AppleJeus | 28 | NAMECHEAP-NET - Namecheap, Inc. (8); AKAMAI-LINODE-AP - Akamai Connected Cloud (6);  (3) |
| Andariel | 17 | AS-VULTR - The Constant Company, LLC (3); M247 M247 Europe SRL (2); DAOU-AS-KR-KR - DAOU TECHNOLOGY (1) |
| DPRK (unspecified cluster) | 13 | OVH OVH SAS (4); UCLOUD-HK-AS-AP - UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED (2); HOSTWINDS - HostPapa (2) |

**Blocks.** 178 /24s contain 2+ listed IPs and 65 contain 3+. Densest /24s:

| /24 | IPs | ASN | Org | CC | Clusters |
|---|---|---|---|---|---|
| 192.64.119.0/24 | 12 | AS22612 | NAMECHEAP-NET - Namecheap, Inc. | US | UNC1069:10, Konni:1, Lazarus Group:1 |
| 27.102.137.0/24 | 11 | AS45996 | DAOU-AS-KR-KR - DAOU TECHNOLOGY | KR | Kimsuky:11 |
| 162.255.119.0/24 | 10 | AS22612 | NAMECHEAP-NET - Namecheap, Inc. | US | UNC1069:10 |
| 38.92.47.0/24 | 8 | AS397423 | TIER-NET - Tier.Net Technologies LLC | US | Contagious Interview:8 |
| 68.65.123.0/24 | 8 | AS22612 | NAMECHEAP-NET - Namecheap, Inc. | US | UNC1069:8 |
| 91.242.241.0/24 | 8 | AS62005 | BV-EU-AS BlueVPS OU | EE | Contagious Interview:8 |
| 152.26.229.0/24 | 7 | AS81 | NCREN - MCNC | US | Contagious Interview:7 |
| 27.102.113.0/24 | 6 | AS45996 | DAOU-AS-KR-KR - DAOU TECHNOLOGY | KR | Kimsuky:5, Andariel:1 |
| 66.235.168.0/24 | 6 | AS397423 | TIER-NET - Tier.Net Technologies LLC | US | Contagious Interview:6 |
| 165.140.86.0/24 | 6 | AS397423 | TIER-NET - Tier.Net Technologies LLC | US | Contagious Interview:6 |
| 185.27.134.0/24 | 6 | AS34119 | WILDCARD-AS Wildcard UK Limited | GB | Kimsuky:6, TraderTraitor:2 |
| 23.254.164.0/24 | 5 | AS54290 | HOSTWINDS - HostPapa | US | BlueNoroff:3, TraderTraitor:2, Lazarus Group:2 |

Adjacent/consecutive IP runs (gap ≤1): 26 runs covering 55 IPs; longest 4 (198.54.117.197–198.54.117.200). 110 IPs are attributed to more than one cluster.

## 3. Domains and hostnames

2,162 domains; 2,373 distinct hostnames across domains and URLs. Top TLDs: com (964), xyz (203), org (132), kr (128), us (105), online (56), ink (48), net (37), work (30), store (28), live (26), space (22).

**Free DNS / free hosting / PaaS** (140 hostnames): kro.kr (KR free DNS) (23), o-r.kr (KR free DNS) (23), n-e.kr (KR free DNS) (15), linkpc.net (13), dothome.co.kr (12), onrender.com (9), r-e.kr (KR free DNS) (9), servehttp.com (No-IP) (8), p-e.kr (KR free DNS) (8), publicvm.com (4), kesug.com (InfinityFree) (3), atwebpages.com (3), pe.kr (2), trycloudflare.com (2). Korean free subdomain services (n-e.kr, o-r.kr, p-e.kr, r-e.kr, kro.kr) are a Kimsuky/Konni signature.

**Lure keywords in hostnames:** api 101, meet 94, zoom 86, cloud 82, teams 55, naver 54, talent 52, mail 49, drive 42, assess 38, capital 25, driver 22, secure 19, crypto 18, update 17, wallet 15, login 15, interview 14.

Top TLDs per cluster:

| Cluster | Domains | Top TLDs |
|---|---|---|
| Kimsuky | 623 | .com 172; .xyz 134; .kr 104; .org 29; .work 26 |
| Contagious Interview | 462 | .com 238; .org 37; .ink 23; .us 21; .online 13 |
| UNC1069 | 380 | .com 181; .us 54; .xyz 24; .online 20; .live 18 |
| BlueNoroff | 203 | .com 95; .xyz 31; .us 22; .org 9; .online 7 |
| Lazarus Group | 183 | .com 93; .org 23; .net 12; .xyz 9; .kr 6 |
| TraderTraitor | 127 | .com 67; .org 12; .online 8; .net 4; .live 4 |
| Konni | 124 | .com 74; .kr 13; .net 10; .org 6; .de 3 |
| DPRK (unspecified cluster) | 70 | .com 28; .us 8; .global 6; .org 3; .in 3 |
| APT37 | 44 | .com 14; .kr 10; .ru 10; .org 4; .fr 1 |
| AppleJeus | 43 | .com 34; .org 3; .net 2; .site 1; .wiki 1 |
| Moonstone Sleet | 25 | .com 20; .org 2; .earth 1; .ai 1; .career 1 |
| Andariel | 4 | .com 2; .tech 1; .kr 1 |

## 4. URLs

1,164 URLs. Explicit ports: 1224 (42), 8080 (7), 3000 (7), 27017 (7), 8443 (6), 8000 (6), 8010 (4), 443 (4), 8082 (3), 8086 (2), 8087 (2), 4809 (2). Port-to-cluster: 1224: Contagious Interview 40, DPRK (unspecified cluster) 2; 8080: Contagious Interview 5, BlueNoroff 1; 3000: Contagious Interview 7; 27017: Contagious Interview 7; 8443: Kimsuky 5, BlueNoroff 1; 8000: BlueNoroff 2, Lazarus Group 2.
First path segments: `/` (143), `/b` (96), `/api` (74), `/scl` (33), `/wp-includes` (18), `/client` (17), `/wp-content` (16), `/update` (15), `/wp-admin` (13), `/settings` (12), `/visiodrive` (12), `/board` (11), `/uploads` (11), `/index.php` (11).

## 5. Malicious packages

1,907 packages (npm 1902, pypi 5). Registry state on 2026-12-29: security-holder 1328, live 572, n 5, removed 2. Common name substrings: log 189, tailwind 169, vite 115, react 114, logger 91, node 83, config 56, env 51, utils 45, express 42, form 33, pino 24, auth 23, sdk 23.
First-release months (observed): 2025-10 117, 2025-11 112, 2025-12 38, 2026-01 51, 2026-02 141, 2026-03 179, 2026-04 126, 2026-05 89, 2026-06 180, 2026-07 180, 2026-08 51, 2026-09 51, 2026-10 13, 2026-11 2. Publisher email domains: gmail.com (521), outlook.com (384), hotmail.com (207), proton.me (24), googlemail.com (10), freyaglam.shop (9), tandlplith.se (6), ukr.net (5).

## 6. Emails

1,691 emails. Domains: gmail.com (741), outlook.com (412), hotmail.com (216), proton.me (44), googlemail.com (10), freyaglam.shop (9), outlook.kr (7), tandlplith.se (6), ukr.net (5), officecombine.com (5), nxlog.tech (5), ondofinance.tech (5).

## 7. Wallets

1,246 addresses. Chains: ETH/EVM (870), BTC (295), TRX (74), SOL? (7). By source class: FBI/DOJ (967), OFAC (154), vendor/on-chain report (125). By incident/entity: Binance (2026) (661), Harmony Horizon (2022) (255), other / unspecified (87), Bybit (2025) (56), Cheil Credit Bank (OFAC 2025) (53), Blender.io mixer (46), Stake.com (2023) (33), Tian/Li launderers (20), Wu Huihui OTC (17), Tornado Cash (Semenov) (8), Ronin (2022) (8), Sinbad mixer (2).

## 8. Hashes

4,692 hashes (sha256 3,098, sha1 780, md5 814). By cluster: Contagious Interview 2284, Lazarus Group 590, Andariel 525, Kimsuky 502, BlueNoroff 173, Konni 159, APT37 138, DPRK (unspecified cluster) 97, AppleJeus 94, TraderTraitor 72.

## 9. Sources and agreement

Confidence: confirmed (7094), medium (5934), high (1912). Rows by number of independent sources: 1 source(s): 12,684, 2 source(s): 2,019, 3 source(s): 161, 4 source(s): 43, 5+ source(s): 33. 142 indicators are named by 3+ sources ([multi_source_indicators.csv](analysis/multi_source_indicators.csv)).

Top sources: kmsec DPRK npm tracker (4989), Socket Threat Research (1196), FBI (916), CISA (joint advisory) (720), Shodan (host lookup) (681), Genians (656), Security Alliance (SEAL) (645), ReversingLabs (478), ENKI (346), Recorded Future (311), Cisco Talos (301), Symantec (264), Validin (255), wezard4u (Sakai) (253), Kaspersky GReAT (253).

| Source | kmsec DPRK npm tracker | Socket Threat Research | FBI | CISA (joint advisory) | Genians | Security Alliance (SEAL) | ReversingLabs | ENKI |
|---|---|---|---|---|---|---|---|---|
| kmsec DPRK npm tracker | 4989 | 860 | 0 | 0 | 2 | 0 | 4 | 0 |
| Socket Threat Research | 860 | 1196 | 0 | 0 | 0 | 0 | 0 | 0 |
| FBI | 0 | 0 | 971 | 0 | 0 | 1 | 0 | 0 |
| CISA (joint advisory) | 0 | 0 | 0 | 720 | 0 | 0 | 0 | 0 |
| Genians | 2 | 0 | 0 | 0 | 656 | 0 | 0 | 4 |
| Security Alliance (SEAL) | 0 | 0 | 1 | 0 | 0 | 645 | 1 | 0 |
| ReversingLabs | 4 | 0 | 0 | 0 | 0 | 1 | 478 | 0 |
| ENKI | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 346 |

## 10. Timeline

`date_reported` is filled for 10,252 of 14,259 non-host rows (71.9%); the gap is the kmsec npm tracker, which has no per-entry publish date (those rows carry observed npm release dates instead). `date_observed_first` is filled for 4,978 rows. Median lag from first observed to reported (non-package rows with both dates): 46 days.

Rows reported per year: 2019 29, 2020 141, 2021 160, 2022 321, 2023 792, 2024 483, 2025 3,620, 2026 4,706. Peak months in the last 24 months: 2026-10 (1,060), 2025-10 (899), 2026-04 (705), 2025-11 (546), 2026-12 (512).

**Reported by month and cluster, last 24 months** (full series in [timeline_reported_by_month_cluster.csv](analysis/timeline_reported_by_month_cluster.csv); observed-date series in [timeline_observed_by_month_cluster.csv](analysis/timeline_observed_by_month_cluster.csv)):

| Month | Total | Contagious Interview | Kimsuky | Lazarus Group | TraderTraitor | UNC1069 | Andariel | BlueNoroff | Konni | DPRK | APT37 | AppleJeus | DPRK laundering network | Moonstone Sleet |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2024-12 | 184 | 6 | 114 | 22 |  |  | 1 |  | 2 |  | 16 |  |  | 23 |
| 2025-01 | 180 | 113 | 30 | 14 |  |  |  | 6 | 4 | 11 | 2 |  |  |  |
| 2025-02 | 324 | 97 | 52 | 34 | 52 |  |  |  | 16 | 61 | 8 |  |  | 4 |
| 2025-03 | 323 | 8 | 140 | 65 | 12 |  | 6 | 3 | 64 | 1 | 22 | 2 |  |  |
| 2025-04 | 313 | 94 | 63 | 36 | 34 |  |  | 8 | 43 | 35 |  |  |  |  |
| 2025-05 | 105 | 19 | 29 | 4 | 1 |  |  |  | 35 |  | 17 |  |  |  |
| 2025-06 | 361 | 141 | 76 |  |  |  |  | 138 |  | 4 | 2 |  |  |  |
| 2025-07 | 191 | 133 | 42 | 1 | 2 |  |  | 9 | 4 |  |  |  |  |  |
| 2025-08 | 112 | 5 | 33 | 4 |  |  |  | 33 | 3 |  | 16 |  |  | 18 |
| 2025-09 | 208 | 48 | 98 | 41 |  |  |  |  |  | 13 | 8 |  |  |  |
| 2025-10 | 899 | 670 | 18 | 122 |  |  |  | 86 |  | 3 |  |  |  |  |
| 2025-11 | 546 | 399 | 45 | 14 |  |  |  |  | 17 |  |  |  | 53 | 18 |
| 2025-12 | 58 | 4 | 36 | 10 |  |  |  |  |  |  | 8 |  |  |  |
| 2026-01 | 376 | 217 | 26 | 11 | 1 | 1 | 27 | 1 | 91 |  | 1 |  |  |  |
| 2026-02 | 477 | 249 |  | 208 |  | 10 |  |  |  | 2 | 8 |  |  |  |
| 2026-03 | 142 | 61 | 29 | 14 | 8 | 10 |  | 8 | 9 | 3 |  |  |  |  |
| 2026-04 | 705 | 350 | 70 | 29 | 14 | 167 |  | 32 |  | 38 | 5 |  |  |  |
| 2026-05 | 235 | 26 | 97 | 9 | 42 |  |  | 8 |  | 11 | 42 |  |  |  |
| 2026-06 | 256 | 152 | 30 | 16 | 1 |  |  | 19 |  | 24 | 14 |  |  |  |
| 2026-07 | 129 | 44 | 30 |  | 3 |  |  | 33 |  | 13 | 6 |  |  |  |
| 2026-08 | 197 | 17 | 72 | 46 |  | 24 |  |  |  | 38 |  |  |  |  |
| 2026-09 | 213 | 53 | 35 |  | 2 | 55 |  | 1 | 15 | 33 | 19 |  |  |  |
| 2026-10 | 1060 | 127 | 131 | 50 | 673 | 78 |  |  | 1 |  |  |  |  |  |
| 2026-11 | 404 | 96 | 221 |  | 38 | 47 |  |  |  | 2 |  |  |  |  |
| 2026-12 | 512 | 133 | 53 | 42 | 24 | 103 |  | 55 | 78 | 13 |  |  |  | 11 |

## 11. Shodan-pinned hosts

681 reported IPs are currently indexed by Shodan (free host lookups; no query credits). Most common open ports: 443 (371), 80 (363), 22 (213), 3389 (119), 2087 (93), 2083 (92), 8080 (87), 2086 (85), 2082 (84), 8443 (83), 2096 (78), 2095 (73).

## Coverage gaps

- **abuse.ch ThreatFox / MalwareBazaar / URLhaus** are not included: their APIs and browse pages now require an Auth-Key or browser verification, and none is configured. Adding a free abuse.ch key would add tagged BeaverTail/InvisibleFerret/Lazarus/Kimsuky rows.
- **Censys** is not connected (no API credentials), so hosts are pinned from Shodan only.
- **Before December 2024**, coverage is government advisories (CISA 2020–2024, OFAC, FBI), vendor IOC repos (ESET, Talos, Elastic, Volexity, Sophos, Neo23x0) and older Kimsuky/Lazarus data in those repos, not a full sweep of every vendor blog.
- **Paywalled / non-public** vendor portals (Mandiant Advantage, CrowdStrike Falcon, Recorded Future, AhnLab TIP full IOC lists, Microsoft Defender TI) are not used; only what the public post itself lists.
- Reports whose originals are PDFs behind scripts, image-only IOC tables, X/Telegram posts, or WeChat articles that block automated reads could not be machine-verified; their aggregator-listed values sit in [LEADS.md](LEADS.md) as `unverified`.
- Several big incident reports (e.g., Mandiant/Google GTIG, Microsoft) publish few or no indicators; their clusters are therefore under-represented relative to activity.
- MITRE ATT&CK groups G0032, G0082, G0094, G0067, G0138, G1036, G1049 and G1052 were used for cluster aliases only (ATT&CK publishes no indicators).
- DPRK IT-worker personas, emails and front-company domains are deliberately excluded unless tied to malicious activity (see [EXCLUSIONS.md](EXCLUSIONS.md)).
