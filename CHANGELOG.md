# Changelog

## 2026-12-07 (sweep)

- +22 rows (Lazarus Group): 8 domain, 7 ipv4, 6 sha256, 1 url, from Michal Koczwara, Tracking Lazarus Group CryptoCore (substack, 2026-12-06), plus 7 host lookups. Rows 15,486 -> 15,499 after source merges and refreshed host data.
- Shodan: 0 query credits used.

## 2026-12-06 (sweep)

- +19 rows (DPRK, cluster unspecified): 7 md5, 6 url, 4 domain, 1 sha1, 1 sha256. Sources: Objective-See blog 0x84 (17), Medium analysis of a JavaScript file attributed to DPRK actors (2). Plus refreshed host data. Confirmed rows 14,500 -> 14,517 (the 8 Red Asgard wallets that dropped out of the lazarus.day re-index are retained via raw/extra.csv).
- Shodan: 0 query credits used.

## 2026-12-05 (sweep)

- +15 rows (Contagious Interview): 13 wallets, 8 ipv4, 11 sha256, 2 sha1, 2 email, 2 url, 1 domain, plus 7 host lookups. Sources: Redasgard (Hunting Lazarus pt 10), Full Check Security (PolinRider), JFrog (AccuraSoft fake interview), SafeDep, plus others via lazarus.day-indexed reports. Confirmed rows 14,485 -> 14,500.
- Shodan: 0 query credits used.

## 2026-12-04 (sweep)

- +9 rows: 8 sha256 and 1 ipv4 (Contagious Interview / PolinRider) from Full Check Security, PolinRider bot server editor injection (fullchecksecurity.com, 2026-12-04). Plus refreshed host data and source merges. Confirmed rows 14,478 -> 14,485.
- Shodan: 0 query credits used.

## 2026-12-03 (sweep)

- +11 rows: 7 sha1 and 4 sha256 (DPRK, cluster unspecified) from Very Serious Systems, Overlord campaign report (2026-12-02). Other changes are source merges and refreshed host data. Confirmed rows 14,469 -> 14,478.
- Shodan: 0 query credits used.

## 2026-12-02 (sweep)

- +42 rows: 41 domains and 1 wallet (UNC1069), from SEAL Radar weekly stats 25 Nov-1 Dec 2026 (radar.securityalliance.org). Confirmed rows 14,427 -> 14,469.
- Rows from the Stormshield trigram report and SEAL 4-11 Nov dropped out of the lazarus.day re-index; retained via raw/extra.csv with their original sources.
- Shodan: 0 query credits used.

## 2026-12-01 (sweep)

- +498 host rows (Shodan free host lookups of already-reported IPs; no new IOCs of other types from sources). Contagious Interview 169, Kimsuky 131, UNC1069 76, Lazarus 23, TraderTraitor 23, others 76.
- Shodan: 0 query credits used.

## 2026-12-01

Initial seed.

- sha256 2,978, domain 1,917, package 1,907, email 1,741, ipv4 1,328, wallet 1,243, url 1,106, md5 793, sha1 769, host 123, filename 8 (confirmed), plus 968 unconfirmed leads.
- Sources: OFAC SDN (DPRK cyber/laundering entries), FBI (Bybit, Stake, Harmony, Binance), DOJ, CISA joint advisories AA20-239A/AA20-301A/AA21-048A/AA22-108A/AA22-187A/AA23-040A/AA24-207A; ESET, Cisco Talos, Elastic, Volexity, Unit 42, Sophos and Neo23x0 IOC repos; lazarus.day-indexed DPRK reports Dec 2024–Nov 2026 re-verified against the original reports; kmsec DPRK npm tracker; Socket.
- Shodan: free host lookups only (0 query credits). Censys not connected.
