# Changelog

## 2026-12-31 (sweep)

- +6 confirmed domain rows from Security Alliance (SEAL), weekly stats for the week of 23-29 Dec 2026, published as an X article on 2026-12-30 (https://x.com/_SEAL_Org/status/2138350133595283759):
  - Contagious Interview: rangertech[.]us, zoom[.]rangertech[.]us and device2[.]net, listed under a Contagious Interview report (a LinkedIn recruiter, a Calendly link and a fake Zoom update page).
  - UNC1069: teannslive[.]xyz, teansliue[.]co and tearnsliue[.]co, listed as "UNC1069, new fake Teams domains".
  - The same article lists nexaswap[.]me, helloworld[.]me, wegoexchange[.]site and easyswapnow[.]pro as infrastructure of an npm lure that SEAL says is "still not attributed", so those four were not added. SEAL gives no per-indicator observed dates, so observed dates were left blank.
- lazarus.day listing parse: new reports pushed older entries down the 2026 listing, and the last item on some listing pages absorbed tags from following page content. That re-tagged 107 indexed reports and would have re-clustered about 420 existing rows and pulled in 1 domain and 5 emails from two reports lazarus.day had tagged only as IT-worker activity. The domain, naenara[.]com, is a bad extraction of naenara[.]com[.]kp, a North Korean news site the Flare IT-worker report says was visited, not attacker infrastructure. The 5 emails are from a meowmfer post about a DPRK IT worker, which is outside the IT-worker scope rule. The lazarus.day verified and unverified outputs were kept from the 2026-12-30 run, so none of that churn or those rows were published.
- OFAC (2026-12-30 action is a Somalia executive order; no DPRK designation), IC3 (latest DPRK PSA still 2026-12-17), DOJ (nothing DPRK), FBI, CISA (KEV additions only), KrCERT (vendor patch notices only), NIS (no new DPRK indicator post), NPA, JPCERT, Socket, OpenSourceMalware, vendor feeds and X: no other new DPRK indicators. Several vendor RSS URLs still return 404, Securelist returned 403, and malspark.io did not respond.
- Net: confirmed rows 14,940 -> 14,946 (+6). Unconfirmed leads 1,011 -> 1,011. Hosts 681 -> 681.
- Shodan: free host lookups only, 0 new IPs to look up, 0 query credits used.

## 2026-12-29 (sweep)

- lazarus.day index repair: the sweep refreshes only listing pages 1-3, so 4 newer reports pushed older entries onto stale cached pages and 48 entries of the 2026 listing were missing (752 of 800). All 54 pages of the 2026 listing were re-fetched; the index now has 2,254 entries (1,653 reports in window). This brought back reports that had silently dropped out of the index and refreshed lazarus.day tags, which re-clustered 282 existing rows (e.g. Wiz "threat actors target crypto orgs" DPRK unspecified -> TraderTraitor; Kelp DAO hack Lazarus -> TraderTraitor; Genians Kimsuky AI/LLM report no longer also tagged Contagious Interview) and changed confidence on 49 rows (47 medium -> confirmed).
- +39 confirmed rows from reports that had been missing from the index:
  - Red Asgard, "Hunting Lazarus part 10: DEV#POPPER returns" (redasgard.com, 2026-11-13), Contagious Interview: 4 ipv4 (138[.]226[.]247[.]154, 147[.]189[.]169[.]26, 185[.]248[.]161[.]18, 94[.]249[.]185[.]106) plus 4 Shodan host rows, 4 sha256, 3 domains (chainmanamgentagency[.]info, blue-eagle-26751[.]zap[.]cloud, green-horse-42739[.]zap[.]cloud), 1 wallet (0xc24971414291ac130a8c758c96dc574da017b5a9).
  - Prophet Security, EtherHiding macOS blockchain C2 (prophetsecurity.ai, 2026-07-22), Contagious Interview (medium): 11 domains and 2 wallets (0x363aeaf1f67f1fb7abddc3f9806a301f1c64abe3, 0xA3a603F8a454a9c905b4c579Bb72628F7C15C2A0).
  - Very Serious Systems, "dprk-w2b-weapons-4-crypto" (research.veryserious.systems, 2026-06-13), Contagious Interview (medium): 3 urls (hxxp://167[.]88[.]167[.]54:8085/upload, hxxp://167[.]88[.]167[.]54:8087, an api[.]jsonstorage[.]net URL) and 1 sha256.
  - Silent Push, "NK construction" (silentpush.com, 2026-11-19), Contagious Interview: thegreathouse[.]us and 2 emails.
  - Constella, fake Homebrew ad infecting a possible Binance employee's Mac (constella.ai, 2026-11-11), DPRK unspecified (medium): macdev[.]slab[.]com, pilautfile[.]com.
  - Abnormal, PolinRider fake coding assignments (abnormal.ai, 2026-11-12), Contagious Interview (medium): 103[.]179[.]142[.]155.
- -58 rows from Group-IB, "Cyber Saga: In the Footsteps of the DPRK IT Workers" (group-ib.com/blog/dprk-fake-remote-developers): 55 persona emails and 3 domains (including the legitimate flosports[.]tv) had been labelled UNC1069 from stale lazarus.day tags. lazarus.day now tags the report itworker/Jasper Sleet only, and the report covers synthetic IT-worker identities with no malware or intrusion, so the rows fall outside the IT-worker scope rule.
- Held back via raw/manual-exclude.csv: the 16 SEAL "weekly stats 18-24 Nov 2026" domains that SEAL does not tie to DPRK (4 Malware-as-a-service fake Zoom pages, 11 "Fake meeting pages, unattributed", 1 fake gift-card store) came back with the report and were labelled UNC1069 again. They are excluded, matching the 2026-12-24 decision.
- Kept as leads: 41[.]216[.]188[.]11 (Cisco Talos UAT-12643, "suspected North Korea-aligned") would have become confirmed TraderTraitor from the lazarus.day copy; it stays a suspected lead. VULONE, "Inside a setup panel linked to suspected Kimsuky phishing infrastructure" (vulone.com, 2026-11-12) assesses only a possible association, so 27[.]102[.]137[.]144 (new) and 118[.]193[.]68[.]242 are suspected Kimsuky leads (raw/extra-leads.csv). +1 unverified lead from lazarus.day: teams[.]microsoft[.]lives02[.]run (Deep Code, Iranian hosting operator report, labelled TraderTraitor by the index).
- OFAC (SDN file last modified 2026-12-18; no 2026-12-28/29 action pages), IC3 (no new PSA), DOJ (nothing DPRK), FBI, CISA (KEV additions only), KrCERT (vendor patch notices only), NIS (2026 crypto-theft total of about $6.95B, no indicators), NPA, JPCERT, SEAL, Socket, OpenSourceMalware, vendor feeds and X: no other new DPRK indicators. Several vendor RSS URLs returned 404 (Genians EN, ENKI, S2W, Hunt.io, Validin, Trend Micro, Socket, GTIG, SEAL radar), and Securelist returned 403; their blog pages were checked instead where they loaded.
- Net: confirmed rows 14,959 -> 14,940 (+39, -58). Unconfirmed leads 1,009 -> 1,011. Hosts 677 -> 681.
- Shodan: free host lookups only (cached), 0 query credits used.

## 2026-12-28 (sweep)

- +56 confirmed rows, BlueNoroff (including +1 Shodan host row), from Symantec Threat Hunter Team (Broadcom), "Cloverworm: North Korean APT uses AI to Help Compromise More Than 1,900 Crypto and Financial Victims" (security.com, dated 2026-12-22, shared publicly on X 2026-12-28): 17 sha256 (AI-assisted log triage, Crunch wordlist generator, browser password decryptor, word filtering utility, 12 MSTeams SDK Update.scpt samples, install-siew-dai.sh trojanized AI installer), 2 new ipv4 (175[.]45[.]177[.]251, 83[.]136[.]210[.]229) plus 1 new Shodan host row (83[.]136[.]210[.]229, AS400897, FR, ports 443/22), 15 new domains (fake Zoom/Teams lure domains, kopiaiagent[.]com, yi[.]amt[.]land) and 21 urls (including hxxps://github[.]com/LINYIQ66/kopi-agent). 17 additional indicators from the report were already in the repo and merged Symantec as an extra source (including upgrading tezmslives[.]com from DPRK unspecified to BlueNoroff and adding BlueNoroff to 163[.]5[.]254[.]207 and 188[.]227[.]197[.]136). The report states campaign activity from at least November 2025 to mid-November 2026 without per-indicator first/last seen dates, so observed dates were left blank.
- +5 confirmed rows, Kimsuky (medium), from Sakai (wezard4u.tistory.com/429952, 2026-12-28), "북한 해킹 조직 김수키(Kimsuky) 소행인 2026년 귀속 연말정산 증명서류 위장 공격 분석" (2026 year-end tax settlement LNK disguise attack): 1 md5 (e20ebb78ee48016c1e1b02d9a5cb8261), 1 sha1 (8bf1d3981b539e62b3ae0c223c514265456e8c09), 1 sha256 (695b825b6ceaa00aa4c7faec988547c01aba49902967d279edbc332a517547e2), 1 url (hxxp://g0txv1jg[.]onlinewebshop[.]net/setting[.]dphp) and 1 domain (g0txv1jg[.]onlinewebshop[.]net). A second listed domain, nhis[.]wuaze[.]com, was already in the repo from Malspark (Konni) and gained Kimsuky + Sakai as an additional cluster/source.
- OFAC (no 2026-12-28 action page; SDN unchanged), IC3 (latest PSA 2026-12-17), DOJ (latest releases 2026-12-23, nothing DPRK), CISA, KrCERT, NPA, JPCERT, SEAL, vendor feeds and X: no other new DPRK indicators.
- Net: confirmed rows 14,898 -> 14,959 (+61). Unconfirmed leads 1,009 -> 1,009. Hosts 676 -> 677 (+1).
- Shodan: free host lookups only, 2 new IPs checked (1 indexed: 83[.]136[.]210[.]229), 0 query credits used.

## 2026-12-25 (sweep)

- +78 confirmed rows, all labelled Konni, from Malspark, "North Korean Hackers Left a Test Account on GitHub" (malspark.com, 2026-12-24), which follows a December 2026 GitPower/VelvetCake wave and ties it to the September campaign. The report says SOCRadar tied that campaign to Konni with moderate confidence and Genians tied it to Kimsuky, and that the new traces do not settle which name fits better. The pipeline labelled the report Konni. It picked up 10 domains from the report; the appendix tables are collapsed in the page, so the other indicators were added via raw/extra.csv after checking the appendix: 33 sha256, 17 further domains, 16 urls and 2 emails (moksihotel[@]outlook[.]com and omski01[@]proton[.]me). GitHub, GitLab and the FlipHTML5 flipbook are named by the report as legitimate services used for context, and were not added. The report gives sample dates (MalwareBazaar upload, file time, build time) but does not state first/last seen, so observed dates were left blank.
- The report says the Korean-language lures of a second builder are a weaker link to the same operator: shared hosting, task names and one GitPower server show a common playbook but do not prove the same operator. Those rows are kept as confirmed medium Konni because the report lists them in its indicator appendix and frames the activity as North Korean, and the caveat is recorded in the row notes.
- +1 confirmed domain, Kimsuky: surveillance-online[.]com, from blackorbird on X (2026-12-24), which tags the post #kimsuky and shows the defanged domain. The attached image is an infection-chain diagram and lists no further network indicators.
- Malspark was also merged as an extra source on dofamini[.]com[.]ua and 111[.]92[.]246[.]145. Because the new source is listed first, those rows now lead with Konni; both clusters remain on the IP, and dofamini[.]com[.]ua gained Konni beside Kimsuky.
- OFAC (SDN file last modified 2026-12-18; dated action pages for 2026-12-24 and 2026-12-25 were not found), IC3 (latest DPRK PSA still 2026-12-17, TraderTraitor/CITA Lab), DOJ (latest releases dated 2026-12-23, nothing DPRK), CISA (KEV additions only), Sakai (new posts are not DPRK), vendor feeds and X: no other new DPRK indicators. The Hacker News item on rewritten BLINDINGCAN covers the Gen Digital report already added on 2026-12-24 and lists no hashes. A 2026-12-25 post on the 1Password breach says the actor is unidentified and that no direct evidence attributes it to a DPRK group, so nothing was added from it.
- Net: confirmed rows 14,819 -> 14,898 (+79). Unconfirmed leads 1,009 -> 1,009. Hosts 676 -> 676.
- Shodan: free host lookups only, 0 new IPs to look up, 0 query credits used.

## 2026-12-24 (sweep)

- +17 confirmed rows, all Lazarus Group, from Gen Digital, "An almost complete Lazarus attack chain: new Sideloading, rewritten BLINDINGCAN, & Plugins" (gendigital.com, 2026-12-23): 15 sha256 (proxy loaders, service-hosted stager, new-generation BLINDINGCAN, keylogger plugins, App-Bound key retrieval launcher/module, ChromElevator) and 2 urls (hxxps://coolinfo[.]online/main[.]php, hxxps://directormanage[.]site/main[.]php). All 17 match the report's IOC section; the report gives no per-indicator observed dates.
- +9 confirmed rows, all Contagious Interview, from Moonlock Lab's X thread "BeaverTail update" (IOC list post, 2026-12-23): 5 sha256 (Git hook, ~/.task download, Node installer, loader, next stage) and 4 ipv4 (146[.]103[.]57[.]122, 64[.]205[.]73[.]156, 96[.]62[.]77[.]125, 51[.]194[.]112[.]87), plus 4 Shodan host rows for those IPs.
- lazarus.day dropped two older reports from its index, which removed their rows on rebuild. Both originals are still online and were checked:
  - SEAL, "SEAL weekly stats: 18-24, Nov. 2026": 21 confirmed domains had been labelled UNC1069. The SEAL text lists only 5 under "DPRK intrusion": lives05[.]us[.]com, us06meet[.]com, vinmifam[.]com and net05[.]us as SINT-69 (DPRK), and tearnslive[.]co as UNC1069. Those 5 were restored via raw/extra.csv as UNC1069 (the tracker's cluster for SINT-69). The other 16 were not restored because SEAL does not tie them to DPRK: 4 "Malware-as-a-service fake Zoom page" domains (buzzmp[.]com, cdnportalwin[.]com, icafebolger[.]com, macos[.]eu05web[.]com) listed after "Fake meeting calls aren't only DPRK", 11 domains under "Fake meeting pages, unattributed" (microsft-teans[.]com, micrsoft-teans[.]com, microsoft-tems[.]com, micosoftmeeting[.]online, microsoftonline-ms[.]com, teams-meetings[.]team, joinmeetiing[.]live, callconnect[.]cloud, telcom[.]stream, us12zoom[.]us, us18zoom[.]us), and com-gift-cards-sei[.]com, which appears under "Others / Fake gift-card store".
  - SafeDep, "PolinRider Moves to Python with an Ethereum Calldata Loader": its 16 suspected rows were restored unchanged via raw/extra-leads.csv (10 leads; the other 6 are indicators already confirmed by other sources).
- OFAC (SDN file last modified 2026-12-18; no dated action pages after it), IC3 (latest PSA still 2026-12-17), DOJ (2026-12-22 to 12-23, nothing DPRK), CISA (KEV additions only), vendor feeds, Sakai (new 2026-12-24 ValleyRAT post, no DPRK attribution) and X: no other new DPRK indicators. The newly indexed TRM Labs sanctions report and Genians 2026 outlook list no indicators.
- Net: confirmed rows 14,805 -> 14,819 (+30 added, -16 removed). Unconfirmed leads 1,009 -> 1,009. Hosts 672 -> 676.
- Shodan: free host lookups only (4 new IPs), 0 query credits used.

## 2026-12-23 (sweep)

- +8 confirmed domain rows from SEAL, "SEAL weekly stats: 15-22 Dec, 2026" (radar.securityalliance.org, 2026-12-22). The lazarus.day index tagged the whole DPRK section unc1069, so the pipeline first labelled all 9 domains UNC1069. They were re-added via raw/extra.csv with the cluster the SEAL text gives: 5 Contagious Interview front-company domains impersonating legitimate brands (arringstoncapital[.]com, bitwiseinvestsments[.]com, blkchainsolustions[.]com, chainestack[.]com, strairtsx[.]com), of which 4 are new rows, and 3 UNC1069 fake-meeting domains (microsteamhub[.]com, teannzlivehub[.]com, us03[.]online). blkchainsolustions[.]com moves from LEADS (a 2026-12-19 SlowMist X post that did not state an attribution) to confirmed as Contagious Interview.
- +1 suspected lead: euweb05[.]eu, which SEAL lists under "Suspected, SINT-69"; kept in LEADS as UNC1069.
- +13 confirmed rows, all Kimsuky, from Sakai (wezard4u.tistory.com), whose recent posts are not in the lazarus.day index: 6 from "Kimsuky LNK disguised as a 2026 North Korea-China summit questionnaire" (2026-12-21): md5, sha1, sha256 of the LNK, topscompany[.]co[.]kr (a hacked Korean event-company site) and 2 urls on it; 7 from "Kimsuky LNK disguised as an electronic tax invoice targeting Korean architecture/design firms" (2026-12-23): md5, sha1, sha256 of the LNK, studymachine[.]scienceontheweb[.]net and hxxp://studymachine[.]scienceontheweb[.]net/setting.php, nbox48[.]dothome[.]co[.]kr and its decoy PDF url. Neither post gives observed dates.
- Not added: about 14 older Sakai Kimsuky posts (2026-10-26 to 2026-12-14) are also missing from the index and the tracker; left for review rather than backfilled in this sweep. Sakai's 2026-12-22 post on the 1Password breach gives no indicators.
- lazarus.day index: 2,201 entries; added the SEAL 15-22 Dec weekly, dropped the Databricks "5,400 malicious npm packages" report (no rows from it were in the tracker, so nothing was lost).
- OFAC (latest action 2026-12-18, no DPRK cyber), IC3 (latest PSA still 2026-12-17, CITA Lab), DOJ (through 2026-12-21), CISA (KEV alerts only), vendor feeds and X: no other new DPRK indicators. An Anthropic threat-intel PDF shared on X on 2026-12-22 is the August 2025 report and lists no indicators.
- Net: confirmed rows 14,784 -> 14,805 (+21). Unconfirmed leads 1,009 -> 1,009 (-1 promoted, +1 new). Hosts 672 -> 672.
- Shodan: free host lookups only, 0 query credits used.

## 2026-12-21 (sweep)

- +8 new confirmed rows, all TraderTraitor, from Doppel, "Decade-Old Domain, Weeks-Old Company" (doppel.com, 2026-12-18), which ties the CITA Lab fake company to North Korea's TraderTraitor on the FBI PSA of 17 Dec 2026: 4 domains (admin.citalab[.]com, admin.citalab[.]net, fortivpn.citalab[.]com, openvpn.citalab[.]com), 3 ipv4 (13[.]215[.]43[.]44, 18[.]139[.]14[.]158, 98[.]142[.]252[.]143) and 1 Shodan host row (98[.]142[.]252[.]143). admin.citalab[.]net is listed in the Doppel indicator table but was not picked up by the pipeline, so it was added via raw/extra.csv. Observed dates from the Doppel table were recorded: first seen admin.citalab[.]com 2026-08-19 (first certificate), admin.citalab[.]net 2026-10-15 (first certificate), fortivpn.citalab[.]com 2026-08-10; last seen openvpn.citalab[.]com 2026-09-11 (last DNS), 98[.]142[.]252[.]143 2026-11-05 (last seen serving). Doppel was also merged as an extra source on citalab[.]com and git.citalab[.]com.
- +15 suspected leads, Contagious Interview, from Pyae Heinn Kyaw, "Fake Notion Interview: Suspected North Korean Malware on the Blockchain" (pyaeheinnkyaw.com, 2026-12-18): 4 wallets (3 BSC, 1 TRON pointer account), 4 ipv4, 1 domain, 4 url, 2 sha256. The pipeline first placed them in the confirmed section, but the author writes "I suspect this is UNC5342, a group linked to North Korea ... But I can't prove it", so they were moved to LEADS. The report's "Clean zip" SHA-256 48c755fc... (the swapped zip without the hooks) was left out.
- 95[.]135[.]181[.]103 (Amirul Cyber, 2026-12-16) was re-indexed by lazarus.day as medium and briefly moved from leads to confirmed; returned to LEADS as suspected because the post says "We make no actor attribution".
- Full Check Security, "A registrar, a password, and node -e: a BeaverTail stage-4" (2026-11-22) dropped out of the lazarus.day index; its 3 rows (104[.]234[.]94[.]197, 104[.]234[.]94[.]198, sha256 3635ee88...) were retained via raw/extra.csv with the original source. No published row was lost.
- Two unverified leads from a Medium post "attributed to DPRK actors" (2026-11-30) changed cluster label from Moonstone Sleet to DPRK (unspecified cluster) after the aggregator tags changed.
- lazarus.day index: 2,197 -> 2,201 entries. New: Heinn 2026-12-18, Doppel 2026-12-18, Genians 2026 cyber threat trends and 2027 outlook report (2026-12-21, no IOCs listed).
- Net: confirmed rows 14,776 -> 14,784. Unconfirmed leads 994 -> 1,009. Hosts 671 -> 672 (+1).
- Shodan: free host lookups only, 0 query credits used.

## 2026-12-19 (sweep)

- +12 new confirmed rows, all Lazarus Group, from SlowMist CISO 23pds (X posts): 5 domain, 3 url, 1 ipv4, 1 email, 1 md5, plus 1 Shodan host row. SlowMist threat alert (x.com/im23pds/status/2133773065352069617, 2026-12-18): broslabs[.]org, the fake AI/blockchain company "Bros Labs" used for fake recruitment of crypto developers. Follow-up updates and the 12-18 sample analysis (2026-12-19): lydossoft[.]com and limin.liang@lydossoft[.]com (status/2134107036887683144); blkchainsolustions[.]com, plus blkchainsolutions[.]com and http://www.blkchainsolutions[.]com as spelled in the lure signature link (status/2134108988140933227); payload site maroon-anett-16.tiiny[.]site and https://maroon-anett-16.tiiny[.]site/key32.json, RAT server 74[.]50[.]66[.]197 and http://74[.]50[.]66[.]197:8087/api/log, payload MD5 d49d352ba6ef8028056204e766a0c56e (status/2134139759736070356).
- +1 suspected lead: PolinRider command node 95[.]135[.]181[.]103 (Contagious Interview) from Amirul Cyber, "The 404 that still calls home" (amirulcyber.com, 2026-12-16), which says several firms link PolinRider to North Korea but makes no actor attribution itself.
- lazarus.day index unchanged from 2026-12-18 (2,197 entries; nothing dropped or added).
- Net: confirmed rows 14,773 -> 14,785. Unconfirmed leads 985 -> 986. Hosts 671 -> 672 (+1).
- Shodan: free host lookups only, 0 query credits used.
- Correction (same day): 8 rows first added as confirmed Lazarus Group were moved to LEADS as suspected, cluster DPRK (unspecified): blkchainsolustions[.]com, blkchainsolutions[.]com and http://www.blkchainsolutions[.]com (x.com/im23pds/status/2134108988140933227); maroon-anett-16.tiiny[.]site, https://maroon-anett-16.tiiny[.]site/key32.json, 74[.]50[.]66[.]197, http://74[.]50[.]66[.]197:8087/api/log and MD5 d49d352ba6ef8028056204e766a0c56e (x.com/im23pds/status/2134139759736070356). Neither SlowMist post attributes these to Lazarus or DPRK; the first quotes an FBI North Korea/CITA Lab alert, and the sample-analysis thread names no actor. The Shodan host row for 74[.]50[.]66[.]197 was dropped with them.
- Confirmed additions for the day: +3, all Lazarus Group, from SlowMist CISO 23pds: broslabs[.]org (x.com/im23pds/status/2133773065352069617, 2026-12-18, which names Lazarus); lydossoft[.]com and limin.liang@lydossoft[.]com (x.com/im23pds/status/2134107036887683144, 2026-12-19, a follow-up in the thread that quotes the Lazarus Bros Labs alert).
- Net after correction: confirmed rows 14,773 -> 14,776. Unconfirmed leads 985 -> 994 (+1 PolinRider lead, +8 moved). Hosts 671 -> 671.

## 2026-12-18 (sweep)

- +3 new confirmed rows, all domains, all TraderTraitor, from the FBI IC3 PSA I-121726-PSA "North Korean TraderTraitor Operated Fictitious Company "CITA Lab" to Target Blockchain and Cryptocurrency Company DevOps Employees" (ic3.gov, 2026-12-17): git.citalab[.]com (picked up via the lazarus.day index and verified against the PSA), plus citalab[.]net and git.citalab[.]net, added manually via raw/extra.csv because the verifier's strict domain filter treats .net as a file extension. citalab[.]com was already listed (SEAL) and gains the FBI PSA as a source.
- 12 Kimsuky rows from AhnLab ASEC "October 2026 Threat Trend Report on APT Attacks (South Korea)" (asec.ahnlab.com/ko/96683, /en/96684, 2026-11-19), plus their 2 Shodan host rows, fell out of the lazarus.day index; retained via raw/extra.csv with the original AhnLab sources, so no published row was lost.
- -3 confirmed rows: Silent Push "Silent Push Exposes North Korean Fake Construction Company" (silentpush.com, 2026-11-19; thegreathouse.us and two emails) also left the lazarus.day index. Not retained: the report describes a North Korean remote/IT-worker front company and states "no malware is delivered", which is outside the DPRK IT-worker scope.
- Net: confirmed rows 14,773 -> 14,773 (+3 domain, -1 domain, -2 email). Unconfirmed leads 985 -> 985. Hosts 671 -> 671 (+0).
- Shodan: free host lookups only, 0 query credits used.

## 2026-12-16 (sweep)

- Confirmed rows 14,714 -> 14,773 (+59 net): about 114 rows touched (55 domain, 38 sha256, 11 ipv4, 3 host, 3 url, 2 wallet, 2 sha1). UNC1069 (42, SEAL weekly stats 8-15 Dec 2026), Kimsuky (JPCERT/CC, 2026-12), Contagious Interview and TraderTraitor (SafeDep, FullCheck, StepSecurity PolinRider; Qianxin Operation GoldPan; Moonlock 2026 threat report), Lazarus Group (10).
- Unconfirmed leads 975 -> 985.
- Shodan: free host lookups only, 0 query credits used.

## 2026-12-15 (sweep)

- Confirmed rows 14,700 -> 14,714 (+16 net, 1 dropped): 16 new Kimsuky rows (11 md5, 3 url, 2 email) from wh0arn1, "Kimsuky sends a p..." (wh0arn1.github.io, 2026-12-12), indexed by lazarus.day and verified against the original report text.
- 38 Contagious Interview domains from SEAL weekly stats 11-17 (radar.securityalliance.org) fell out of the lazarus.day index; retained via raw/extra.csv with the original SEAL source, so no published row was lost.
- 1 Shodan host row (41.216.188.11, DPRK unspecified) no longer produced by the pipeline.
- Unconfirmed leads 974 -> 975.
- Shodan: free host lookups only, 0 query credits used.

## 2026-12-10 (sweep)

- Confirmed rows 14,670 -> 14,700 (+30 net after merges): Contagious Interview (about 33 new sha256, domain, ipv4, url and host rows) mainly from Security Alliance (SEAL) radar, "Tracing Contagious Interviews Git and ClickFix attacks" (radar.securityalliance.org); 2 emails and 1 domain from Silent Push; 1 Lazarus Group sha256 (Fox-IT / Symantec merge).
- TraderTraitor and Kimsuky shared rows: 12 new md5, url and ipv4 rows, plus 2 host lookups, from AhnLab ASEC (asec.ahnlab.com, 2026-11-19). Some Kimsuky-only rows moved to the shared cluster label.
- Unconfirmed leads unchanged at 974.
- Shodan: free host lookups only, 0 query credits used.

## 2026-12-09 (sweep)

- +119 confirmed rows: 74 domain, 29 ipv4 (27 new, plus 2 PolinRider IPs 103.179.143.219 and 45.137.198.133 promoted from LEADS), plus 16 host lookups of new IPs.
  - 101 rows (58 domain, 27 ipv4, plus 16 hosts) from Very Serious Systems, "Putting DPRK infrastructure on the map" (research.veryserious.systems, 2026-12-06), which lazarus.day indexed but the verifier could not accept because the report's IOC tables are headed "Indicator", not "Indicators of Compromise". Added manually via raw/extra.csv with the cluster of each table: Contagious Interview 72 (PolinRider, UNC5342 and WaterPlum tables; incl. 27 ipv4), Moonstone Sleet 11 domains, DPRK unspecified 2 domains (OverLord table). Confidence medium (independent researcher). Skipped 12 provider reverse-DNS hostnames (*.ip.evoxt.io, *.static.cloudzy.com, *.static.hvvc.us, 431163.monovm.com), 1 malformed hostname (hip.fr-1.ibcs) and 1 shared-platform subdomain (260120.vercel.app).
  - 16 domains (UNC1069) from Security Alliance (SEAL), "SEAL weekly stats: 1 - 8 Dec, 2026" (radar.securityalliance.org, 2026-12-09): 8 listed as "New UNC1069 domains" and 8 as "New SINT-69 domains" (SINT-69 marked "(DPRK)").
- +1 unconfirmed lead: meeting01.live, which SEAL lists under "Suspected DPRK, not confirmed".
- The lazarus.day verifier tagged all 46 domains of the SEAL weekly report as UNC1069. 24 of them are not tied to DPRK by SEAL: 14 are in its general Phishing section and 10 under "Fake meeting pages, unattributed". Those 24, plus meeting01.live, were removed from the confirmed set through a new reviewed exclusion list, raw/manual-exclude.csv, which build.py now applies to the automated raw files (manual extra files are not filtered).
- lazarus.day tag lists on some older reports changed. Three Silent Push "Great House" rows (thegreathouse.us and two emails) moved from Contagious Interview to TraderTraitor because the report gained a tradertraitor tag. No rows dropped out this sweep.
- Confirmed rows 14,551 -> 14,670; unconfirmed leads 975 -> 974.
- Shodan: free host lookups only (27 new), 0 query credits used.

## 2026-12-08 (sweep)

- +21 confirmed rows (Kimsuky): 13 sha256, 4 ipv4, 1 url, plus 3 host lookups of new JPCERT IPs. Source: JPCERT/CC, "Kimsuky Attacks Targeting Japanese Organizations in 2026" (blogs.jpcert.or.jp, 2026-12-08). Two more JPCERT IPs (103.77.242.187, 160.187.147.119) were already listed and gained JPCERT as a source (confidence confirmed -> high).
- +6 unconfirmed leads (Contagious Interview): 2 sha256 and 4 Packagist packages, from Nextron Research on X (2026-12-08), a new PolinRider loader variant in Laravel packages. The post does not itself state a DPRK attribution, so these are in LEADS.
- 13 rows from Genians, "Analysis of NodeLinkRAT" (2026-11-15), dropped out when the lazarus.day listing stopped indexing that report (10 rows gone entirely, 3 host rows). They are retained via raw/extra.csv with the original Genians source, so no published row was lost. Two shared rows (103.81.116.10 ipv4 and host) now list Kimsuky before TraderTraitor.
- Confirmed rows 14,530 -> 14,551; unconfirmed leads 969 -> 975.
- Shodan: free host lookups only, 0 query credits used.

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
