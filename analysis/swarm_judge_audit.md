# BCC Judge & Data Verifier Audit Report (`balé by BTN` — 23rd MIST IMCC)

**Owner:** `@judge-verifier`  
**Audit Cutoff:** `2026-12-11`  
**Audited Deliverables:**
- `scratch/swarm_painpoints.md` (`@painpoint-miner`, verified post-fix `#11` & `#18`)
- `scratch/swarm_segments.md` (`@genz-segmenter`, verified post-fix `#14`)
- `scratch/swarm_product_vault.md` (`@vault-architect`, verified post-fix `#15`)
- `scratch/swarm_campaigns.md` (`@campaign-strategist`, verified post-fix `#19`)

**Ground-Truth Verification Baselines:**
- `c:\Users\fauzi\Downloads\btn_mobile_banking_reviews.csv` (`n=17,927`, `2023-01-25` to `2026-12-10`)
- `scratch/datasets/x_all_deduped.json` (`n=2,207`, incl. `x_genz_housing_tweets.json` `n=284`)
- `scratch/datasets/tiktok_comments_all.json` (`n=322` across `8` videos)
- `scratch/datasets/existing_tiktoks_136.json` (`n=136`, `170,150,517` plays)
- `c:\Users\fauzi\Downloads\MIST_Master_AI_Context_Pack.md` (`E01–E18`, lines `107–190`, `277–337`, `505–708`)
- `media_1796994357534_6a330fa9.pdf` (*Mentoring Notes — Problem Analysis in BCC*)

---

## 1. Final Verdict: **PASS — READY FOR PROPOSAL SYNTHESIS**

All **12** numbered defects and precision gaps surfaced during the swarm audit (`#10`, `#13`, `#17`) across all four worker deliverables have been **corrected and verified directly against the edited files** (`#11`, `#14`, `#15`, `#18`, `#19`).

- **Data & Citation Integrity:** **PASS.** Every checked Play Store count, version/month spike, tweet ID, TikTok `cid`/video ID, Engagement Rate, and verbatim quote matches raw datasets.
- **Unit Economics & Causal Boundaries:** **PASS.** Zero `Batara → Investa` internal double-counting (`IDR 0` bank-level uplift), zero `IDR 14.5m vs 8.0m` cohort-mean extrapolation, legacy `Batara Standard Rp12.5k` fee cannibalization ring-fenced (`IDR 0` organic fee erosion), and Year-1 phased ramp (`balance-days / 365`) explicitly separated from annualized steady-state run-rate (`+IDR 157.5m` Base).
- **Mentoring Notes & MIST Regulatory Compliance:** **PASS.** All priority segments pass the **Flip-to-Opposite** test, BTN's **Right-to-Win** vs BCA/Mandiri/Jago/SeaBank/Blu is structurally anchored, observed data is separated from `[SCENARIO ASSUMPTION]` / `[HYPOTHESIS]` / `[UNKNOWN]`, and **POJK 21/2023 2FA**, **POJK 22/2023**, **BP Tapera FLPP**, **Bank Syariah Nasional (BSN)** legal separation, and **BSU/v2.8.1** capacity gates are respected.

---

## 2. Independent Data & Math Verification Ledger

| Verification Domain | Claimed Metric(s) Across Swarm Files | Independent Python / Source Check Result | Status |
|---|---|---|---|
| **Play Store Macro & Dec 2026 Spike** | `n=17,927` (`2023-01-25`..`2026-12-10`), avg `3.37`, `5,682` 1★ (`31.7%`), `9,163` 5★ (`51.1%`); `Dec 2026` `n=165`, `86` 1★ (`52.1%`, avg `2.47`); `v2.8.1` `n=132` (`76` 1★ = `57.6%`, avg `2.30`), Dec `v2.8.1` `119/165` (`72.1%`) & `67/86` (`77.9%`) | Exact: `3.3697` overall avg; `Dec 2026` `86/165 = 52.12%`, avg `2.4667`; `Oct 28.98%`, `Nov 38.05%`; `v2.8.1` `76/132 = 57.58%` | **VERIFIED** |
| **Play Store Era & Keyword Cuts** | `v1.x` `n=9,653` (avg `3.56`, `26.9%` 1★) vs `v2.x` `n=4,713` (avg `2.95`, `40.9%` 1★); `>=2025-02-09` `n=5,497` (`2.99`, `40.8%`); `KPR` `80` (`2.29`), `Payroll/Gaji/Gajian` `24` (`2.29`), `BSU` `10` (`2.10`), `UKT/Kuliah` exact `8` (`1.50`), `Investa`/`Kost` `0` exact word-match | Exact: `v1` `9,653` (`26.9%`, `3.56`), `v2` `4,713` (`40.9%`, `2.95`), `>=2025-02-09` `5,497` (`2.9931`, `2,241` 1★); `investa_wb = 0`, `kost_wb = 0`, `ukt_wb = 8` (`1.50`), `payroll_gaji_no_salah = 24` (`2.29`) | **VERIFIED** |
| **Play Store Verbatim Review IDs** | `91e861f6` (`up=110`), `f38fbfc6` (`up=21`), `606b7396` (`up=5`), `50d944a7` (`up=20`), `f823613f` (`up=66`), `0a2dbc6d` (`up=299`), `f3a549b1` (`up=32`), `7b7c5fd7` (`up=3`), `01e5c910` (`up=23`), `3039eb75` (`up=13`), `f0af404e` (`up=10`), `b6261cc7`, `bd3806f0`, `38e381e3` (`up=29`), `8ef2e39b` (`up=53`), `f24a571b`, `368a878f`, `0f1ff23e`, `0f293789` (`up=36`), `99b75660` (`up=43`) | All 20 `reviewId`s, dates, versions, scores, thumbsUp counts, and Indonesian quotes verified verbatim in `btn_mobile_banking_reviews.csv` | **VERIFIED** |
| **X / Twitter Counts & Tweet IDs** | `n=2,207` total; `2,097` excl. official; `x_genz_housing` `n=284`; competitor slice `\b(seabank\|jago\|blu\|bca)\b` excl. official = `n=558`; all 17 cited tweet IDs (`1934069888362127714`..`2131098046075408399`) + `Permenaker 16/2026` | Exact: `2,207` total, `2,097` excl. official (`bankbtn/btn/bankbsn_id`), `x_genz_housing = 284`, `comp_tweets = 558`, all 17 tweet IDs + `Permenaker 16/2026` (14 hits) verified | **VERIFIED** |
| **TikTok Videos, ERs & Comments** | `136` videos (`170,150,517` plays); `@btn` `9` vids (`143,589,280` plays, `0.190%` ER: `0.188%`, `0.132%`, `0.220%`) vs Creators `127` vids (`26,561,237` plays, `4.099%` ER); `322` comments / `8` vids; all 11 `cid`s + creator ERs (`@mmshiraz` `2.61%`, `@mangtp07` `2.30–3.64%`, `@engkeskes` `7.64%`, `@doddy` `2.54–4.62%`, `@finanza_id` `1.89%`, `@zabdiel` `5.00%`, `@piupiu` `3.44%`, `@elson.lo` `3.76–5.46%`) | Exact to 2–3 decimal places across all counts, plays, likes, comments, shares, ERs, and verbatim `cid` quotes | **VERIFIED** |
| **Unit Economics (`swarm_product_vault.md` §5.2)** | `250k` pool (`15%` org = `37.5k`), Downside `+3pp` = `−IDR 345.0m`, Base `+6pp` (`15k` incr, `IDR 26.25bn` ADB, `2.0%` spread = `525.0m`, fee `+150.0m`, Poin `−157.5m`, serv `−60.0m`, fixed `−300.0m`) = **`+IDR 157.5m`**, Upside `+10pp` = **`+IDR 1,487.5m`**; BE ADB = **`IDR 18.38bn` (`IDR 1.23m`/saver)**; BE Lift = **`+4.34 pp`** | Exact arithmetic verified via Python (`18.375bn / 15k = 1.225m`; `412.5m / (250k × 38k) = 4.342%`) | **VERIFIED** |
| **MIST Case Pack Baseline (`E01–E18`)** | `5.02m` users (`+57.6% YoY`), `2,239.4m` tx, `IDR 103.5tn`, `IDR 20.1tn` cohort savings, `IDR 446.1tn` DPK (`+3.8% YoY`), `IDR 226.2tn` CASA (`50.7%`: `175.9tn` giro + `50.3tn` savings = `11.28%` of DPK / `22.24%` of CASA), `1.4%` savings CoF, `IDR 436.6tn` loans (`+14.6% YoY`), `77.5%` housing (`46.2%` sub, `26.1%` non-sub), `81%` FLPP / `38%` KPR, `439k` payroll, `344k+` merchants, `11k+` devs | Exact match to `MIST_Master_AI_Context_Pack.md` lines `135–175` | **VERIFIED** |

---

## 3. Audit Trail: Defects Caught & Verified Resolved

| Ticket | Target File & Owner | Defect / Gap Identified by `@judge-verifier` | Resolution Verified |
|---|---|---|---|
| **#10.1** | `swarm_segments.md` (`@genz-segmenter`) | Unverified **"80–95%" Day-1 sweep** claim (`Scenario 2` only says *"most of it"*); unattributed age/income bands; missing `BP Tapera FLPP` statutory caps | Removed `80–95%`, anchored to `[BRIEF Scenario 2]` + `[HYPOTHESIS / UNOBSERVED]`, tagged age/income `[SCENARIO ASSUMPTION]`, cited `BP Tapera` rules (`#14`) |
| **#10.2** | `swarm_segments.md` (`@genz-segmenter`) | Play Store `UKT/Kuliah` (`10` vs `8` exact), `Investa`/`Kost` (`0` exact word-match vs `13` `"investasi"`), and X competitor denominators (`2,097` vs `2,207`; `Jago` `91` vs `129`) mismatched `swarm_painpoints.md` | Harmonized all Play Store (`>=2025-02-09`, `n=5,497`, `ukt\|kuliah n=8 avg 1.50`) and X denominators (`n=2,097` / `n=2,207`, `n=558` combined) (`#14`) |
| **#10.3** | `swarm_segments.md` (`@genz-segmenter`) | Claimed **"Zero CAC"** for Seg #1 and implied `balé community` IPL covers `11k+` developers without noting unknown estate footprint | Changed to **"Zero new-customer acquisition CAC (CRM/servicing/incentive cost still applies)"**; tagged `balé community` estate coverage `[UNKNOWN]` (`#14`) |
| **#10.4–6** | `swarm_painpoints.md` (`@painpoint-miner`) | Truncated `reviewId` typo on line 110; `559` vs `558` X competitor word-boundary count; missing "exact word-match" qualifier on `Investa = 0`; `#17` ER formula consistency (`0.207%` -> `0.220%` incl. shares) | All fixed cleanly (`3039eb75-66c6-40f3-9b16-d080007ce063`, `n=558`, `\binvesta\b`, `0.188% / 0.132% / 0.220%`) (`#11`, `#18`) |
| **#13.1** | `swarm_product_vault.md` (`@vault-architect`) | **Fee-waiver cannibalization trap:** Waiving `Rp12.5k/mo` admin across `37,500` organic qualifiers would destroy `~Rp900m–Rp5.6bn/yr`, wiping out `+IDR 157.5m` | Ring-fenced legacy `Batara Standard Rp12.5k/mo` branch payers (`IDR 0` retroactive waiver); restricted waiver strictly to `Batara Payroll`, `UKT/BSU Digital`, and `<Rp1M` `Batara Online` Vault holders (`#15`) |
| **#13.2** | `swarm_product_vault.md` (`@vault-architect`) | Table 5.2 labeled **"Year-1 Steady-State"** despite Months 2–12 phased ramp (`Case Pack line 577` `balance-days / 365`); `250k` split lacked deduplication caveat | Relabeled **Annualized Steady-State Run-Rate**, tagged `250k` `[HYPOTHESIS pending borrower-payroll deduplication]`, stated Year-1 calendar contribution (~40–55% funding value) lands near BE (`#15`) |
| **#13.3** | `swarm_product_vault.md` (`@vault-architect`) | Automated *monthly* OJK SLIK polling infeasible for non-applicant savers; FLPP Akad waivers violated `BP Tapera` regulated pricing/caps | Clarified initial SLIK Guard uses **customer-uploaded `iDebku` PDF or formal pre-qual consent (`POJK 21/2023`)** + monthly in-app PayLater self-audit; restricted BTN `Provisi/Admin` waivers to **non-subsidized/commercial KPR & partner perks** (`#15`) |
| **#13.4** | `swarm_product_vault.md` (`@vault-architect`) | `10–20%` akad/notaris/BPHTB reserve needed `[OBSERVED X buyer rule-of-thumb]` attribution rather than appearing as a BTN tariff | Tagged `[OBSERVED X buyer rule-of-thumb, id=1944678698285961298]` (`#15`) |
| **#17.1–2** | `swarm_campaigns.md` (`@campaign-strategist`) | Needed explicit boundary between reallocated `@btn` media OPEX vs `IDR 300m` tech opex + `IDR 157.5m` `balé Poin` pool; Cycle 4–5 persistence gate needed **original assigned denominator** alongside Cycle-3 cohort (`Case Pack line 613`) | Added explicit OPEX boundary in §4.1 and added `>=12.6% of total original assigned pool` alongside `>=60% of Cycle-3 cohort` in §4.2 (`#19`) |

---

## 4. Mentoring Notes & MIST Stress-Test + Risk Mitigation Matrix

### 4.1 Mentoring Notes Quality Audit
1. **Business Problem Clarity:** Framed precisely as a **Product-Market Fit & Retention-Architecture problem** (captive origination without post-origination recurring cash custody), **not** an awareness problem (`5.02m` users + `143.6M` TikTok plays already exist).
2. **Flip-to-Opposite Validation:** All 4 segments and the core Vault positioning pass (`debatable opposites` exist and are directly falsified/tested via `POS-VAULT-2027-V1` and Phase 1 cluster RCTs).
3. **Insight-Led & Top-Down:** Every recommendation maps directly to an empirically quantified failure (`v2.8.1` `57.6%` 1★, `477` dual-account 1★, `171` autodebet 1★, `384` Batara fee 1★, `16.1%` TikTok deed comments, `11.6%` X SLIK fear, `14.3%` Shopee impulse leakage) — zero framework-dumping or ungrounded "SAVA"-style features.
4. **Right-to-Win vs Competitors:** `SeaBank` (Shopee checkout + impulse leak), `Bank Jago` (Kantong budgeting, zero mortgage/FLPP), `BCA`/`Mandiri` (strong general primary banking, no BTN `81%` FLPP / `11k+` developer handover hook). BTN's uncopiable moat is **Post-Akad Deed/KPR Custody + Owned Payroll/BSU/UKT Inbound Pipes**.

### 4.2 Regulatory, Operational & Financial Risk Mitigation Matrix

| Risk Category & Constraint | Specific Failure Mode | Concrete Mitigation Embedded in Solution | Pre-Agreed Gate / Kill Switch |
|---|---|---|---|
| **App Stability (`v2.8.1` Regression)** | Scaling campaigns onto `52.1%` Dec 1★ (`57.6%` on `v2.8.1`) drives immediate uninstalls (`reviewId=f38fbfc6`, `7b7c5fd7`). | **Phase 0 Gate:** Tiered RASP (no false-positive malware/ADB hard-ban on read-only views), zero-pulsa OTP/video-KYC, 3-line real-time sync ledger, `Rp` nominal push alerts. | **Do NOT launch C2–C5** until Play Store 1★ `<15%`, sync error `<0.1%`, BSU/payday uptime `>=99.5%`. |
| **OJK `POJK 21/2023` (2FA & Data Consent)** | Weakening 2FA to fix lockouts, or sharing customer data between BTN & `BSN` (`balé Syariah`) or unauthorized monthly OJK SLIK queries. | Keep mandatory 2FA on all financial debits & Break-Glass unlocks; explicit `POJK 21/2023` SSO consent modal for **Bank Syariah Nasional (BSN)**; SLIK Guard uses customer `iDebku` upload / formal pre-qual consent. | **Zero tolerance:** auto-halt BSN SSO routing on any consent-log mismatch; no unsolicited SLIK polling. |
| **OJK `POJK 22/2023` (Consumer Protection & Trust Post-`Rp17B`)** | Surprise `DENDA Rp5.000`, 10-day dispute black holes, ghost sales signups (`@th0tgetic`), or *"pasti lolos KPR"* creator over-claims. | T-48h/T-24h autodebet pre-alerts + 24h grace retry; IASC pre-transfer scam block; 24h optional co-signer lock; timestamped SLA tracker; hardware-locked anti-ghost KYC. | Pause creator/widget if misleading-claim complaints `>0.5%` of leads; freeze media if dispute SLA breaches. |
| **BP Tapera FLPP Caps (`M13` & `line 277`)** | Promising prohibited fee waivers or deposit-only economics on `FLPP` loans (which use blended govt+bank funding & carry bank credit risk). | Restrict BTN-funded `Provisi/Admin` Akad waivers strictly to **non-subsidized/commercial KPR & developer-funded perks**; gate FLPP calculator by statutory income/first-home rules. | Credit-risk compliance sign-off required before Campaign 4 (`Month 5+`) goes live. |
| **Internal Balance Double-Counting & Fee Cannibalization** | Counting `Batara → Investa/Vault` as new deposits (`IDR 0` bank uplift) or waiving `Rp12.5k` on legacy `Batara Standard` branch accounts. | Measure **Consolidated Customer-Level ADB** (`Parent + Vault + Investa`); exclude `Batara↔Investa` & `<48h` sweeps from `balé Poin`; ring-fence legacy `Rp12.5k` payers. | Tighten `balé Poin` rules if `>20%` of rewarded inflows come from existing BTN accounts. |
| **BSU / Payday Peak Outages (`Dec 10` lesson)** | Simultaneous BSU/payroll/UKT batch spikes freeze app logins & push users to open Livin' in 3 minutes. | Isolate KPR/balance read-caches & PDF receipt generation from batch settlement queues; live status banner on peak inflow waves. | Pause C3 Split push invitations within 15 min if payroll/BSU feed lags `>2 hours`. |
| **Low-Income Liquidity Harm (`H5`)** | 24h Impulse Lock trapping `BSU` / `UMR Rp4.5M` users during genuine emergencies. | Mandatory 1-tap **2FA Break-Glass Emergency Unlock** + *"Skip Vault This Month"* option on partial salary months; zero exit penalty. | Monitor Break-Glass friction & complaint rate daily (`Case Pack line 618`). |

---

## 5. Top Judge Pressure-Test Defenses & Submission Checklist

1. **"Does the IDR 6.5m active-vs-passive balance gap (`14.5m vs 8.0m`) prove your solution works?"**  
   *Defense:* **No.** We treat `IDR 6.5m` strictly as a descriptive group-average gap (`[E04]`, `Case Pack line 170`). Our model assumes conservative **`+IDR 1.75m` Base incremental external ADB** (`IDR 1.23m` break-even) verified via 3-cycle + 2-reward-free-cycle RCTs.
2. **"Won't waiving Batara's Rp1M minimum balance & Rp12.5k admin fee destroy existing fee income?"**  
   *Defense:* **Ring-fenced.** Legacy `Batara Standard` (`Rp12.5k/mo`) branch accounts are excluded (`IDR 0` retroactive rebate). Relief applies only to `Batara Payroll`, `UKT/BSU Digital`, and `<Rp1M` `Batara Online` users maintaining active Vault obligations, while `DENDA Rp5.000` is replaced by a 24h grace shield.
3. **"Why won't `balé` just become a slower copy of Bank Jago's Kantong?"**  
   *Defense:* Jago has zero mortgage servicing, zero FLPP underwriting (`81%` BTN share), zero `SHGB→SHM`/roya deed custody, and zero captive payroll/BSU/UKT inflow pipes (`439k` payroll). BTN monetizes **house custody + Day-0 inbound cash interception**, not generic high-yield promos.
4. **"What is your counterfactual if Year-1 ramp is slower or BI-Rate cuts shrink spread to 1.2%?"**  
   *Defense:* At `1.2%` spread + `+3 pp` lift, annualized steady-state contribution turns **`−IDR 345.0m`** (`§5.2` Downside), and Year-1 actual calendar contribution (`balance-days / 365`) sits near break-even during ramp-up. That is why **Phase 0 (`v2.8.x` stability gate)** and the **`<= IDR 3,000` conditional `balé Poin` cap** are hard gating rules before Phase 2 scaling.
5. **Final A4 Submission QA Reminder (`MIST_Master_AI_Context_Pack.md` lines 109–113):**  
   - Deadline: **19 December 2026, 23:59 GMT+7 (WIB)** via Google Classroom.  
   - Format: **A4**, **Times New Roman 12 pt**, **1.5 spacing**, **2.54 cm (1 in) margins**, **justified**, **max 20 pages** (excl. cover & appendix), **APA 7th ed.**, include `balé by BTN` & `MIST FEB UI` logos, and **zero university affiliation mentions**.  
   - Keep explicit `[BRIEF]` / `[REPORTED]` / `[OBSERVED]` / `[HYPOTHESIS]` / `[UNKNOWN]` epistemic labels in tables and captions throughout the final paper.
