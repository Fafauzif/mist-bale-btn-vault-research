# `balé by BTN`: The "House & Obligation Vault" Action & Gen Z Campaign Playbook

**Prepared for:** 23rd MIST IMCC (`balé by BTN` Preliminary Case — Submission Deadline: `19 Dec 2026, 23:59 WIB`)  
**Empirical Foundation Audited by Swarm:**  
- **Google Play Store (`btn_mobile_banking_reviews.csv`):** `17,927` reviews (`2023-01-25` to `2026-12-10`, avg `3.37`, `31.7%` 1-star)  
- **X / Twitter (`x_all_deduped.json`):** `2,207` deduplicated tweets & viral thread replies (`2,097` excl. official accounts; `284` Gen Z housing slice; `558` organic competitor comparisons)  
- **TikTok (`existing_tiktoks_136.json` + `tiktok_comments_all.json`):** `136` videos (`170,150,517` plays) + `322` comments across `8` viral threads  
- **Case Pack & Rules:** `MIST_Master_AI_Context_Pack.md` (`E01–E18`, `B01–B15`, `M01–M23`) + `Mentoring_Notes_—_Problem_Analysis_in_BCC.pdf`

> **Epistemic Tags Used Throughout (`Case Pack Line 129`):** `[BRIEF]` Official brief | `[REPORTED]` Official company/regulator disclosure | `[OBSERVED]` Counted in scraped datasets | `[DERIVED]` Verified arithmetic | `[PROPOSAL]` Proposed design | `[HYPOTHESIS]` Testable assumption/scenario | `[UNKNOWN]` Requires sponsor audit.

---

## 1. Executive Answer: How BTN Wins the "House & Obligation Vault" Moat

BTN does **not** have an awareness problem (`5.02m` registered `balé` users `[E01]`, `143.6M` official TikTok plays `[OBSERVED]`, `21.9M` YouTube launch views `[OBSERVED]`). BTN has a **post-origination custody failure**: consolidated deposits grew only **`+3.8% YoY`** (`IDR 446.1tn` `[E07]`) vs **`+14.6% YoY`** loan growth (`IDR 436.6tn` `[E11]`), retail savings sit at just **`IDR 50.3tn` (`11.28%` of deposits `[DERIVED, E09]`)**, and BTN ranks **dead last at `1.4%` (`6/417`)** in X's viral *"Best M-Banking"* poll (`[OBSERVED]`).

Meanwhile, Gen Z already separates **"Vault vs. Daily QRIS"** (`@unmagnetism`), uses **Bank Jago `Kantong`** to isolate budgets (`15.8%` of competitor X drivers), and openly confesses **SeaBank causes Shopee impulse overspending** (`14.3%` of competitor X drivers; `@okky.kurniawan30`: *"aku team seabank, tapi hati hati kalap untuk belanja d shopee"* `[OBSERVED]`). Yet competitors have **zero mortgage servicing, zero FLPP authority (`81%` BTN share), zero `11k+` developer handover, and zero SHGB/SHM deed custody**.

**To turn BTN into the uncopiable "House & Obligation Vault", BTN must stop chasing lifestyle/QRIS promos (`0.190%` official TikTok ER) and execute a 3-step sequence:**
1. **Fix `v2.8.1` & Trust Blockers First (Phase 0 Gate, Months 1–2):** Eliminate false-positive malware/ADB locks (`52.1%` 1-star Dec 2026 spike), e-wallet-to-KPR sync lag, zero-pulsa OTP traps, and post-`Rp17B` security anxiety via tiered RASP, instant scam-account checks, and 24h co-signer locks.
2. **Focus Year-1 Growth Strictly on 2 Owned-Pipe Gen Z Segments (Months 2–4):** Convert **Post-Akad KPR Households (#1 Beachhead)** via unified *Home Command + Digital Deed/SHGB→SHM Vault + `balé community` IPL* and intercept **Captive Payroll (`439k`) / BSU / Campus UKT Inflows (#2 Defense)** via *<60s Auto-Payday Split + ring-fenced `Rp0` min-balance relief* — turning SeaBank's Shopee pull into a protective foil.
3. **Add Pre-KPR SLIK Readiness in Phase 2 (Months 5–12) & Redesign `balé Poin`:** Capture **First-Jobber Pre-KPR Dreamers (#3)** with `iDebku`/consented SLIK Clean-Up + Shopee-proof DP locks tied to commercial/partner Akad waivers (zero `BP Tapera FLPP` violations), funded by reallocating `0.190%`-ER brand media into `4.10%`-ER creators and shifting `balé Poin` (`<= IDR 3,000`/qualifier) strictly to **3-cycle external-funded habits** — flipping the Case Pack's **`−IDR 250.0m`** promo loss into **`+IDR 157.5m`** annualized steady-state contribution (`[HYPOTHESIS]`).

---

## 2. Quantified Gen Z & BTN Pain Points Worth Solving (`n=20,592` Data Points)

### 2.1 Why December 2026 Spiked to 52.1% 1-Star (`btn_mobile_banking_reviews.csv`, `n=17,927`)
- Sentiment dropped sharply across the rebrand from **`BTN Mobile v1.x`** (`n=9,653`, avg **`3.56`**, `26.9%` 1★) to **`balé v2.x`** (`n=4,713`, avg **`2.95`**, `40.9%` 1★).
- In **Dec 1–10, 2026 (`n=165`)**, 1-star reviews surged to **`52.1%`** (`86/165`, avg **`2.47`**), up from `29.0%` in Oct and `38.1%` in Nov. **`v2.8.1`** caused **`77.9%`** of Dec 1-stars (`67/86`; overall `v2.8.1` `n=132` sits at **`57.6%` 1-star**, avg **`2.30`**).

### 2.2 Top Pain Points Mapped Directly to Product & Marketing Actions

| Pain Point Cluster | Empirical Magnitude (`[OBSERVED]`) | Representative Verbatim Proof | What BTN Must Do |
|---|---|---|---|
| **1. `v2.8.1` Malware / ADB / OTP Lockouts & Branch Resets** | `1,171` login/crash (`20.6%` of `5,682` 1★); `904` OTP (`15.9%`); `417` device/ADB/malware (`7.3%`); `30.2%` login + `8.1%` malware in Dec 2026 | `91e861f6` (`2026-12-01`, `up=110`): *"curiga aplikasi pihak ke 3"*; `f38fbfc6` (`up=21`): *"ke cab BTN malah suruh di reset hpnya... auto pindahkan saja saldo ke bank lain"* | Replace hard-locks with **Tiered RASP** (allow read-only view, step-up 2FA for debits), **zero-pulsa OTP**, & **e-KTP Video-KYC** unlock. |
| **2. Post-Akad Dual-Account Confusion, Sync Bugs & Silent `DENDA`** | `477` dual-account (`8.4%` 1★); `171` autodebet/denda (`3.0%` 1★); `53`-upvote sync bug | `8ef2e39b` (`2026-12-07`, `up=53`): *"transfer bayar KPR... notifikasi masuk, tapi rekening utama Rp0"*; `01e5c910` (`up=23`): *"DENDA 5.000 saldo dibawah ketentuan"*; `3039eb75`: *"WAJIB punya Kartu Fisik"* | Merge Loan + Servicing into **1 Home Command Card**, build **3-line real-time ledger** (`Available / In-Transit / Vault`), add **T-48h alert + 24h grace**. |
| **3. Missing SHGB/SHM Copies, Roya Confusion & Siloed `balé community`** | `52/322` (`16.1%`) TikTok comments on deeds/roya; `21` Play Store 1★; `34` 1★ estate/IPL (`1` exact `bale community`) | `@cindhy_21` (`digg=39`): *"setahun lagi KPR lunas, ga pegang salinan surat apa2"*; `@assa.widhi`: *"di bca minta gratis lewat email 1 hari"*; `bd3806f0`: *"bale community 1 minggu tetap gak bisa masuk"* | Put **live SHGB→SHM / AJB / Roya tracker + 1-tap free PDF deed copy** inside `balé` & embed `balé community` IPL directly. |
| **4. `Batara` `Rp1M` Min-Balance, Admin Traps & Peak BSU/UKT Crashes** | `384` fee/min-bal (`6.8%` 1★); `37/230` (`16.1%`) organic X; `BSU` `2.10` avg; `UKT` (`n=8`) `1.50`; `Payroll` `2.29`; `Investa` = **`0`** exact mentions | `@vanillajukebbox`: *"di atas 1jt udah free admin"*; `7b7c5fd7`: *"3 hari proses... ku instal livin mandiri 3 menit BSU cair"*; `0f1ff23e`: UKT receipt blocked | Conditionally waive `<Rp1M` min-balance penalty **only** for `Payroll/UKT/BSU` + active Vault holders (ring-fencing legacy `Rp12.5k` Standard payers); add **Auto-Payday Split + instant PDF UKT proof**. |
| **5. Gen Z Pre-KPR SLIK / PayLater Fear & Hidden `10–20%` Akad Costs** | `x_genz_housing` (`n=284`): Rent-vs-buy `98` (`34.5%`), **SLIK OJK/PayLater `33` (`11.6%`)**, Rejection `29` (`10.2%`), DP `13` (`4.6%`), Hidden costs `6` (`2.1%`) | `@fajrek1` (`5,444` likes): *"Pinjol 3 juta yg telat bayar? Itu yg bikin gue berhenti scroll"*; `1944678698285961298` (`811` likes): *"sediain dana 10-20% dr harga rumah buat biaya KPR"*; `@edi.mariadi8` (`196` likes): *"gaji buruh 4,5jt, bukan 20jt"* | Launch **Consent/iDebku SLIK Guard + Honest UMR (`Rp4.5–12M`) Simulator** unlocking commercial/partner Akad waivers (Phase 2). |
| **6. `Rp17B` Trust Crisis, BUMN Fear & Shopee Impulse Leakage** | `5.6M+` TikTok plays on `Rp17B`; `16.5%` TT comments; `7.9%` X trust vs `15.8%` Jago Kantong & `14.3%` Shopee pull | `@joycehijau`: *"takut ah duit raib kaya yg lai viral"*; `@skipberat` (`30.8k` likes): *"BCA tetep swasta"*; `@okky.kurniawan30` (`80` likes): *"team seabank, tapi hati hati kalap d shopee"* | Ship **IASC pre-transfer scam block**, optional **24h Vault time-lock / co-signer**, POJK 22/23 dispute SLA tracker, and market `balé` as the **anti-Shopee shield**. |

---

## 3. Gen Z + Life-Event Segmentation & Priority Focus

Per `MIST_Master_AI_Context_Pack.md` (p. 281), age-only "Gen Z" fails; segmentation must follow **who controls cash arrival** and **which housing/obligation anchor BTN owns**:

| Priority | Gen Z Sub-Segment (`[SCENARIO ASSUMPTION]` Profile) | Reachable BTN Entry Pipe | Current Leak & Barrier | BTN Right-to-Win (`Flip-to-Opposite` Passes) | Strategic Action |
|---|---|---|---|---|---|
| **#1 Beachhead** *(Launch First)* | **Newly-Disbursed & Post-Akad Gen Z / Young KPR Households** (`24–33` yrs; FLPP & commercial buyers) | **`77.5%`** housing loans (`81%` FLPP, `38%` KPR), **`11k+` devs**, Pinhome/Rumah123 | Transfers exact installment 1–2 days pre-due date; keeps `Rp0` buffer due to autodebet/sync bugs & zero doc/IPL utility | **Legal & Physical Custody Moat:** Competitors cannot show loan-to-deed milestones, enforce developer handover, or merge `balé community` IPL | Lock Day-0 Akads with **Home Command + Digital Deeds + 24h Autodebet Grace + `344k+` Renovation Pocket** |
| **#2 Immediate Defense** *(Parallel)* | **Captive Payroll, BSU 2026 & Campus UKT Rail Users** (`18–28` yrs; `IDR 2M–7M/mo`) | **`~439k` Payroll**, `BSU 2026`, contracted campuses (`3.2M`-play UKT reach) | Sweeps inflow on Day 1 to SeaBank/Jago due to `Batara Rp1M` min-bal, `v2.8.1` crashes, e-wallet fees & `Rp17B` fear | **Owned Inbound Pipe:** Cash lands in BTN *first*; instant `<60s` Auto-Split blocks Shopee leak before outflow happens | Waive `<Rp1M` penalty conditionally (excl. legacy `Rp12.5k` Standard), deploy **Auto-Payday Split + Break-Glass 2FA + UKT PDF proof** |
| **#3 Phase 2 Pipeline** *(Month 5+)* | **First-Jobber Pre-KPR & SLIK-Anxious Dreamers** (`22–29` yrs; `IDR 4M–12M/mo`) | **Pinhome / Rumah123**, `balé Properti`, Seg #2 alumni | Keeps DP in Bibit/Jago/SeaBank; paralyzed by SLIK/PayLater fears & hidden `10–20%` akad costs (`Investa` = `0` Play Store mentions) | **Underwriting Moat:** Only BTN translates saving discipline + clean PayLater into **KPR Readiness & partner Akad perks** | Launch **iDebku/Consented SLIK Guard + Joint Couple DP Vault** (`Investa` yield only `>=Rp5M`, netted at bank ADB) |
| **#4 Deprioritized** *(Year-1 Passive)* | **Rent / Kost-to-Home Transitioners** (`22–32` yrs; `34.5%` pro-renting) | **Unowned cold market** (`0 / 17,927` exact Play Store `kost/sewa` mentions) | *"Mending ngontrak"* mindset + established Jago/SeaBank rent habits; paid promos lose money (`Case Pack p. 599`) | **No Day-1 Edge Today** | **`IDR 0` paid CAC in Year 1**; passive organic capture via `344k+` merchants or future transition to #3 |

---

## 4. Product & `Savings × balé` Architecture (`25%` Weight + Tie-Breaker)

### 4.1 Reconciling Accounts & Legal Boundaries (Zero Cannibalization, Zero Double-Counting)
1. **1-Parent `Batara` Chassis + Virtual Sub-Ledgers:** Keep all Obligation/IPL/DP pockets as logical sub-ledgers inside existing `Batara` (fixing `Investa` parent drop-off). Only DP Vaults `>= Rp5M` auto-upgrade to `Investa` yield tier. **Treasury tracks Customer-Level Consolidated ADB (`Parent + Vaults + Investa`)** so internal transfers net to **`IDR 0`** (`Case Pack line 561`).
2. **Fee-Waiver Cannibalization Ring-Fence (`Judge Fix`):** **Never** retroactively waive `Rp12,500/mo` admin fees on legacy `Batara Standard` branch payers (`IDR 0` organic fee erosion). Apply `Rp0` min-balance penalty waivers strictly to **`Batara Payroll`**, **`UKT/BSU Digital`**, and **`<Rp1M` `Batara Online` users with an active Obligation/KPR Vault**, while migrating `Batara Online` cleanly to a transparent `Rp2,000/mo` optional-cardless digital tier and replacing surprise `DENDA Rp5.000` with a 24h grace shield.
3. **`balé Syariah` × Bank Syariah Nasional (`BSN`) Boundary:** Per `Case Pack line 358`, `BSN` is a distinct legal entity. Anti-riba users opting for `Vault Kewajiban/DP Syariah` (`Wadiah`/`Mudharabah`) see an explicit **POJK 21/2023 Consent Modal** naming BSN before OAuth/SSO linking and transparent **BI-FAST** cross-entity settlement.

### 4.2 Signature Moat Mechanics (Summary)
- **Feature 1 — Post-Akad Home Command (`Seg #1`):** Replaces 2-account blindness with 1 card (`Cicilan ke-X/Y`, T-48h alert + 24h grace), **live `SHGB→SHM` / Roya milestone tracker + free 1-tap deed PDF** (beating BCA's email wait), in-app **`balé community` IPL** (confirmed onboarded estates first), and a **`344k+` Home Renovation Pocket**.
- **Feature 2 — Auto-Payday Obligation & House Split (`Seg #2`):** `<60s` automatic split on Payroll/BSU/UKT arrival into *Shopee-proof Obligation Vault* (24h optional lock + **mandatory `POJK 21/2023` 2FA Emergency Break-Glass** so UMR/BSU cash is never trapped) + *Dompet Jajan QRIS*.
- **Feature 3 — Pre-KPR Readiness & SLIK Guard (`Seg #3`, Month 5+):** Customer-uploaded `iDebku` PDF or formal `POJK 21/2023` pre-qual consent + monthly in-app PayLater self-audit (zero unauthorized OJK queries) + Couple Co-Signer DP Vault unlocking **50–100% Provisi/Admin waivers strictly on non-subsidized/commercial KPR & developer perks** (`BP Tapera FLPP` statutory caps/rates strictly untouched).

---

## 5. Concrete Gen Z Marketing Campaigns & Phased Roadmap (`50%` Weight)

### Narrative Flip & Positioning Test (`POS-VAULT-2027-V1`)
Stop spending corporate budget on **`0.190%`-ER TikTok lifestyle/sirup/concert blasts** and **`0.0007%`-like YouTube ads**. Reposition `balé` as **"Tempat Uang Rumah & Kewajiban Tinggal Aman Sebelum Dipakai Jajan"** — pre-tested at **feature parity (`n=400`)** before mass spend (`Case Pack line 476`).

### The 5 Actionable Campaigns (Budget-Neutral Media Reallocation)

| Campaign & Timing | Target & Pain Solved | Concrete Execution & Channel Mechanics | Primary KPIs & Counterfactual Pilot |
|---|---|---|---|
| **C1: *"Buka Kartu, Buka Sistem"*** *(Months 1–2, Phase 0 Gate)* | All `5.02m` users (`v2.8.1` `57.6%` 1★ + `Rp17B` / BUMN trust crisis) | Partner with tech/finance creators (`2.5–4.6%` ER tier) for **live stress-tests** proving `v2.8.2` ADB/Play Protect fix, IASC scam block, & 24h Co-Signer lock; replace `@btn` generic X replies with pinned changelog + ticket IDs; ban branch *"reset HP"* & agent-phone signups. | Play Store 1★ **`52.1% → <15%`**, e-wallet sync error **`<0.1%`**, `n=300` longitudinal trust survey. **Gate before C2–C5.** |
| **C2: *"Akad Kelar, Rumah Terkendali"*** *(Months 2–4, Seg #1 Beachhead)* | Post-Akad Gen Z (`11k+` devs, `77.5%` KPR, Pinhome/Rumah123) | Physical QR *"Kartu Kendali Rumah"* in `50`-developer Akad folders unlocking 1-tap Digital Deed PDFs; `T-48h` existing-borrower unlock alerts; KPR creator *"Unboxing Dokumen"* reels (`2.6–3.6%` ER tier); `344k+` home-merchant `2x balé Poin` on `>=15-day` external buffers. | **`>= +IDR 1.5m` D+30 external ADB** net of installment; `>=25%` 3-cycle IPL/bill repeat. `50k` borrower **`50`-developer cluster RCT** (`3+2` cycles). |
| **C3: *"Gaji/UKT Masuk, Pisah Dulu Baru Jajan"*** *(Months 2–4, Seg #2 Defense)* | `439k` Payroll, BSU 2026, & `3` UKT Campuses | `<60s` Payday/BSU/UKT Split prompt (`40/20/40`); instant shareable **UKT PDF Proof** (`0f1ff23e` fix); campus creators contractually showing 15s live Split demo; TikTok *"Team SeaBank vs Team Kalap Shopee"* foil duets; T-0 HR payroll slips; BSU live queue banner. | Time-to-outflow extension; **`+10 pp` D+15 inflow retention**. **`50k` Payroll + `3`-campus 3-arm cluster RCT** (Control vs Product-Only vs Product+Poin). |
| **C4: *"Bersih SLIK, Kunci DP"*** *(Months 5–12, Seg #3 Phase 2)* | Pinhome/Rumah123 + Seg #2 alumni (`UMR Rp4.5–12M`) | TikTok Finance *"SLIK Reality Check & Biaya Akad 10–20%"* reels (`3.4–5.5%` ER tier) anchored on pre-marital SLIK norms; embedded Pinhome widget (`Couple Joint DP Vault`); automated CRM graduation prompts for 1-yr payroll/UKT alumni. | **`>=15%` 3-cycle external DP repeat**; internal `Batara→DP` shift `<25%`; clean SLIK KPR lead conv. **`25k`-lead RCT** across `6` cycles. |
| **C5: `balé Poin` Streak Redesign** *(Months 2–12, All Active)* | `Segs #1–#3` (Zero spend on ghost signups / #4) | Cut `Rp8k`-style one-off/login giveaways; pay **`<= IDR 3,000`/qualifier** *only* after **3 consecutive external-funded cycles** (`<48h` sweeps = `0` pts), redeemable via low-cash ecosystem offsets (`balé community` IPL, partner home-merchant vouchers, BI-FAST packs). | **Cycles 4–5 Reward-Free Persistence** (`>=12.6%` of original assigned pool = `>=60%` of Base Cycle-3 qualifiers `[Case Pack line 613]`). |

---

## 6. Bank-Level Economics & Feasibility Boundaries (`[HYPOTHESIS]`)

> **OPEX Separation & Ramp Reality:** Media/creator/dev-kit/fieldwork spend is funded via **budget-neutral reallocation** of BTN's `0.190%`-ER brand media. Separately, the Vault unit-economics model tracks **`IDR 300.0m`** fixed Vault/SLIK/IPL annual engineering opex + **`IDR 157.5m`** Base `balé Poin` pool (funded within existing promo/loyalty budgets):

- **Annualized Steady-State Run-Rate (`250,000` deduplicated `#1 + #2` households `[HYPOTHESIS pending borrower-payroll deduplication]`, `15%` organic baseline, `2.00%` Base marginal spread):**
  - **Base (`+6.0 pp` lift = `15,000` incremental savers × `IDR 1.75m` net external ADB = `IDR 26.25bn` ADB):** Funding value `IDR 525.0m` + net fee contribution `IDR 150.0m` (`IDR 0` legacy `Batara Rp12.5k` fee erosion) − `balé Poin` `IDR 157.5m` (`52.5k` qualifiers × `IDR 3,000`) − variable ops `IDR 60.0m` − fixed opex `IDR 300.0m` = **`+IDR 157.5m`** net annualized operating contribution (vs **`−IDR 250.0m`** in Case Pack's `IDR 8,000` cash-promo example).
  - **Break-Even Hurdles:** **`IDR 18.38bn`** total incremental ADB (**`IDR 1.23m`/saver**, <50% of Case Pack's `IDR 2.50m`) and **`+4.34 pp`** lift (vs `+8.57 pp`).
  - **Downside (`+3.0 pp`, `1.20%` spread):** **`−IDR 345.0m`** — proving why **Phase 0 (`v2.8.1` fix)** is mandatory before scaling. *(Actual Year-1 calendar contribution earns `balance-days / 365`, ~`40–55%` of steady-state funding value during Months 1–12 ramp, landing near break-even.)*

---

## 7. Supporting Evidence Dossier Index
- Pain points, Dec 2026 `v2.8.1` diagnostics & verbatim IDs: [swarm_painpoints.md](file:///C:/Users/fauzi/.gemini/antigravity/brain/2c0401f3-9954-4e0d-9628-027df953d2a5/scratch/swarm_painpoints.md)
- Gen Z life-event segmentation & priority matrix: [swarm_segments.md](file:///C:/Users/fauzi/.gemini/antigravity/brain/2c0401f3-9954-4e0d-9628-027df953d2a5/scratch/swarm_segments.md)
- Savings × `balé` product flows & unit economics: [swarm_product_vault.md](file:///C:/Users/fauzi/.gemini/antigravity/brain/2c0401f3-9954-4e0d-9628-027df953d2a5/scratch/swarm_product_vault.md)
- 5 Gen Z campaigns, RCT designs & 3-phase roadmap: [swarm_campaigns.md](file:///C:/Users/fauzi/.gemini/antigravity/brain/2c0401f3-9954-4e0d-9628-027df953d2a5/scratch/swarm_campaigns.md)
- Independent BCC Judge audit & regulatory matrix: [swarm_judge_audit.md](file:///C:/Users/fauzi/.gemini/antigravity/brain/2c0401f3-9954-4e0d-9628-027df953d2a5/scratch/swarm_judge_audit.md)
