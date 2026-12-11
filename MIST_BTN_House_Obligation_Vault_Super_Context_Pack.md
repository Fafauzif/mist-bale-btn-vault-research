# MIST 23rd IMCC (`balé by BTN`) — Complete Deep-Dive Context Pack: The "House & Obligation Vault" Playbook

> **Shareable Working Context Pack** | **Generated:** `2026-12-11 (WIB)` | **Submission Deadline:** `19 December 2026, 23:59 GMT+7 (WIB)`  
> **Official Format (`[B01, p. 11]`):** A4 proposal paper, Times New Roman 12 pt, 1.5 line spacing, 2.54 cm (1 in) margins, justified text, **max 20 pages** (excl. cover & appendix), academic writing + APA 7th ed., include `balé by BTN` & `MIST FEB UI` logos, **zero university affiliation mentions**.  
> **MIST Scoring Matrix (`[B01, p. 10]`):** Research & Customer Insight (**20%**) · Strategic Positioning & Differentiation (**20%**) · Savings–`balé` Integration (**25% + Tie-Breaker**) · Customer Habit & Business Impact (**20%**) · Feasibility & Implementation Roadmap (**10%**) · Presentation & Argumentation (**5%**).

> **Epistemic Tagging Legend (`MIST_Master_AI_Context_Pack.md` Line 129):**  
> `[BRIEF]` = Stated in official case brief/pack · `[REPORTED]` = Disclosed by identified org/regulator · `[OBSERVED]` = Directly counted in our scraped datasets · `[DERIVED]` = Arithmetic from verified inputs · `[PROPOSAL]` = Proposed design/campaign · `[HYPOTHESIS]` = Testable assumption or illustrative scenario · `[UNKNOWN]` = Unsettled without sponsor data or fieldwork.

---

## 1. Case Baseline & The Core Business Problem (`[BRIEF / REPORTED / DERIVED]`)

### 1.1 BTN & `balé by BTN` 9M26 Financial Baseline
- **App Reach vs. Deposit Depth Paradox:** `balé by BTN` reached **5.02 million** registered users (`+57.6% YoY`, Sep 2026 `[REPORTED, E01]`), **2,239.4 million** events worth **IDR 103.5tn** in 9M26 `[E02, E03]`, and **IDR 20.1tn** `balé` user savings `[E02]`. Yet BTN's consolidated deposits (`DPK`) grew only **`+3.8% YoY`** (**IDR 446.1tn** `[E07]`) against **`+14.6% YoY`** loan growth (**IDR 436.6tn** `[E11]`), forcing BTN to cut 2026 deposit guidance from `7–9%` to `3–5%` `[E11]`.
- **CASA Composition Skew:** Consolidated CASA is **50.7%** (**IDR 226.2tn** `[E08]`) — roughly **34.1 percentage points** below same-period BCA (`84.8%` CASA `[M05]`) — and is heavily skewed to institutional/corporate **Current Accounts (`Giro`: IDR 175.9tn**, `68%` of YoY CASA growth `[DERIVED, E09]`) while **Retail Savings (`Tabungan`) sit at only IDR 50.3tn** (`11.28%` of total deposits / `22.24%` of CASA `[DERIVED, E09]`), with `1.4%` YTD savings Cost of Funds vs `3.3%` total CoF `[E10]` and a `6.00%` BI-Rate (`Nov 2026` `[M11]`).
- **BTN's Structural Right-to-Win Assets (`[REPORTED, E12–E15]`):** **77.5%** housing loan concentration (`46.2%` subsidized FLPP, `26.1%` non-subsidized), **81%** subsidized mortgage market share and **38%** overall mortgage share (Jun 2026), **~439,000** payroll accounts (`balé Korpora`), **344,000+** merchants, **11,000+** developer partners, and digital mortgage origination partnerships with **Pinhome & Rumah123** (Jun/Aug 2026).
- **Non-Extrapolation Guardrails (`Case Pack Lines 170, 181, 358`):**
  1. Do **not** claim the reported `IDR 14.5m` (active `>=4` tx) vs `IDR 8.0m` (passive `1–3` tx) vs `IDR 1.9m` (non-`balé`) average balance gap (`[E04]`) as causal uplift — group sizes, medians, and baseline income/payroll mix are `[UNKNOWN]`.
  2. `Tabungan BTN Investa` requires `Batara` as a parent account (`[B07]`), so moving money `Batara → Investa` yields **`IDR 0`** net bank-level deposit growth (`[line 561]`).
  3. `balé Syariah` maps to **Bank Syariah Nasional (BSN)**, a **separate legal entity** (`[line 358]`).

### 1.2 Core Diagnosis (Passing the Mentoring Notes *Flip-to-Opposite* Test)
BTN does **not** suffer from low awareness (`5.02m` users, `143.6M` official TikTok plays, `21.9M` YouTube launch views). BTN suffers from **post-origination cash custody failure**:
- Indonesian Gen Z deliberately split **"Vault vs. Daily QRIS"** across apps (`@unmagnetism` thread), yet treat BTN strictly as a **2-day KPR pass-through** (*"penampungan sementara"*, `[BRIEF Scenario 1]`) or **Day-1 payroll/BSU/UKT sweep pipe** (*"most of it"* transferred out on payday `[BRIEF Scenario 2]`).
- **Why:** BTN's own app regressions (`v2.8.1` `57.6%` 1-star), `Batara` `Rp1M` min-balance / `Rp12.5k` fee friction, post-akad dual-account & deed opacity, and post-`Rp17B` trust skepticism drive cash straight to **SeaBank**, **Bank Jago (`Kantong`)**, **BCA**, and **Blu**.
- **Flip-to-Opposite Verdict:** Claiming *"Gen Z avoids holding buffer cash in BTN because autodebet/fee opacity, Batara penalties, and post-akad friction make idle balances feel unsafe and unrewarded"* has a rational debatable opposite (*"Gen Z prefers consolidating bills, emergency buffers, and daily spend in their mortgage/payroll bank for simplicity"*, as seen at BCA/Mandiri) — **PASSES**.

---

## 2. Multi-Platform Empirical Evidence (`n=20,592` Scraped Records, `[OBSERVED]`)

### 2.1 Dataset Inventory
1. **Google Play Store (`btn_mobile_banking_reviews.csv`):** **`17,927`** reviews (`2023-01-25` to `2026-12-10`), overall avg **`3.37 / 5.00`** (`5,682` 1★ = **31.7%**, `1,161` 2★ = `6.5%`, `1,095` 3★ = `6.1%`, `826` 4★ = `4.6%`, `9,163` 5★ = **51.1%**).
2. **X / Twitter (`x_all_deduped.json`):** **`2,207`** deduplicated tweets & viral replies (`2,097` excluding official `@bankbtn`/`@btn`/`@bankbsn_id`; `284` in `x_genz_housing`; `558` organic competitor mentions; `230` clean organic BTN tweets after filtering false positives like *"Gareth Bale"* / *"jacket bales"* / Japanese *"赤帯"*).
3. **TikTok Videos (`existing_tiktoks_136.json`):** **`136`** videos totaling **`170,150,517`** plays (`1,203,520` likes, `25,277` comments, `133,116` shares, `187,834` saves).
4. **TikTok Comments (`tiktok_comments_all.json`):** **`322`** comments across `8` viral videos (`@btn`, `@lensightid`, `@mmshiraz`, `@mangtp07`, `@engkeskes`, `@finanza_id`, `@officialinews`, `@doddybicarainvestasi`).
5. **YouTube (`n=10` top results for `bale by btn`):** Launch ad (`CDC2y-w_h6g`): `21.9M` views / `159` likes (`0.0007%`); *"Daily Cleaning di balé"* (`_rNmIem6lRg`): `1.88M` views / `19` likes; ADB Debugging fix (`BC-OW-VgFp0`): `3,711` views.

---

### 2.2 Google Play Store Deep-Dive: Rebrand Regression & December 2026 Spike (`52.1%` 1-Star)

| App Era / Version Cohort | Reviews (`n`) | 1-Star (`n`, `%`) | 5-Star (`n`, `%`) | Avg Score | Active Dates |
|---|---:|---:|---:|---:|---|
| **`v1.x` (`BTN Mobile` era)** | 9,653 | 2,597 (26.9%) | 5,382 (55.8%) | **3.56** | `2023-01-25`..`2026-11-12` |
| **`v2.x` (`balé by BTN` era)** | 4,713 | 1,929 (40.9%) | 1,877 (39.8%) | **2.95** | `2024-12-14`..`2026-12-10` |
| **Date window `>=2025-02-09` (incl. blank vers)** | 5,497 | 2,241 (40.8%) | 2,237 (40.7%) | **2.99** | `2025-02-09`..`2026-12-10` |
| **`v2.7.1` (pre-2.8 recovery)** | 381 | 106 (27.8%) | 222 (58.3%) | 3.60 | `2026-08-07`..`2026-12-10` |
| **`v2.8.0` (late Sep–Dec 2026)** | 393 | 139 (35.4%) | 187 (47.6%) | 3.22 | `2026-09-24`..`2026-12-10` |
| **`v2.8.1` (Nov 28–Dec 10, 2026)** | **132** | **76 (57.6%)** | **33 (25.0%)** | **2.30** | `2026-11-28`..`2026-12-10` |

- **Why Dec 2026 Spiked (`n=165`, `86` 1★ = `52.1%`, avg `2.47` vs Oct `29.0%` & Nov `38.1%`):** **`v2.8.1`** accounted for **119/165 (`72.1%`)** of Dec reviews and **67/86 (`77.9%`)** of Dec 1-star reviews:
  - **Login / cannot open / fingerprint lock:** `26 / 86` (`30.2%`)
  - **UI / missing mutasi / numpad confusion:** `21 / 86` (`24.4%`)
  - **QRIS / BI-FAST / e-wallet → KPR balance sync failures:** `13 / 86` (`15.1%`)
  - **False-positive *"Malware / aplikasi pihak ke-3 / Play Protect"* blocks:** `7 / 86` (`8.1%`, incl. `#1` Dec review `up=110`)
  - **ADB / Developer Options / root locks:** `2 / 86` (`2.3%`)

**Full Play Store 1-Star Themes (`n=5,682`) & Verbatim Proof:**
1. **UI / Rebrand / Update Friction (`1,294` = `22.8%`):** `reviewId=0a2dbc6d-10b0-40a8-b8ce-2d5a72b12cc9` (`2024-12-21`, `v2.0.1`, `1★`, `up=299`): *"Semenjak update jadi bale malah makin kacau, aplikasi suka keluar sendiri, top up e-wallet kadang sering nyangkut..."*
2. **Login / Crash / Cannot Open (`1,171` = `20.6%`) & OTP/Verification Loops (`904` = `15.9%`):** `v2.8.1` asks for password when users only created a PIN; 1–3x wrong PIN forces branch (`KC`) unlock; outbound SMS-premium verification fails when pulsa = Rp0 (`@ddewayuu` `253.5k` TikTok plays).
3. **QRIS / BI-FAST / Transfer Failures (`759` = `13.4%`):** `reviewId=f823613f-b0bf-4846-b10d-1e49ac4b13dd` (`2026-11-06`, `v2.8.0`, `1★`, `up=66`): *"sering banget gak bisa login... apalagi pas mau bayar pake qris ya Allah sampai malu gaj jadi beli"*.
4. **Dual-Account / Rekening Confusion (`477` = `8.4%`):** `reviewId=3039eb75-66c6-40f3-9b16-d080007ce063` (`2024-03-01`, `1★`, `up=13`): *"Sya punya rek BTN karena ikut KPR. Untuk penampungan sementara... Gak harus punya Kartu Fisik dong... Tapi ini di logo putih WAJIB punya Kartu"*.
5. **Device / ADB / Malware / Play Protect Locks (`417` = `7.3%`):** `reviewId=91e861f6-f33c-48b2-ba4c-d61fb8623c72` (`2026-12-01`, `v2.8.1`, `1★`, `up=110`): *"Aplikasi tidak bisa masuk, curiga aplikasi pihak ke 3, menggangu aktifitas keuangan saya..."*; `reviewId=f38fbfc6-1458-4db3-a916-7c7a181e3954` (`2026-12-02`, `v2.8.1`, `1★`, `up=21`): *"ke cab BTN malah suruh di reset hpnya... auto pindahkan saja saldo ke bank lain."*
6. **CS Slow (`409` = `7.2%`):** 10-day transfer dispute SLAs.
7. **Batara Min-Balance / Admin Fees (`384` = `6.8%`; `37/230 = 16.1%` organic X):** `Batara Online` `Rp1,000,000` min-balance rule (`@vanillajukebbox` `1934069888362127714`); `Rp12.5k vs Rp2k` fee opacity (`reviewId=f3a549b1-4a7d-4186-9348-0537db344c60` `up=32`: card closed silently due to admin fee); **`Investa` = `0` exact word-match mentions** (`\binvesta\b`: `0 / 17,927`).
8. **Autodebet / `DENDA Rp5.000` Opacity (`171` = `3.0%`) & E-Wallet Sync Bugs:** `reviewId=8ef2e39b-406a-40d1-b044-ca9b89df07e4` (`2026-12-07`, `v2.8.1`, `1★`, `up=53`): *"sudah 2x saya transfer untuk bayar KPR lewat e-wallet. Notifikasi berhasil... Tapi di rekening utama tidak ada saldo masuk & nominal 0"*; `reviewId=01e5c910-68c1-4f08-a73f-0b005808ecc2` (`2026-09-02`, `v2.7.1`, `1★`, `up=23`): *"ada DENDA 5.000 saldo dibawah ketentuan"*; `reviewId=38e381e3-9012-4fb1-833c-d3ef2f3ad35e` (`2026-08-01`, `1★`, `up=29`): *"tiba2 saldo di rekening hilang!! tanpa ada konfirmasi apapun... jadi takut untuk menyimpan uang"*.
9. **Captive Inflow & Estate Pain (`>=2025-02-09`):** `KPR` (`n=80`, avg `2.29`), `Payroll/Gaji/Gajian` (`n=24`, avg `2.29`; `368a878f`: *"kalau bukan krn payroll lewat BTN, ogah banget"*), `BSU` (`n=10`, avg `2.10`; `7b7c5fd7`: *"3 hari pengajuan... ku instal livin mandiri, 3 menit BSU cair"*), `UKT/Kuliah` (`n=8` exact, avg `1.50`; `0f1ff23e`: UKT PDF receipt blocked), `bale community` (`1` exact word-match; `34` 1★ broader community/estate; `bd3806f0`: *"1 minggu tetap gak bisa masuk"*), `Kost/Sewa` = **`0` exact word-match**.

---

### 2.3 X / Twitter & TikTok Deep-Dive: Advocacy, Gen Z Housing & Competitor Pull

1. **Advocacy & Organic Noise:**
   - `@txtdarigajelas` Best M-Banking Poll (`2090818755467305052`, `n=417`): BCA `28.3%`, SeaBank `14.4%`, Livin' `13.4%`, BRImo `9.6%`, Bank Jago `8.2%`, Blu `7.4%`, BSI `7.0%`, Wondr `6.7%`, CIMB Octo `4.1%`, Krom `2.4%`, Jenius `1.7%`, **BTN/balé `1.4% (6/417)`** (dead last).
   - `bale btn` X (`BmR2lhFGBkJaaYxvw`, `n=160`): `158/160 (98.75%)` official `@bankbtn` noise; `2/160 (1.25%)` organic (`@ponakannyawanda` missing nominal in push, `@th0tgetic` forced sales signup on rep's phone -> immediate `Rp100k` withdrawal to GoPay).
2. **Gen Z Housing Barriers (`x_genz_housing`, `n=284`):**
   - Rent/Kost-vs-Buy / Income anxiety: **98 (34.5%)** (`@perogeremmer` `9.7k` likes: *"Mustahil beli rumah di usia 20-an tanpa bantuan ortu"*; `@edi.mariadi8` TikTok `196` likes: *"rata rata gajih buruh 4 juta 500 .asal ngomong aja 20 juta"*).
   - **SLIK OJK / PayLater / Pinjol rejection fear:** **33 (11.6%)** (`@fajrek1` `2120320613621596637`, `5,444` likes: *"Pinjol 3 juta yg telat bayar? Itu yg bikin gue berhenti scroll"*; `@miillkttaee` `688` likes: pre-marital SLIK check; `35.5m` bank paylater accounts Oct 2026).
   - KPR rejection/floating shock: **29 (10.2%)**; DP wall: **13 (4.6%)**; Hidden `10–20%` akad/notaris/BPHTB/floating reserve: **6 (2.1%)** (`id=1944678698285961298`, `811` likes — buyer rule-of-thumb, not BTN tariff).
3. **Post-Akad Deed/Roya Friction (`52/322 = 16.1%` TikTok Comments):**
   - `@cindhy_21` (`digg=39` on `@mangtp07`): *"setahun lagi KPR lunas,,baru tau ini,,ga pegang salinan surat apa2"*; `@assa.widhi` (`digg=7`): *"di bca minta gratis.. lewat email, sehari langsung dikirim"*; `reviewId=f0af404e` (`v2.6.0`): *"Menu cek dokumen legalitas gak bisa diakses padahal sudah kredit 30 bulan"*; `reviewId=b6261cc7`: developer vs BTN blame over `SHGB→SHM`.
4. **Why Competitors Win Cash (`n=558` organic X tweets `\b(seabank|jago|blu|bca)\b` excl. official):**
   - **Kantong / Budgeting Isolation (`88/558 = 15.8%`):** `@bibitid` (`337` likes): *"1. Gajian = Jago, 2. Budgeting = Jago, 3. Dana darurat = Bibit & Kantong Jago"*.
   - **Shopee Ecosystem Pull + Impulse Confession (`80/558 = 14.3%`):** `@okky.kurniawan30` (TikTok `cid=7678636062843339528`, `digg=80`): *"aku team seabank, tapi hati hati kalap untuk belanja d shopee hehehehe"*.
   - **Zero Admin / Free BI-FAST (`74/558 = 13.3%`)** & **App Speed / Scam-Block (`71/558 = 12.7%`):** `@mortaliel` (`10,531` likes on BCA blocking transfers to scam accounts).
   - **BUMN Skepticism & `Rp17B` Crisis (`44/558 = 7.9%` X; `53/322 = 16.5%` TikTok comments; `5` TikToks = `5.03M–5.67M` plays):** `@skipberat` (`30.8k` likes): *"BCA please tetep swasta"*; `@joycehijau` (directly on `@btn`'s free-admin TikTok!): *"takut ah duit raib kaya yg lai viral"*.
5. **TikTok Engagement Gap (`n=136` videos):**
   - Official `@btn` (`9` vids): **`143,589,280` plays (`84.4%`) → `0.190%` ER** (`0.188%` launch, `0.132%` HUT75, `0.220%` lifestyle).
   - Creators & News (`127` vids): **`26,561,237` plays → `4.099%` ER (`21.6x` higher)** (`@engkeskes` UKT `7.64%`, `@zabdielsoriton` `5.00%`, `@elson.lo` `3.76–5.46%`, `@mangtp07` `2.30–3.64%`, `@mmshiraz` `2.61%`, `@piupiuurandomly` `3.44%`, `@doddybicarainvestasi` `2.54–4.62%`).

---

## 3. Swarm Gen Z + Life-Event Segmentation & Priority Matrix

| Priority | Gen Z Sub-Segment (`[SCENARIO ASSUMPTION]` Profile) | Reachable BTN Entry Pipe | Money-Flow Leak & Psychological Barrier | Right-to-Win (`Flip-to-Opposite` Passes) |
|---|---|---|---|---|
| **#1 Beachhead** *(Launch Months 2–4)* | **Newly-Disbursed & Post-Akad Gen Z / Young KPR Households** (`24–33` yrs; FLPP & commercial) | **`77.5%`** housing book (`81%` FLPP, `38%` KPR), **`11k+` devs**, Pinhome/Rumah123 | Transfers exact installment 1–2 days pre-due date; leaves `Rp0` buffer due to autodebet/sync fear, 2-account blindness & zero deed/IPL utility (*"Post-Akad Betrayal"*) | **Physical & Legal Custody Moat:** SeaBank/Jago/Blu have zero KPR ledgers, zero FLPP/deed custody (`SHGB→SHM`/roya), zero developer/IPL hooks (`balé community` coverage across `11k+` devs is `[UNKNOWN]`) |
| **#2 Immediate Defense** *(Parallel Months 2–4)* | **Captive Payroll, BSU 2026 & Campus UKT Rail Users** (`18–28` yrs; `IDR 2M–7M/mo`) | **`~439k` Payroll**, `BSU 2026` (`Permenaker 16/2026`), contracted campuses (`3.2M` UKT reach) | Sweeps inflow out on Day 1 (`[BRIEF Scenario 2]`; exact `%` `[UNKNOWN]`) to SeaBank/Jago due to `Batara Rp1M` min-balance/`Rp12.5k` fees, inflow-day crashes, & `Rp17B` fear | **Owned Inbound Pipe:** Money lands in BTN *before* Shopee/SeaBank sees it; instant `<60s` split locks obligations before Day-1 sweep |
| **#3 Phase 2 Pipeline** *(Month 5+)* | **First-Jobber Pre-KPR & SLIK-Anxious Dreamers** (`22–29` yrs; `IDR 4M–12M/mo`) | **Pinhome / Rumah123**, `balé Properti`, Seg #2 alumni | Parks DP in Bibit/Jago/SeaBank (`Investa` = `0` Play Store mentions); paralyzed by SLIK/PayLater rejection & `10–20%` hidden akad costs | **Underwriting Moat:** Only BTN converts saving streaks + PayLater discipline into verifiable **KPR Readiness & commercial/partner Akad waivers** |
| **#4 Deprioritized** *(Year-1 Passive)* | **Rent / Kost-to-Home Transitioners** (`22–32` yrs; `34.5%` pro-renting) | **Unowned cold market** (`0 / 17,927` exact Play Store `kost/sewa` mentions) | *"Mending ngontrak"* mindset + entrenched Jago/SeaBank rent habits; paid acquisition burns negative ROI (`Case Pack p. 599`) | **Negative Right-to-Win Today → `IDR 0` Year-1 paid CAC** |

---

## 4. Product & `Savings × balé` Architecture (`25%` Weight + Tie-Breaker)

### 4.1 Phase 0 Operational & Trust Fixes (Mandatory Before Growth)
1. **Tiered RASP + Zero-Pulsa Auth + BSU Cache Isolation:** Stop hard-locking standard phones for Developer Options/ADB (`417` 1★) — allow read-only view and enforce `POJK 21/2023` step-up 2FA for debits, naming any conflicting package explicitly. Replace outbound paid SMS-premium checks with device-key push/WhatsApp OTP and `e-KTP` video-KYC PIN recovery (`904` OTP 1★). Isolate KPR/balance read-caches and UKT PDF rendering from BSU/payday queues.
2. **3-Line Real-Time Ledger + Nominal Push + Autodebet Grace:** Show `Available Spendable / Pending Settlement / Locked in Vault` so BI-FAST/e-wallet top-ups never display `Rp0` (`v2.8.1` `up=53` bug). Put exact `Rp` nominals in push alerts (`@ponakannyawanda`). Send `T-48h / T-24h` autodebet pre-alerts + **24-hour grace retry** before late fees or `DENDA Rp5.000`.
3. **Post-`Rp17B` Security Controls:** Pre-transfer **IASC/Komdigi scam-account blocking**, optional **24h Vault cooling-off / Couple Co-Signer lock**, immutable **`POJK 22/2023` dispute SLA tracker**, and **hardware-locked anti-ghost KYC** blocking sales reps from registering users on rep-owned phones (`@th0tgetic`).

### 4.2 Account Reconciliation & Legal Entity Boundaries (`Judge-Verified`)
- **1-Parent `Batara` Chassis + Virtual Purpose Sub-Ledgers:** Embed `KPR & IPL Vault`, `Payday Obligation Vault`, `Dompet Jajan`, and `DP Rumah Vault` inside existing `Batara` (zero extra KYC drop-off). Only DP Vaults `>= Rp5M` auto-upgrade to `Investa` yield. **Treasury measures Customer-Level Consolidated ADB (`Parent + Vaults + Investa`)** so internal shifts net to **`IDR 0`**.
- **Fee-Waiver Cannibalization Ring-Fence:** Legacy `Batara Standard` (`Rp12.5k/mo`) branch payers receive **`IDR 0` retroactive rebate** (protecting `~Rp900m–Rp5.6bn/yr` organic fee income). Conditional `Rp0` min-balance penalty waivers apply strictly to **`Batara Payroll`**, **`UKT/BSU Digital`**, and **`<Rp1M` `Batara Online` users maintaining an active Obligation/KPR Vault**, while `Batara Online` standardizes transparently at `Rp2,000/mo` optional-cardless.
- **`balé Syariah` × Bank Syariah Nasional (`BSN`) Separation (`Case Pack Line 358`):** Explicit **`POJK 21/2023` Consent Card** naming BSN prior to OAuth/SSO linking into `BSN Wadiah/Mudharabah` Vaults, settled over `BI-FAST` with zero commingled ledgers.

### 4.3 End-to-End Mechanics of the Three Signature Vault Features
- **Feature 1 — Post-Akad Home Command & Digital Document Vault (`Seg #1`):**
  - *Trigger → Action:* Day-0 Akad from `11k+` devs/Pinhome or `T-48h` alert → Unified Home Command Card (killing 2-account blindness) + live `SHGB→SHM / AJB / Roya` tracker + **1-tap free deed PDF** + embedded `balé community` IPL (on confirmed onboarded estates) + `344k+` home-merchant Renovation Pocket (`2x balé Poin` on `>=15d` external buffers). *Failure:* Delayed developer deeds show explicit *"Pending di Notaris/BPN sejak [Date]"* + `POJK 22/2023` SLA escalation.
- **Feature 2 — Auto-Payday Obligation & House Split (`Seg #2`):**
  - *Trigger → Action:* `<60s` on `balé Korpora` Payroll / `BSU 2026` / `UKT` credit → 1-tap preset split (`40% Kewajiban/Kost/UKT Vault` | `20% Dana Aman` | `40% Dompet Jajan QRIS`) + optional 24h anti-Shopee lock + instant shareable **UKT PDF receipt**. *Failure:* Mandatory **1-tap `POJK 21/2023` 2FA Emergency Break-Glass** & *"Skip Vault This Month"* option so `UMR Rp4.5M`/BSU earners are never trapped.
- **Feature 3 — Pre-KPR Readiness Vault & SLIK / PayLater Guard (`Seg #3`, Month 5+):**
  - *Trigger → Action:* Pinhome/Rumah123 CTA or Seg #2 alumni trigger → Customer uploads **OJK `iDebku` PDF** (or formal `POJK 21/2023` pre-qual consent; ongoing monthly tracking via **in-app PayLater self-audit + internal BTN signals** — zero unauthorized monthly OJK queries) + **Honest `DP + 10–20%` (`[OBSERVED X buyer rule-of-thumb]`) Akad Simulator** + Time-Locked Couple DP Vault → `6` clean external cycles unlock **50–100% Provisi/Admin waivers strictly on Non-Subsidized/Commercial KPR or developer-partner perks** (`BP Tapera FLPP` statutory caps/rates strictly untouched).

---

## 5. Concrete Gen Z Marketing Campaigns, KPIs & 3-Phase Roadmap (`50%` Weight)

### Core Positioning & `POS-VAULT-2027-V1` Test Card
- **Positioning:** *"Tempat Uang Rumah & Kewajiban Tinggal Aman Sebelum Dipakai Jajan"* — turning SeaBank's Shopee impulse leak into BTN's protective wedge while anchoring on Indonesia's `#1` housing custody rail.
- **Pre-Scale Positioning Test Card (`n=400`, feature parity):** Test Vault narrative vs current super-app tagline (`200` Seg #1 + `200` Seg #2) on a `Rp6,000,000` paycheck allocation task; require `>= +15 pp` Day-15 BTN allocation lift before mass rollout.

### Five Actionable Campaigns (Budget-Neutral Media Reallocation)
> Media/creator fees, `50`-dev QR kits, and `n=400 / n=300` surveys are funded by **reallocating existing `@btn` `0.190%`-ER brand-ad media**, separate from the `IDR 300.0m` tech opex and `IDR 157.5m` `balé Poin` pool.

1. **C1 *(Months 1–2, Phase 0 Gate)* — *"Buka Kartu, Buka Sistem"* (Trust-Repair & Security Proof):** Tech/finance creators (`2.5–4.6%` ER tier) run unscripted live stress-tests proving `v2.8.2` ADB fix, IASC scam block, and 24h co-signer lock; replace `@btn` X copy-paste with pinned version changelogs + ticket IDs; ban branch *"reset HP"* advice & agent-phone signups. **Gate:** Play Store 1★ `52.1% → <15%`, sync error `<0.1%`, BSU uptime `>=99.5%`.
2. **C2 *(Months 2–4, Seg #1 Beachhead)* — *"Akad Kelar, Rumah Terkendali"* (Day-0 Akad Lock-In):** Physical QR *"Kartu Kendali Rumah"* in `50`-dev Akad folders unlocking Digital Deeds; `T-48h` existing-borrower unlock alerts; KPR creator *"Unboxing Dokumen"* reels (`2.6–3.6%` ER tier); `344k+` home-merchant `2x` points. **Pilot:** `50k` borrowers across `50` developers (`25 vs 25` cluster RCT, `3+2` cycles); **KPI:** `>= +IDR 1.5m` D+30 external ADB, `>=25%` 3-cycle IPL repeat.
3. **C3 *(Months 2–4, Seg #2 Defense)* — *"Gaji/UKT Masuk, Pisah Dulu Baru Jajan"* (Payday Split Challenge):** `<60s` inflow Split + instant UKT PDF proof; campus creators (`3` campuses) contractually demoing live 15s Split (not pure memes); TikTok *"Team SeaBank vs Team Kalap Shopee"* foil duets; HR payroll slip triggers; BSU queue rescue card. **Pilot:** `50k` Payroll + `3`-campus 3-arm cluster RCT (`BAU` vs `Product-Only` vs `Product+Poin`); **KPI:** `+10 pp` D+15 inflow retention.
4. **C4 *(Months 5–12, Seg #3 Phase 2)* — *"Bersih SLIK, Kunci DP"*:** Finance creator *"SLIK Reality Check & Gaji Rp4.5–12M KPR"* reels (`3.4–5.5%` ER tier) tapping pre-marital SLIK norms; Pinhome/Rumah123 Couple DP Vault widget; Seg #2 alumni graduation CRM. **Pilot:** `25k`-lead RCT (`6` cycles); **KPI:** `>=15%` 3-cycle external DP repeat, `<25%` internal `Batara` cannibalization.
5. **C5 *(Months 2–12, Cross-Cutting)* — `balé Poin` Streak Redesign:** Eliminate `Rp8k` one-off/login giveaways; pay **`<= IDR 3,000`/qualifier** *only* after **3 consecutive external-funded cycles** (`<48h` sweeps = `0` pts), redeemed via low-cash ecosystem offsets (`balé community` IPL, partner merchant vouchers, BI-FAST packs). **Gate:** **Cycles 4–5 Reward-Free Persistence `>=12.6%` of original assigned pool** (`>=60%` of Base Cycle-3 qualifiers `[Case Pack line 613]`).

---

## 6. Bank-Level Unit Economics & Break-Even (`[HYPOTHESIS]`)

> **Annualized Steady-State Run-Rate (`250,000` deduplicated `#1 + #2` households `[HYPOTHESIS pending borrower-payroll deduplication]`, `15%` counterfactual baseline):** Actual Year-1 calendar contribution earns `balance-days / 365` (`~40–55%` of steady-state funding value during Months 1–12 ramp), placing Year-1 actuals near break-even.

| Metric (IDR) | Downside (`+3 pp`, `1.2%` spread) | Illustrative Base (`+6 pp`, `2.0%` spread) | Upside (`+10 pp`, `2.6%` spread) |
|---|---:|---:|---:|
| **Incremental Persistent Savers** | `7,500` | **`15,000`** | `25,000` |
| **Effective Incremental External ADB / Saver** | `IDR 1.00m` | **`IDR 1.75m`** | `IDR 2.50m` |
| **Total Incremental External ADB** | `IDR 7.50bn` | **`IDR 26.25bn`** | `IDR 62.50bn` |
| **1. Annualized Funding Value (`ADB × Spread`)** | `IDR 90.0m` | **`IDR 525.0m`** | `IDR 1,625.0m` |
| **2. Incremental Net Fee Contribution** (`4k / 10k / 18k`) | `IDR 30.0m` | **`IDR 150.0m`** | `IDR 450.0m` |
| **3. Foregone `Batara Standard Rp12.5k` Fees** (ring-fenced) | `IDR 0` | **`IDR 0`** | `IDR 0` |
| **4. `balé Poin` (`IDR 3,000` across `45k / 52.5k / 62.5k`)** | `−IDR 135.0m` | **`−IDR 157.5m`** | `−IDR 187.5m` |
| **5. Variable Servicing/Fraud Ops (`IDR 4,000`/incr.)** | `−IDR 30.0m` | **`−IDR 60.0m`** | `−IDR 100.0m` |
| **6. Fixed Annual Vault/SLIK/IPL Tech Opex** | `−IDR 300.0m` | **`−IDR 300.0m`** | `−IDR 300.0m` |
| **Net Annualized Operating Contribution** | **`−IDR 345.0m`** | **`+IDR 157.5m`** | **`+IDR 1,487.5m`** |

- **Base Break-Even Hurdles:** **`IDR 18.38bn`** total incremental ADB (**`IDR 1.23m`/saver**, vs `IDR 2.50m` in Case Pack `p. 601`) and **`+4.34 pp`** lift (vs `+8.57 pp` in Case Pack `p. 602`).

---

## 7. Judge Audit Trail, Regulatory Mitigations & Team Next Steps

- **12 Swarm Audit Defects Caught & Fixed (`[VERIFIED]`):** Removed unverified `80–95%` Day-1 sweep claim (`Scenario 2` = *"most of it"* `[HYPOTHESIS/UNKNOWN]`); harmonized Play Store (`>=2025-02-09` `n=5,497`, `UKT n=8`, `Investa/Kost = 0` exact) and X denominators (`n=558`, `0.190%` vs `4.099%` ER); ring-fenced `Batara Standard Rp12.5k` fee cannibalization; separated Year-1 ramp (`balance-days/365`) from steady-state run-rate; restricted SLIK Guard to `iDebku` upload / `POJK 21/2023` consent + in-app PayLater self-audit; kept `BP Tapera FLPP` statutory caps untouched; enforced `BSN` legal separation; and added original-assigned-denominator Cycles 4–5 gates (`>=12.6%`).
- **Mandatory Fieldwork Before `19 Dec 2026` Paper Submission:**
  1. Run `POS-VAULT-2027-V1` (`n=400`) + `12–18` purposive behavioral interviews (`MIST_Master_AI_Context_Pack.md` lines 388–420) so primary team fieldwork backs willingness-to-retain.
  2. Keep `[HYPOTHESIS]` / `[UNKNOWN]` flags explicit on internal sponsor unknowns (`balé community` estate coverage across `11k+` developers, exact borrower-vs-payroll overlap, and baseline Day-1 sweep `%`).
