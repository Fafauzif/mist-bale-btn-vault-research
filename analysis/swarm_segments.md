# Gen Z & Life-Event Segmentation + Money-Flow Model (`balé by BTN`)

**Author:** `@genz-segmenter`  
**Anchors:** MIST 23rd Case Pack (`MIST_Master_AI_Context_Pack.md`), `scraped_evidence_dossier.md`, `@painpoint-miner` (#7/#9/#11), and verified Python cuts across `btn_mobile_banking_reviews.csv` (`n=17,927`), `x_all_deduped.json` (`n=2,207`), `tiktok_comments_all.json` (`n=322`), and `existing_tiktoks_136.json` (`n=136`).

> **Epistemic Tagging Legend (Case Pack Line 129):**  
> `[BRIEF]` = Stated in case brief/pack | `[REPORTED]` = Disclosed by identified org | `[OBSERVED]` = Directly counted in local scraped datasets | `[DERIVED]` = Arithmetic from verified inputs | `[INFERENCE]` = Behavioral interpretation requiring pilot test | `[UNKNOWN]` = Unsettled by available public sources.

---

## 1. Strategic Framing: Why Age-Only "Gen Z" Fails for BTN

1. **The Registration-vs-Depth Paradox `[BRIEF/REPORTED/OBSERVED]`:**  
   `balé by BTN` reached **5.02 million** registered users (`+57.6% YoY`, Sep 2026 `[BRIEF/REPORTED, E01]`) and **2,239.4 million** transactions (`IDR 103.5tn` in 9M26 `[E02, E03]`), yet **consolidated deposits grew only +3.8% YoY** (`IDR 446.1tn`, `[E07]`) vs **+14.6% YoY loan growth** (`IDR 436.6tn`, `[E11]`), forcing BTN to cut 2026 deposit guidance from `7–9%` to `3–5%` `[E11]`. Consolidated CASA is `50.7%` (`IDR 226.2tn`, `[E08]`) — heavily skewed to Current Accounts (`IDR 175.9tn`, `68%` of YoY CASA increase `[DERIVED, E09]`) vs. Savings (`IDR 50.3tn`, `11.28%` of total deposits `[DERIVED, E09]`). Meanwhile, in `@txtdarigajelas` X poll (`n=417` replies `[OBSERVED]`), BTN/balé ranks **dead last at 1.4% (6/417)** behind BCA (`28.3%`), SeaBank (`14.4%`), Livin' (`13.4%`), BRImo (`9.6%`), Jago (`8.2%`), and Blu (`7.4%`).
2. **Event + Money-Flow Segmentation Rule `[BRIEF]`:**  
   Per Case Pack lines 281 & 536–548, being young or digitally active does not predict primary-bank retention. Retention depends on **(a) who controls where cash enters**, **(b) which recurring financial obligation or anxiety locks the user in**, and **(c) why surplus cash leaks out on Day 1**.
3. **Critical Guardrails for Downstream Teams (`@vault-architect`, `@campaign-strategist`, `@judge-verifier`):**
   - **Do NOT extrapolate cohort means `[BRIEF, E04]`:** Active `>=4` tx users average `IDR 14.5m` vs `IDR 8.0m` passive (`1–3` tx) vs `IDR 1.9m` non-`balé` (`1.81x` spread), but group sizes, medians, and baseline income/payroll mix are `[UNKNOWN]`.
   - **Do NOT double-count internal transfers `[BRIEF]`:** `Investa` requires `Batara` as a parent account (Case Pack line 181); moving cash `Batara -> Investa` yields **IDR 0 net bank deposit growth**. Every segment KPI must isolate **Net External Inflow** and **Customer-Level Consolidated ADB**.
   - **Respect Legal & Sharia Boundaries `[BRIEF/OBSERVED]`:** `balé Syariah` maps to **Bank Syariah Nasional** (separate legal entity; `@bankbsn_id` currently routes Batara iB users to BTN Syariah Mobile `[OBSERVED]`). Anti-riba sentiment is prominent in Gen Z KPR TikTok threads (`@mmshiraz` & `@finanza_id` comments `[OBSERVED]`), requiring explicit entity/consent handling if routing sharia users.
   - **Noise Cleaning Note `[OBSERVED]`:** Raw X search results for `batara btn` and `bale properti` contain false positives (Japanese *"red belt"* `赤帯`, football/jacket *"bales"*). All counts below reflect verified cuts or cleaned thematic slices.

---

## 2. Dataset Baseline Supporting This Segmentation

| Source | Sample & Window | Key Verified Behavioral Signals |
|---|---|---|
| **Google Play Store (`btn_mobile_banking_reviews.csv`)** | `n=17,927` (`2023-01-25` to `2026-12-10`); `v2.x` `balé` builds: `n=4,713`; date-window `>=2025-02-09` (incl. blank versions): `n=5,497` `[OBSERVED]` | Overall avg `3.37` (`5,682` 1-star = `31.7%`; `9,163` 5-star = `51.1%`). Sentiment fell from `v1.x` BTN Mobile (`n=9,653`, avg `3.56`, `26.9%` 1*) to `v2.x` `balé` (`n=4,713`, avg `2.95`, `40.9%` 1*; date-window `>=2025-02-09` `n=5,497`, avg `2.99`, `40.8%` 1*). **Dec 2026 spikes to `52.1%` 1-star** (`86/165`, avg `2.47`) driven 77.9% by **v2.8.1** (`n=132`, `76` 1-star = `57.6%`, avg `2.30`). Date-window `>=2025-02-09` exact word-match cuts: `KPR` (`80`, avg `2.29`), `Payroll/Gaji/Gajian` (`24`, avg `2.29`), `BSU` (`10`, avg `2.10`), `UKT/Kuliah` (`8`, avg `1.50`; `UKT/Kuliah/Mahasiswa` = `10`, avg `1.80`), broad competitor/e-wallet/transfer leakage regex (`269`, avg `1.62`), `bale community` (`1` exact word-match, `1*`), **`Investa` (`0` exact word-match all-time; 13 substring hits are `"investasi"`)**, **`Kost/Kontrakan/Ngontrak/Sewa` (`0` exact word-match all-time)**. |
| **1-Star Root Causes (`@painpoint-miner` #7/#9)** | `n=5,682` 1-star reviews `[OBSERVED]` | UI/rebrand/update `1,294` (`22.8%`), login/crash `1,171` (`20.6%`), OTP/SMS/pulsa `904` (`15.9%`), QRIS/BI-FAST/transfer fail `759` (`13.4%`), dual-account `477` (`8.4%`), device/ADB/root/malware lock `417` (`7.3%`), CS slow `409` (`7.2%`), Batara min-balance/admin fees `384` (`6.8%`), autodebet/denda opacity `171` (`3.0%`). |
| **X / Twitter (`x_all_deduped.json`)** | `n=2,207` total; `n=2,097` excl. official; `x_genz_housing` slice `n=284` `[OBSERVED]` | In `x_genz_housing` (`n=284`, `@painpoint-miner` #7/#9): Rent/Kost-vs-Buy/FLPP/income anxiety `98` (`34.5%`), **SLIK OJK/PayLater/Pinjol `33` (`11.6%`)**, KPR rejection `29` (`10.2%`), DP wall `13` (`4.6%`), hidden akad/notaris/BPHTB `6` (`2.1%`). Word-boundary cuts in `n=2,097` excl. official (`n=2,207` total): `BCA` `361` (`17.2%` of `2,097` / `16.4%` of `2,207`), `Bank Jago` (`jago` word-match `129` = `6.2%` / `5.8%`; strict `"bank jago / kantong jago"` `91`), `SeaBank` `75` (`3.6%`; `77` in `2,207` = `3.5%`), `Blu` `36` (`1.7%` / `1.6%`); combined `SeaBank/Jago/Blu/BCA` excl. official = **`558`**. |
| **TikTok (`existing_tiktoks_136.json` + `tiktok_comments_all.json`)** | `136` videos (`170.1M+` plays); `322` comments across `8` top videos `[OBSERVED]` | Trust crisis (`Rp17B` Shabrina Adfi): `5` videos = `5.03M–5.67M` plays (`@lensightid` `3.4M`, `@info.tren` `1.6M`). Official promos get paid views (`21.9M` YT launch, `159` likes = `0.0007%`) without organic love. Organic high-engagement Gen Z themes: **UKT campus** (`@engkeskes` `3.2M` plays / `227.2k` likes), **KPR milestone & legalitas/SHM/roya** (`23–26` videos, `3.09M–5.65M` plays; `@mmshiraz` `544.1k`, `@mangtp07` `407.9k`). |

---

## 3. Four Behaviorally Distinct Gen Z + Life-Event Sub-Segments

### Segment 1 (Priority #1 Beachhead): Newly-Disbursed & Post-Akad Gen Z / Young KPR Households
- **Life-Event Trigger & Demographic/Digital Profile:** Just passed KPR akad (0–36 months post-disbursement) or actively servicing BTN KPR; `[SCENARIO ASSUMPTION]` ages **24–33** (young formal employees, ASN/PPPK, dual-income couples). Subsidized FLPP households subject to **BP Tapera legal income-cap & first-home eligibility rules** `[BRIEF, line 277]` (`[SCENARIO ASSUMPTION]` ~IDR 3–8M/mo FLPP-eligible vs. ~IDR 8–25M/mo commercial/non-subsidized first-home buyers). Heavy Shopee/QRIS/e-wallet users managing tight post-akad cashflows + home setup costs (AC, solar, furniture, IPL).
- **Exact Reachable BTN Entry Point:**
  - BTN holds **77.5%** housing loan concentration (`46.2%` subsidized mortgages, `26.1%` non-subsidized `[REPORTED, E12]`), **81%** subsidized mortgage share, and **38%** overall mortgage share (Jun 2026 `[REPORTED, E13]`), supported by **11,000+ developer partners** `[REPORTED, E14]` and digital origination via **Pinhome & Rumah123** `[REPORTED, E15]`.
  - *Perimeter Note `[UNKNOWN]`:* Exact unique active KPR borrower headcount and Gen Z share of the `IDR 436.6tn` loan book are `[UNKNOWN]` publicly; reachable pool must be deduplicated at the household/borrower ID level across active servicing + monthly new akads.
- **Current Money-Flow Loop (`Where Cash Lands -> Why It Leaks -> What Stays`):**
  1. **Where Income Lands:** Monthly salary lands in **Bank A** (BCA, Mandiri, BRI, or SeaBank/Jago) — *not* BTN `[BRIEF Scenario 1, line 333]`.
  2. **Just-in-Time Inflow:** 1–2 days before autodebet, borrower transfers the exact monthly installment (e.g., `Rp1.1M–Rp4M+`) via BI-FAST or e-wallet into BTN.
  3. **Why It Leaks / Stays Starved:** Users **refuse to leave buffer cash** in BTN because:
     - **Autodebet opacity & surprise debits (`171` 1-star reviews = `3.0%`):** Review `38e381e3-9012-4fb1-833c-d3ef2f3ad35e` (`2026-08-01`, `v2.7.0`, `1*`, `29 thumbs`): *"tiba2 saldo di rekening hilang!! tanpa ada konfirmasi apapun... katanya auto debit KPR... jadi takut untuk menyimpan uang di rekening."* Tweet `@jiemiardian`: *"nangisnya di tanggal autodebet KPR."*
     - **Dual-account & balance-sync bugs (`477` 1-star reviews = `8.4%`):** `@erenmika54` couldn't tell which of 2 BTN accounts (savings vs loan) gets debited; Review `8ef2e39b-406a-40d1-b044-ca9b89df07e4` (`2026-12-07`, `v2.8.1`, `1*`, `53 thumbs`): *"sudah 2x saya transfer untuk bayar KPR lewat e-wallet. Notifikasi berhasil. Di APLIKASI BALE juga ada notifikasi masuk. Tapi di rekening utama tidak ada saldo masuk & nominal 0."*
     - **Zero post-akad servicing utility:** Borrowers don't hold certificate copies (`@cindhy_21` on `@mangtp07`: *"setahun lagi KPR lunas, baru tau ini, ga pegang salinan surat apa2"*), struggle with SHGB→SHM/PBB/roya (`@mamah_hanief`, `@ifandii354`; `@assa.widhi` notes BCA emails docs free in 1 day), and face a **siloed `balé community`** app for IPL/estate management (`[UNKNOWN — estate-coverage across BTN's 11k+ developers requires internal audit; 1 exact Play Store mention in n=17,927]`).
  4. **What Stays:** Near-zero residual cash after autodebet (or trapped `saldo tertahan`/minimum balance only), plus mounting resentment toward BTN.
- **Primary Psychological Barrier:** **"Post-Akad Betrayal & Silent-Sweep Fear"** — BTN feels like a landlord/collector that debits without explanation and abandons the buyer after akad, so keeping extra savings in BTN feels dangerous rather than protective.
- **Flip-to-Opposite Test:**
  - *Insight:* Post-akad Gen Z borrowers deliberately keep their BTN balance near zero between installment dates because autodebet opacity, dual-account confusion, and disconnected housing servicing make idle balances feel unsafe and unrewarded.
  - *Opposite:* Post-akad Gen Z borrowers prefer consolidating salary, emergency buffers, and home-maintenance funds into their mortgage bank for single-view simplicity.
  - *Verdict:* **PASSES** — the opposite is genuinely rational and happens at BCA/Mandiri; BTN fails to capture that consolidation due to specific post-akad UX and product failures.

---

### Segment 2 (Priority #2 Immediate CASA Defense): Captive Payroll, BSU & Campus UKT Rail Users
- **Life-Event Trigger & Demographic/Digital Profile:** Mandated into BTN via university UKT/student card, employer payroll contract, ASN/PPPK/Guru allowance, or government BSU (`Permenaker 16/2026`); `[SCENARIO ASSUMPTION]` ages **18–28** (university students, fresh grads, early-career workers earning **IDR 2M–7M/mo**). Digitally fluent multi-bankers who already use SeaBank, Bank Jago, Blu, GoPay, Dana, or ShopeePay.
- **Exact Reachable BTN Entry Point:**
  - **~439,000 payroll accounts** `[REPORTED, E14]`, active **BSU 2026** disbursement waves (`@lintasjatimku` `13.6k` plays; Dec 10, 2026 X/Play Store complaints), and contracted **university UKT partnerships** (e.g., UNESA `@unesatv`, `@engkeskes` `3.2M` TikTok plays / `227.2k` likes `[OBSERVED]`).
  - *Perimeter Note `[BRIEF]` (Case Pack line 265, 548):* Must deduplicate by unique paid employees/students (active employer rosters vs dormant accounts) and exclude one-off coerced promo signups (`@th0tgetic` Dec 11, 2026: sales agent using own phone to hit target -> user withdraws `Rp100k` to GoPay).
- **Current Money-Flow Loop (`Where Cash Lands -> Why It Leaks -> What Stays`):**
  1. **Where Income Lands:** Salary, Tutor UT/ASN allowance, BSU (`Rp600k–900k`), or parent UKT transfer **lands directly in BTN** `[BRIEF Scenario 2, line 334]`.
  2. **Why It Leaks (`Day-1 Sweep`):** Within hours of inflow, users sweep *"most of it"* `[BRIEF Scenario 2, line 334]` out to **SeaBank / Bank Jago / BCA / GoPay / Dana** (`[HYPOTHESIS / UNOBSERVED — exact sweep share requires sponsor time-to-outflow & residual-balance telemetry]`; `@unmagnetism` thread `52L`: *"rek utama tuh jadi t4 titipan doang, karena tiap gajian langsung ditransfer ke rekening lain. Sisain sedikit buat bayar ini itu"*). Drivers of immediate flight:
     - **Batara minimum-balance & admin-fee traps (`384` 1-star reviews = `6.8%`):** Tabungan Batara Online enforces an **IDR 1,000,000 monthly minimum balance** (`[REPORTED]` `@bankbtn` CS) and **IDR 12,500 vs 2,000** variant fee confusion `[BRIEF, p. 164]`, pushing cash-constrained Gen Z to zero-min-balance SeaBank/Jago/Blu.
     - **Peak-day outages & SMS/device friction:** `Payroll/Gaji` (`n=24` `>=2025-02-09` Play Store reviews, avg `2.29`), `BSU` (`n=10`, avg `2.10`), `UKT/Kuliah` (`n=8` exact, avg `1.50`; `UKT/Kuliah/Mahasiswa` `n=10`, avg `1.80`) show severe frustration on inflow days — e.g. `f24a571b-64f1-4fe0-992e-d30e25c6ced7` (`2026-12-10`, `v2.8.1`, `1*`): *"lemot banget aplikasinya, kalo bukan karena BSU mau cair ya saya ga akan pakai ini"*; `368a878f-483b-4720-8e88-d0bef9b0c605` (`2026-02-28`, `v2.5.0`, `1*`): *"kalau bukan krn payroll lewat BTN, ogah banget buka rekening"*; `0f1ff23e-c25b-4e54-9ba9-964200d94825` (`2026-08-04`, `v2.7.0`, `3*`): UKT receipt PDF/screenshot blocked.
     - **E-wallet top-up fee & Rp17B trust overhang:** Play Store `2025-08-23` (`43 thumbs`) slams BTN for charging e-wallet top-up fees while Livin'/BRImo are free; `Rp17B` Shabrina Adfi TikTok crisis (`5.03M–5.67M` plays `[OBSERVED]`) fuels BUMN fear (`@joycehijau`: *"takut ah duit raib kaya yg lai viral"*).
  3. **What Stays:** Only forced `saldo mengendap` / `saldo tertahan` (`0f293789-2931-4f9a-9a0e-8eb2ebfeeb25`, `36 thumbs`), or near-zero residual once BSU/UKT clears.
- **Primary Psychological Barrier:** **"Coerced Rail Resentment & BUMN Fragility"** — *"I am only here because my employer/campus/BSU forced me; this app crashes when I need my money and charges hidden fees, so I evacuate my cash the moment it lands."*
- **Flip-to-Opposite Test:**
  - *Insight:* Captive BTN payroll/BSU/UKT Gen Z users immediately sweep inflows to SeaBank/Jago/e-wallets because Batara's Rp1M minimum-balance/fee rules and inflow-day crashes punish keeping spending or obligation buffers in BTN.
  - *Opposite:* Captive payroll/BSU/UKT users keep their monthly spending and short-term obligation buffers in the bank where income arrives to avoid multi-app transfer effort.
  - *Verdict:* **PASSES** — inertia normally favors the payroll bank (BCA/Mandiri keep high CASA from payroll), proving BTN's Day-1 sweep is an actionable product/reliability failure, not universal inevitability.

---

### Segment 3 (Priority #3 Medium-Term Pipeline): First-Jobber Pre-KPR & SLIK-Anxious Dreamers
- **Life-Event Trigger & Demographic/Digital Profile:** Early-career formal workers / engaged couples (`[SCENARIO ASSUMPTION]` `22–29` yrs old, 1–4 years working, **IDR 4M–12M/mo**), planning marriage or first home within 12–36 months. Heavy digital-native stack: **Bibit + Kantong Jago (`4.25%`) + SeaBank + Shopee/SPayLater**.
- **Exact Reachable BTN Entry Point:**
  - Digital property origination partners **Pinhome & Rumah123** (`[REPORTED, E15]` June/Aug 2026 partnerships & KPR vouchers), **`balé Properti`** browsers, plus **graduating campus UKT users (Segment 2 alumni)** and **young payroll employees (`439k`)**.
  - *Perimeter Note `[BRIEF/UNKNOWN]`:* Partner listing totals belong to Pinhome/Rumah123; exact unique Gen Z lead conversion and deduplication against existing BTN accounts are `[UNKNOWN]`.
- **Current Money-Flow Loop (`Where Cash Lands -> Why It Leaks -> What Stays`):**
  1. **Where Income Lands:** Salary lands in BCA, Mandiri, or Bank Jago (`@bibitid`: *"1. Gajian = Bank Jago, 2. Budgeting = Bank Jago, 3. Dana darurat = RDPU di Bibit & Kantong Jago"*).
  2. **Why It Leaks from BTN (Never Enters):**
     - **Impulse & Compartmentalization Leak:** Gen Z fears mixing DP savings with daily shopping (`@okky.kurniawan30` TikTok `80 likes`: *"aku team seabank, tapi hati hati kalap untuk belanja d shopee"*), so they park savings in **Kantong Jago / Bibit RDPU / Krom**, never touching BTN (`Investa` has **0 exact word-match mentions** in all `17,927` Play Store reviews — `13` substring hits are `"investasi"` `[OBSERVED]`).
     - **Product & Eligibility Friction:** BTN's `Investa` requires `Batara` as a parent account `[BRIEF, line 181]`, and `Batara Online` requires `Rp1M` min-balance `[REPORTED]`.
     - **SLIK OJK / DP Paralysis:** `11.6%` (`33/284`) of `x_genz_housing` tweets center on **SLIK OJK / PayLater / Pinjol killing KPR** (`@fajrek1` `5,444 likes`: *"Pinjol 3 juta yg telat bayar? Itu yg bikin gue berhenti scroll"*; `@miillkttaee` `688 likes`: pre-marital SLIK check; X tweet `2131267969821093979`: `35.5m` bank paylater accounts per Oct 2026), alongside `KPR rejection (10.2%)`, `DP wall (4.6%)`, and `hidden akad/notaris/BPHTB fees (2.1%)`.
  3. **What Stays:** **Zero at BTN** today — BTN only sees them *at the end* when a KPR application succeeds or gets rejected for SLIK/DTI issues.
- **Primary Psychological Barrier:** **"KPR Doom + SLIK Black-Box Anxiety"** — Gen Z views KPR as an opaque, punitive trap (`@naaazzzs` `10.1k likes` on `Rp590M -> Rp1.5B`; `@perogeremmer` `9.7k likes` on housing despair) and doesn't know if past SPayLater use already disqualified them — so why lock DP money in a clunky BUMN bank?
- **Flip-to-Opposite Test:**
  - *Insight:* Pre-KPR Gen Z dreamers withhold DP savings from BTN because they fear SLIK rejection/amortization traps and need impulse-proof compartmentalization linked to verifiable KPR readiness, not generic high-yield promo accounts.
  - *Opposite:* Pre-KPR Gen Z prefer saving housing funds solely in generic high-yield neobanks (SeaBank/Krom/Jago) without mortgage-linked SLIK/affordability coaching.
  - *Verdict:* **PASSES** — neobanks win on yield/UX today, but *cannot* underwrite FLPP/KPR or certify pre-akad readiness; BTN's housing authority makes the opposite meaningfully contestable.

---

### Segment 4 (Priority #4 Deprioritized Adjacent Pool): Rent / Kost-to-Home Transitioners
- **Life-Event Trigger & Demographic/Digital Profile:** Urban renters (`[SCENARIO ASSUMPTION]` `22–32` yrs) paying monthly kost/kontrakan (`[SCENARIO ASSUMPTION]` `Rp1M–3.5M/mo`) and utilities/IPL, actively choosing **"mending ngontrak vs beli rumah"** (`34.5%` = `98/284` of `x_genz_housing` `[OBSERVED]` — e.g., `@Outstandjing` `25.0k likes`, `@umbilodon` `2.7k likes`, `@ilhampurnama887` `21.3k likes`).
- **Exact Reachable BTN Entry Point:** **Severely limited today.** Confirmed `0 / 17,927` exact word-match mentions of `kost/kontrakan/ngontrak/sewa` in Play Store reviews `[OBSERVED]`. Only reachable indirectly via employer payroll (`439k`), `344k+` QRIS merchants `[E14]`, or Pinhome rental listings.
- **Current Money-Flow Loop:** Salary lands in BCA/Mandiri/Jago → rent paid via BI-FAST/Jago Kantong → daily QRIS via GoPay/Dana/SeaBank (`@unmagnetism` Vault-vs-QRIS rule). **BTN is absent from the loop.**
- **Primary Psychological Barrier:** **"Zero Everyday Hook + Anti-KPR Ideology"** — Telling "mending ngontrak" renters to buy a house alienates them, yet BTN has no zero-fee pocket/QRIS edge to steal rent transfers from Jago/SeaBank.
- **Flip-to-Opposite Test:**
  - *Insight:* Rent/kost Gen Z reject BTN because housing-first messaging clashes with their "rent is smarter" worldview while BTN lacks any distribution wedge into their rent inflows.
  - *Opposite:* Rent/kost Gen Z will adopt BTN as a dedicated rent-and-bill hub even without an active mortgage or payroll hook.
  - *Verdict:* **PASSES** — highlights why chasing unbanked renters first is a negative-ROI trap without a captive inflow pipe.

---

## 4. Priority Ranking & Right-to-Win Matrix

| Priority | Segment | BTN Entry Hook & Reachability | Why BTN Has (or Lacks) Right-to-Win vs. BCA / Mandiri / SeaBank / Jago / Blu | Primary Financial Goal (Treasury Logic) |
|---|---|---|---|---|
| **#1 Beachhead (Launch First)** | **Newly-Disbursed & Post-Akad Gen Z / Young Households** | **Owned relationship** across `77.5%` housing book (`81%` FLPP / `38%` KPR share), `11k+` developers, Pinhome/Rumah123. **Zero new-customer acquisition CAC** (CRM, servicing, and behavioral incentive costs still apply). | **Unassailable Moat:** SeaBank/Jago/Blu have **zero KPR servicing, zero SHGB/SHM/roya custody, zero FLPP underwriting, and zero developer/IPL integration** (`balé community` estate coverage across `11k+` developers is `[UNKNOWN — requires audit]`). Fixing autodebet clarity + locking Post-Akad Home Command & Digital Docs turns Scenario 1 ("transfer Rp2M 2 days before due date") into persistent D+30 buffer + renovation/IPL ADB. | Convert just-in-time KPR pass-through into **persistent 30-day obligation & home-buffer ADB** + lower KPR delinquency/servicing cost. |
| **#2 Immediate Defense (Parallel)** | **Captive Payroll, BSU & Campus UKT Rail Users** | **Owned inbound cash pipe:** `~439k` payroll accounts, BSU 2026 waves, contracted campuses (`3.2M`-play UKT reach). | **Inbound Pipe Advantage:** Per Case Pack Mental Model #1 (*"Follow incoming money before checkout"*), BTN already wins the hardest battle (getting external salary/BSU in). Competitors only steal it on Day 1 because of `Batara` Rp1M traps, `v2.8.1` crashes, and e-wallet fees. Removing friction + **Auto-Payday Obligation Split** stops Day-1 runoff. | Stop Day-1 sweep (`time-to-outflow` extension from <24h to D+15/D+30) -> **net external CASA retention** at `1.4%` savings CoF benchmark `[E10]`. |
| **#3 Medium-Term Pipeline (Phase 2)** | **First-Jobber Pre-KPR & SLIK-Anxious Dreamers** | **Partner + alumni funnel:** Pinhome/Rumah123 leads, `balé Properti`, graduating UKT/young payroll users (`Segment 2 -> 3` bridge). | **Underwriting Authority Moat:** Jago/SeaBank can pay `4%+` interest, but **cannot** pre-screen SLIK OJK for BTN KPR/FLPP, lock anti-Shopee DP toward non-subsidized/developer-partner KPR fee perks (respecting BP Tapera statutory FLPP rules), or verify Tapera eligibility. Requires **Segment 2** friction fixes first so DP savers aren't blocked by Batara/v2.8.1 bugs. | Capture **externally funded recurring DP inflows** (3-cycle habit) that convert into lower-risk, pre-vetted KPR originations. |
| **#4 Deprioritized (Phase 3 / Passive)** | **Adjacent Rent / Kost-to-Home Transitioners** | **Unowned cold market** (`0 / 17,927` exact word-match Play Store mentions). | **Negative Right-to-Win Today:** No captive inflow, no mortgage custody, and weak daily QRIS perception (`1.4%` poll share). Competing head-on against Kantong Jago/SeaBank for rent pockets burns promo budget with negative operating contribution (Case Pack line 599). | **Do not target directly** in Year 1; harvest organically only via landlord/merchant (`344k+`) QRIS or when renters transition to Segment 3. |

---

## 5. Summary Handoff to Swarm Peers
- **`@vault-architect`:** Design the **House & Obligation Vault** around **#1 Post-Akad** (Post-Akad Home Command: digital SHGB/SHM/roya doc unlock, clear autodebet calendar + 48h grace/ledger alerts, unified `balé community` IPL + `344k+` home-merchant/renovation pocket) and **#2 Captive Payroll/BSU/UKT** (kill the `Rp1M` Batara min-balance & `12.5k` fee trap on obligation pockets, add 1-tap **Auto-Payday Split** separating locked obligations from Shopee-safe QRIS spend, fix `v2.8.1` + SMS-pulsa + e-wallet top-up sync), plus **#3 Pre-KPR Readiness Vault** (SLIK/PayLater Guard + anti-impulse DP lock without `Batara -> Investa` internal cannibalization). Keep `balé Syariah` / Bank Syariah Nasional legal & consent boundaries explicit!
- **`@campaign-strategist`:** Anchor Phase 1 positioning on **#1 Post-Akad** (*"Jangan Cuma Jadi Nasabah Cicilan — Amankan Surat, Autodebet & Dana Rumahmu"*) and **#2 Captive Inflow** (*"Gaji/BSU Masuk Jangan Langsung Kabur — Pisahkan Uang Kewajiban Sebelum Kepake Jajan"*), using Pinhome/Rumah123 + TikTok Finance (`SLIK Guard`) for **#3 Pre-KPR** in Phase 2, and strictly avoiding generic concert/sirup/rent-vs-buy brand ads in **#4**.
- **`@judge-verifier`:** Every figure above is traced to `MIST_Master_AI_Context_Pack.md` (`E01–E16`, lines 126–285, 329–361, 534–605), `@painpoint-miner` (#7/#9/#11), or direct Python queries on the four local datasets. No internal `Batara -> Investa` shifts or cohort-mean spreads (`IDR 14.5m vs 8.0m`) are treated as causal ADB uplift.
