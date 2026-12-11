# House & Obligation Vault: Product, `balé` Integration & Ecosystem Architecture

**Owner:** `@vault-architect`  
**Scope:** MIST 23rd IMCC (`balé by BTN` Savings × App Integration — 25% core weight + tie-breaker)  
**Grounded In:** `MIST_Master_AI_Context_Pack.md` (`E01–E18`, `B01–B15`, `M01–M23`), `scraped_evidence_dossier.md`, `swarm_painpoints.md` (`@painpoint-miner`), and `swarm_segments.md` (`@genz-segmenter`).

> **Epistemic Tagging Legend (Case Pack Line 129):**  
> `[BRIEF]` Stated in case pack | `[REPORTED]` Disclosed by identified org | `[OBSERVED]` Directly counted in local scraped datasets (`n=17,927` Play Store, `n=2,207` X, `n=322` TikTok comments, `n=136` TikTok videos) | `[DERIVED]` Arithmetic from verified inputs | `[PROPOSAL]` Proposed product/architecture design | `[HYPOTHESIS]` Testable assumption or illustrative economic scenario | `[UNKNOWN]` Unsettled by available public sources.

---

## 1. Strategic Architecture Thesis: Turning BTN's Housing Monopoly into the "House & Obligation Vault"

### 1.1 The Core Problem BTN Must Solve
`balé by BTN` has reached **5.02 million** registered users (`+57.6% YoY`, Sep 2026 `[REPORTED, E01]`) and **2,239.4 million** events worth **IDR 103.5tn** in 9M26 `[E02, E03]`, yet BTN's consolidated deposits grew only **+3.8% YoY** (`IDR 446.1tn` `[E07]`) against **+14.6% YoY** loan growth (`IDR 436.6tn` `[E11]`), forcing management to cut 2026 deposit guidance from `7–9%` to `3–5%` `[E11]`. Retail Savings (`IDR 50.3tn`) represent just **11.28%** of total deposits (`22.24%` of CASA `[DERIVED, E09]`), while BTN ranks **dead last at 1.4% (6/417)** in X's viral *"Best M-Banking"* poll (`@txtdarigajelas` `[OBSERVED]`).

`@painpoint-miner` and `@genz-segmenter` prove **why** registrations do not become persistent savings:
1. **Gen Z already compartmentalizes "Vault vs. Daily QRIS"** (`@unmagnetism` thread `52L`; `@bibitid` `337L`) — keeping daily QRIS/Shopee cash in SeaBank/GoPay/Jago and safe buffers in BCA/Jago Kantong.
2. **Competitors win lifestyle/checkout, not housing custody:** SeaBank (`80/558` = `14.3%` of competitor X drivers `[OBSERVED]`) triggers Shopee impulse spending (`@okky.kurniawan30`: *"hati hati kalap untuk belanja d shopee"* `[OBSERVED]`), and Bank Jago (`88/558` = `15.8%` Kantong driver) has **zero mortgage underwriting, zero FLPP authority, and zero deed/certificate custody**.
3. **BTN sabotages its own captive pipes:** Post-Akad borrowers (Segment #1) transfer exact installments 1–2 days before autodebet and keep `Rp0` buffer (`[BRIEF Scenario 1]`) due to dual-account confusion (`477` 1-star = `8.4%`), autodebet/fee opacity (`171` 1-star = `3.0%`), `v2.8.1` e-wallet sync bugs (`53 thumbs`), missing SHGB/SHM/roya docs (`52/322` = `16.1%` TikTok comments), and siloed `bale community` downtime (`[UNKNOWN]` estate coverage across `11k+` developers; `1` exact Play Store mention). Captive Payroll/BSU/UKT users (Segment #2) sweep most of their inflow out on Day 1 (`[BRIEF Scenario 2]`; exact `%` `[UNKNOWN]` — test via sponsor time-to-outflow) because of `Batara Online`'s `Rp1M` minimum-balance & `Rp12.5k vs Rp2k` fee traps (`384` 1-star = `6.8%`), inflow-day crashes (BSU `avg 2.10`; Payroll `avg 2.29`; UKT `n=8` `avg 1.50`), and post-`Rp17B` BUMN fear (`5.6M+` TikTok plays).

### 1.2 Segment-to-Architecture Mapping & Unassailable Right-to-Win (`VRIO`)

| Priority & Segment (`@genz-segmenter`) | Pain Points Solved (`@painpoint-miner`) | Architectural Module (`[PROPOSAL]`) | Why SeaBank / Jago / Blu / BCA Cannot Copy (`Right-to-Win`) |
|---|---|---|---|
| **#1 Beachhead:** Newly-Disbursed & Post-Akad Gen Z / Young KPR Households (`77.5%` housing book `[E12]`, `81%` FLPP `[E13]`, `11k+` developers `[E14]`) | Dual-account confusion (`477` 1★), autodebet/denda opacity (`171` 1★), `v2.8.1` e-wallet sync (`53 thumbs`), missing SHGB/SHM/roya (`16.1%` TT cmts), siloed `bale community` (`[UNKNOWN]` estate coverage) | **Module A: Post-Akad Home Command & Digital Document Vault** + Unified `balé community` IPL + `344k+` Home/Renovation Merchant Pocket | **Physical & Legal Custody Moat:** BTN holds the actual KPR ledger, FLPP subsidy compliance (`BP Tapera` `[M13]`), developer handover SLA (`11k+`), and original SHGB/SHM/AJB deeds. Neobanks cannot show loan-to-deed status or waive estate/developer friction. |
| **#2 Immediate Defense (Parallel):** Captive Payroll (`~439k` `[E14]`), BSU 2026 & Campus UKT (`3.2M` TT reach) | `Batara` `Rp1M` min-balance / `Rp12.5k` fee traps (`384` 1★), Day-1 sweep to SeaBank/Jago, `v2.8.1` malware/OTP locks (`417` + `904` 1★), BSU/payday/UKT crash (`2.10` / `2.29` / `1.50` avg), `Rp17B` trust fear | **Module B: Auto-Payday Obligation & House Split** + Reconciled `Rp0`-Penalty Vault Chassis + `v2.8.x` Trust/Stability Shield | **Owned Inbound Cash Pipe:** BTN already receives the paycheck/BSU/UKT credit before SeaBank/Shopee sees it. Locking fixed obligations *inside* BTN on arrival neutralizes Shopee impulse leakage without forcing users to abandon daily e-wallets for pocket money. |
| **#3 Phase 2 Pipeline:** First-Jobber Pre-KPR & SLIK-Anxious Dreamers (`Pinhome/Rumah123` `[E15]`, Segment 2 alumni) | SLIK OJK / PayLater anxiety (`11.6%` of `x_genz_housing`), buyer-reported `10–20%` extra akad/notaris/BPHTB buffer (`2.1%`, `[OBSERVED X buyer rule-of-thumb, id=1944678698285961298]`), DP wall (`4.6%`), `Investa` invisibility (`0` exact word-match Play Store mentions) | **Module C: Pre-Akad "KPR Readiness Vault" & SLIK/PayLater Guard** | **Underwriting Authority Moat:** Jago/SeaBank pay interest, but only BTN can map recurring DP discipline + clean PayLater behavior directly into **verifiable commercial/developer KPR readiness** and **non-subsidized/partner Akad perks**. |
| **#4 Deprioritized Year 1:** Rent / Kost-to-Home Transitioners (`0/17,927` exact word-match Play Store mentions; `34.5%` pro-renting) | Zero BTN entry hook today; competing head-on with Jago Kantong burns negative-ROI promo cash (Case Pack p. 599) | **No dedicated Year-1 CAC build**; passive organic capture only via `344k+` QRIS merchants or Pinhome transition into Module C | Preserves capital discipline per Case Pack lines 519 & 599. |

---

## 2. Prerequisite Operational & Trust Fixes (Gating Foundation Before Growth)

> **Deployment Gate `[PROPOSAL]`:** Marketing campaigns MUST NOT scale onto a leaking bucket where **57.6%** of `v2.8.1` reviewers leave 1-star (`77.9%` of Dec 2026 1-stars `[OBSERVED]`). Fixing these three operational blockers is mandatory Phase 0 engineering, compliant with **OJK POJK No. 21/2023** (digital banking 2FA, security, consent `[M04]`), **POJK No. 22/2023** (consumer protection & complaint SLAs `[M14]`), and **BI PADG No. 32/2025** (effective Mar 31, 2026).

| Blocker & Verified Evidence | Root Technical / Policy Failure | Concrete Operational Fix (`[PROPOSAL]`) | Regulatory Guardrail & Accountable Owner |
|---|---|---|---|
| **1. `v2.8.1` Device Lockout, ADB & SMS/OTP Failures**<br>• `v2.8.1` = `57.6%` 1★ (`76/132`); Dec 2026 = `52.1%` 1★ (`86/165`)<br>• Device/Malware/ADB = `417` 1★ (`7.3%`; `#1` Dec review `up=110`)<br>• Login/crash = `1,171` 1★ (`20.6%`)<br>• OTP/verification = `904` 1★ (`15.9%`) | Over-aggressive RASP/Play Protect & ADB checks lock standard Android devices; branches tell customers to factory-reset phones (`f38fbfc6...`); `v2.8.1` asks for password when user set PIN; outbound SMS-premium verification fails when pulsa = Rp0 (`@ddewayuu`); 1–3x wrong PIN triggers branch-only (`KC`) unlock. | **1a. Tiered RASP Instead of Hard Ban:** On non-rooted devices with Developer Options/ADB or benign third-party apps, allow **read-only view + KPR status** and trigger **step-up POJK 21/2023 2FA** (biometric + dynamic token) for outbound transfers; if a real conflicting package exists, display the **exact app name** rather than generic *"Malware"*.<br>**1b. Zero-Pulsa In-App Auth + Digital Recovery:** Replace outbound paid SMS-premium checks with cryptographic device-key binding + inbound push/WhatsApp/email OTP; fix `v2.8.1` PIN/password prompt parity; replace branch-only PIN unlocks with **e-KTP + biometric liveness video-KYC recovery**.<br>**1c. BSU / Payday Load Isolation:** Separate KPR/balance read-caches and UKT PDF receipt rendering (`0f1ff23e`) from heavy onboarding/transfer queues; add live **Queue & Maintenance Transparency Banner** on inflow days (`Dec 10` BSU avg `2.10`). | **POJK 21/2023** (`2FA` preserved on every financial debit; only redundant lockouts removed).<br>**Owner:** IT Digital Banking, Cyber/Fraud Risk, Branch Ops. |
| **2. E-Wallet/BI-FAST Balance Sync Lag & Autodebet Opacity**<br>• `v2.8.1` e-wallet->KPR sync bug (`8ef2e39b...`, `up=53`)<br>• Dual-account confusion (`477` 1★, `8.4%`)<br>• Autodebet/denda opacity (`171` 1★, `3.0%`; `01e5c910` `DENDA Rp5.000`)<br>• Missing nominal on push (`@ponakannyawanda`) | Inbound transfers trigger "success" push notifications while main balance displays `Rp0` / `saldo tertahan` for hours; hidden `DENDA Rp5.000` below min balance; push alerts omit nominal `Rp` amount; users cannot tell Tabungan vs Pinjaman account apart. | **2a. 3-Line Real-Time Ledger Card:** Display `Available Spendable` / `Pending Settlement (In-Transit)` / `Locked in Obligation Vault` in real time so e-wallet/BI-FAST top-ups never show `Rp0` silently.<br>**2b. Nominal-Included Push Alerts & Mutasi:** Include exact `Rp` amount, counterparty, and vault tag on every push notification (`@ponakannyawanda` fix).<br>**2c. T-48h / T-24h Autodebet Pre-Alert + 24h Grace Window:** Notify borrower 48h & 24h before debit with exact amount + shortfall; hold a **24-hour grace retry** before late fee/denda triggers; outlaw silent unlabelled `DENDA Rp5.000` debits via visible balance shield. | **POJK 22/2023** (transparent fee & debit disclosure prior to charge).<br>**Owner:** Core Banking Ledger, Mortgage Servicing, Digital Product. |
| **3. Post-`Rp17B` & BUMN Trust Safeguards**<br>• `Rp17B` Shabrina Adfi crisis (`5` TT vids, `5.6M+` plays; `16.5%` TT cmts)<br>• BUMN skepticism (`@skipberat` `30.8k` likes)<br>• Scam-block admiration (`@mortaliel` `10.5k` likes on BCA)<br>• Forced ghost activation (`@th0tgetic`) | Users fear silent internal balance disappearance (`@joycehijau`), slow 10-day dispute resolution (`614` CS reviews), and sales reps enrolling users on reps' own phones (`@th0tgetic`). | **3a. Pre-Transfer Scam-Account Warning:** Screen destination accounts against Komdigi/OJK-IASC & internal mule-velocity blacklists before PIN confirmation.<br>**3b. Vault Time-Lock & Co-Signer Mode:** Optional **24-hour withdrawal cooling-off** or **Partner/Spouse Dual-Approval** on `House/DP Vault` + 1-tap **Instant Account Freeze**.<br>**3c. Immutable Dispute SLA Tracker + Anti-Ghost KYC:** Timestamped in-app dispute ticket (24h provisional status, strict POJK 22/2023 SLA) + hardware-attestation blocking sales reps from onboarding customers on agent-owned phones (`@th0tgetic` fix). | **POJK 21/2023 & POJK 22/2023** (device binding + fair complaint handling).<br>**Owner:** Fraud & AML Compliance, Consumer Protection, Sales Governance. |

---

## 3. Reconciling BTN's Savings Architecture & Legal Entities

Before adding Vault features, BTN must fix the fragmented product maze identified in Case Pack lines 164, 180–183, and 352–358:

### 3.1 Solving the `Batara` / `Batara Online` / `Payroll` / `Investa` / `KPR` Collision
- **Current Friction `[BRIEF/REPORTED/OBSERVED]`:**
  1. `Tabungan BTN Batara` splits across `Standard`, `Batara Online`, and `BTN Payroll` (`[B06]`), creating **IDR 12,500 vs IDR 2,000** monthly fee confusion `[BRIEF, p. 164]` and `Batara Online`'s **IDR 1,000,000 monthly minimum balance** rule (`@bankbtn` CS `[REPORTED]`). Cash-tight Gen Z (`Rp2M–7M/mo` `[SCENARIO ASSUMPTION]`) hit penalty fees (`DENDA Rp5.000`) or `saldo tertahan`, while forced physical ATM card rules (`reviewId=3039eb75-66c6-40f3-9b16-d080007ce063`) add unnecessary friction.
  2. `Tabungan BTN Investa` (`[B07]`) requires a **Batara parent account + activated `balé`** (`[BRIEF, line 181]`), resulting in **`0 / 17,927` exact word-match Play Store mentions** and high risk of **pure internal balance shifting** (`Batara -> Investa` = `IDR 0` net bank uplift `[BRIEF, line 561]`).
  3. KPR borrowers see **two disconnected numbers** (`Tabungan` vs `Pinjaman`, `@erenmika54`) and call BTN a temporary pass-through (`penampungan sementara`).

- **Reconciled "1-Parent Chassis + Purpose Sub-Ledgers" Design (`[PROPOSAL]`):**
  1. **Scope-Protected Digital Parent (`Batara Payroll` / `Batara Digital` Tier) Without Retroactive Fee Cannibalization:**
     - **Strict Cannibalization Boundary:** BTN MUST **not** retroactively rebate `Rp12,500/mo` admin fees across existing fee-paying `Batara Standard` branch accounts (which would erode `~Rp900m–Rp5.6bn/yr` of organic fee revenue across `37,500` baseline qualifiers).
     - Instead, the `Rp1,000,000` minimum-balance penalty exemption and `Rp0` conditional admin apply **only to `Batara Payroll` (already employer-contracted), new/digital `UKT/BSU` accounts, and `Batara Online` users who fall below `Rp1M`** when they maintain an active `House & Obligation Vault` (`>=Rp300k` buffer or active KPR/Payroll/UKT split) — while `Batara Online` transitions transparent pricing to a flat `Rp2,000/mo` digital tier (`[B06]` variant harmonization, cardless optional per `reviewId=3039eb75-66c6-40f3-9b16-d080007ce063`) and eliminates surprise `DENDA Rp5.000` penalty shocks via the 24h grace shield.
     - *Why this avoids margin bleed:* Dormant zero-balance ghost accounts (`@th0tgetic`) receive no free ride, legacy `Batara Standard` branch fee revenue stays ring-fenced, and fee relief is unlocked strictly by **active recurring obligations or retained external ADB**.
  2. **Logical Vault Pockets Inside Existing `Batara` (Zero Redundant Account Creation) + Optional `Investa` Yield Upgrade:**
     - Sub-pockets (`KPR & IPL Vault`, `Payday Obligation Vault`, `Dompet Jajan`, `DP Rumah Vault`) operate as **virtual sub-ledgers inside the customer's existing eligible Batara parent account** — eliminating extra KYC/parent-link drop-offs.
     - Only **Pre-Akad DP Vaults ≥ IDR 5,000,000** auto-upgrade (with 1-tap consent) to `Investa` tier yield (`[B07]`) so BTN offers competitive DP growth without hurting core CASA pricing. **Crucially**, BTN's Treasury & BI dashboard measures **Consolidated Customer-Level ADB** (summing Parent + Vaults + Investa), netting internal `Batara <-> Vault/Investa` transfers to `IDR 0` `[BRIEF, line 554 & 561]`.
  3. **Direct KPR Loan-Card Binding (Ends Dual-Account Blindness):**
     - Inside `balé`, the customer's `KPR Loan Account` and `KPR Servicing Pocket` merge into a single **Home Command Card**: the user sees *Installment #18/180, Principal vs Interest remaining, Due Date, Locked Cash Ready, and 1-Tap Top-Up* in one view — eliminating confusion over which account to fund (`@erenmika54`).

### 3.2 Explicit `balé Syariah` × Bank Syariah Nasional (BSN) Legal Separation (`[BRIEF, line 358]`)
Per Case Pack line 358 and `@bankbsn_id`'s current routing `[OBSERVED]`, `balé Syariah` is operated under **Bank Syariah Nasional (BSN)** — a **distinct legal entity** from conventional PT Bank Tabungan Negara (Persero) Tbk. Furthermore, anti-riba sentiment is prominent among Gen Z homebuyers (`@mmshiraz` / `@finanza_id` TikTok comments `[OBSERVED]`).
- **Hard Entity & Regulatory Boundary (`[PROPOSAL]`):**
  1. **No Commingled Ledgers or Automatic Cross-Entity Transfers:** Conventional `Batara/Investa` (interest-bearing) and `BSN Wadiah/Mudharabah` Vaults sit on **separate legal-entity core ledgers**. Conventional BTN cannot silently move funds or expose customer data to BSN (or vice versa) without **explicit, purpose-specific `POJK 21/2023` consent**.
  2. **Seamless Consent-Gated SSO Bridge inside `balé`:** When a user chooses *"Mode Syariah / KPR iB"* inside `balé`, `balé` presents a clear **Legal Entity & Consent Card** (*"Layanan Syariah dikelola oleh Bank Syariah Nasional (BSN) — terhubung via persetujuan Anda"*). Once consented via OAuth/SSO token, the user views and funds **BSN `Vault Kewajiban & DP Syariah` (`Wadiah` zero-riba / `Mudharabah` DP)** seamlessly without hunting for a broken external app, while settlements between BTN Payroll and BSN Vault route transparently over **BI-FAST** (clearly accounted as inter-bank external flows, never blurred in consolidated reporting).

---

## 4. End-to-End Mechanics of the Three "House & Obligation Vault" Moat Features

Per Case Pack lines 360 and 505–513, every feature below specifies: **Description**, **Root Cause & Rival Hypothesis**, **Benchmark & Adaptation**, **Full End-to-End Mechanism** (`Trigger -> Actor -> Customer Choice -> Account/Funding Path -> BTN Back-Office/Entity -> Failure/Opt-Out Handling`), **Operating Owner**, and **Pilot Gate**.

---

### Feature 1 (Segment #1 Beachhead): Post-Akad Home Command & Digital Document Vault + Unified `balé community` / `344k+` Merchant Loop

- **1. Description:** Turns `balé` into the mandatory post-akad operating system for newly-disbursed and existing BTN KPR borrowers (`24–33` yrs `[SCENARIO ASSUMPTION]`, FLPP & commercial). Combines **(a) Digital Document & SHGB→SHM/Roya Tracker**, **(b) Transparent KPR + `balé community` IPL Obligation Vault**, and **(c) Post-Akad Home-Setup / Renovation Pocket** connected to BTN's `344k+` merchants and `11k+` developers.
- **2. Root Cause Addressed & Rival Hypothesis:**
  - *Root cause:* Post-akad Gen Z treat BTN strictly as a 2-day pass-through (`Scenario 1`, Case Pack line 333) because dual-account opacity (`477` 1★), surprise autodebets (`171` 1★), inaccessible legal copies (`52/322` = `16.1%` TT cmts), and broken standalone `bale community` (`34` 1★; `[UNKNOWN]` estate coverage across `11k+` developers) give zero reason to hold buffer cash at BTN.
  - *Strongest rival (`H1/H2`):* Borrowers only care about lowest-cost BI-FAST transfer from their Bank A salary and will still move `Rp0` buffer even if documents and IPL are inside `balé`.
  - *Discriminator:* Measure D+30 retained buffer ADB and voluntary non-KPR obligations paid (IPL, PBB, home merchants) in a treated Post-Akad cohort vs matched control.
- **3. Benchmark & Adaptation (`Observe–Imitate–Modify`):**
  - *Benchmark:* BCA's 1-day free digital KPR document email (`@assa.widhi` `[OBSERVED]`, documented user report) + Bank Jago's purpose-tagged Pockets (`[OBSERVED]`).
  - *Modification for BTN:* BCA stops at emailed PDFs; BTN owns **81% FLPP + 11k+ developers + `balé community` + `344k+` merchants**, allowing BTN to fuse **legal deed milestones + monthly estate IPL + home-renovation QRIS perks** directly inside the KPR servicing vault.
- **4. End-to-End Mechanism:**
  1. **Trigger:** (a) New KPR Akad completion event from Loan Origination / `11k+` developer handover (`Day 0`), OR (b) existing KPR borrower opens `balé` Home tab / receives `T-48h` installment pre-alert.
  2. **Actor:** Borrower (`24–33` yrs `[SCENARIO ASSUMPTION]`, conventional BTN or BSN `balé Syariah` via consented SSO), Notary/Developer (`11k+`), BTN Mortgage Servicing Ops, `balé community` estate admin (`[UNKNOWN]` estate share — pilot starts with confirmed onboarded estates), `344k+` home merchants.
  3. **Customer Choice:** Borrower accepts digital **Home Command Activation** (1-tap consent inside `balé`), sets optional **Buffer Cushion** (`e.g., +Rp500k–2M` above monthly installment for IPL/PBB/emergency repair), and optionally tags **Home-Setup Pocket** (e.g., *"Pasang AC / Kitchen Set"*).
  4. **Account / Funding Path:**
     - **Discovery & Verification:** User taps unified `Rumah Saya` tile (`POJK 21/2023` biometric/PIN verified).
     - **External Funding Inflow:** Borrower funds via Bank A BI-FAST / e-wallet VA *or* activates recurring auto-sweep from `BTN Payroll`. Inbound cash lands in **Available-to-Lock** immediately (fixing `v2.8.1` `Rp0` sync lag) and splits into `KPR Autodebet Vault` + `IPL/Utility Vault` + `Renovation Pocket`.
     - **Qualifying Behavior:** T-48h/T-24h push alerts confirm exact installment (`RpX`) + IPL (`RpY`); scheduled autodebet executes cleanly; Renovation Pocket pays `344k+` QRIS hardware/furniture/contractor merchants (capturing zero/low-MDR flows per BI Oct 2026 rules `[M12, M18]`) and unlocks `balé Poin` only upon holding `>=Rp1M` 30-day buffer + 2 recurring home-bill cycles.
  5. **BTN Back-Office / Entity Action:**
     - **Legal Entity:** Conventional KPR & `Batara` Servicing Vault sit on **BTN Conventional**; KPR iB users route via consented SSO to **BSN (`balé Syariah`)** ledger.
     - **Back-Office Integration:** Loan Core syncs real-time `Cicilan ke-X/Y`, Principal/Interest ledger, and `SHGB->SHM / Roya` status pipeline from BTN Collateral Custody + Notary portal (eliminating *"tanggung jawab developer"* finger-pointing per `reviewId=b6261cc7`); `balé community` API embeds directly as a sub-module inside `balé` (deprecating standalone app friction).
  6. **Failure / Opt-Out Handling:**
     - *Insufficient funds at Due Date:* T-24h alert offers 1-tap instant BI-FAST pull; if short on due date, **24-hour grace retry** prevents surprise `DENDA Rp5.000` / immediate penalty; partial-balance shield prevents unannounced fee sweep.
     - *Notary/Developer Document Delay:* Tracker explicitly flags *"Pending at Developer/BPN since [Date]"* with an SLA escalation button (`POJK 22/2023` ticket) instead of hiding the menu (`reviewId=f0af404e`).
     - *Opt-Out:* Borrower can toggle off `IPL` or `Buffer Cushion` anytime with 1 tap and keep pure autodebet servicing with zero exit penalty.
- **5. Accountable Owner & Pilot Gate:**
  - *Owner:* Mortgage & Consumer Lending Division + Digital Product (`balé`) + `11k+` Developer Ecosystem Team.
  - *Pilot Eligibility & Capacity:* `50,000` newly-disbursed & 0–24mo post-akad BTN borrowers across 50 partner developers (after `v2.8.x` hotfix passes).
  - *Primary Metric & Stop/Scale Rule:* **D+30 Consolidated External ADB per borrower** (target `>= +IDR 1.5m` net of installment debits) and **>=25% 3-cycle voluntary Home-Bill/IPL attachment**. **Stop/Pivot** if D+30 residual buffer `< +IDR 400k` after 90 days.

---

### Feature 2 (Segment #2 Immediate CASA Defense): Auto-Payday Obligation & House Split (Anti-Shopee Impulse Lock)

- **1. Description:** Automated inflow-interception rule for BTN's **~439k Payroll** `[E14]`, **BSU 2026**, and **University UKT** users (`18–28` yrs `[SCENARIO ASSUMPTION]`). Immediately upon payday/BSU/UKT credit, separates non-negotiable living/housing/campus obligations into a **Shopee-proof Locked Obligation Vault** while leaving a controlled `Dompet Jajan` for daily QRIS/e-wallet spend — stopping the Day-1 sweep to SeaBank/Jago (`[BRIEF Scenario 2]`).
- **2. Root Cause Addressed & Rival Hypothesis:**
  - *Root cause:* Captive inflow users flee BTN within hours because `Batara`'s `Rp1M` min-balance / `Rp12.5k` fees (`384` 1★), inflow-day outages (`BSU` `2.10` avg; `UKT` `n=8` `1.50` avg), and fear of either surprise debits or mixing obligation money with daily shopping (`@okky.kurniawan30`; `@unmagnetism`) make SeaBank/Jago feel safer and cheaper.
  - *Strongest rival (`H2/H5`):* Gen Z workers/students hold almost zero monthly surplus (`H5`) or prefer SeaBank's daily interest + Shopee cashback (`H2`), so even a zero-fee split won't retain cash past D+7.
  - *Discriminator:* Measure `time-to-outflow` (hours until 50% of inflow leaves BTN), `D+7 / D+15 / D+30` minimum balance between paydays, and share of users paying >=3 monthly bills from BTN vs control.
- **3. Benchmark & Adaptation (`Observe–Imitate–Modify`):**
  - *Benchmark:* Bank Jago's `Kantong` auto-budgeting (`88/558` = `15.8%` X competitor share; `@bibitid` `337L`) + Breza et al. (`[M19]`) repeated real-wage exposure.
  - *Modification for BTN:* Jago has no captive payroll/BSU/UKT pipe and sits close to GoPay/Tokopedia spend; BTN pairs **captive Day-0 wage/BSU/UKT arrival** with **anti-impulse time-lock + conditional `Rp0` admin waiver** + **instant downloadable UKT/Payroll PDF receipts** (`0f1ff23e` fix).
- **4. End-to-End Mechanism:**
  1. **Trigger:** Inbound credit matching BTN Payroll tag (`balé Korpora`), government BSU/bansos flag, contracted university VA/student inflow (`UKT`), or user-tagged external salary transfer `>= IDR 500,000`.
  2. **Actor:** Payroll employee / BSU recipient / University student (`18–28` yrs `[SCENARIO ASSUMPTION]`), Employer HR (`439k` payroll base), BTN Retail Deposit & `balé Korpora` Ops.
  3. **Customer Choice:** On first inflow (or onboarding), user picks a 1-tap preset split (e.g., `40% Kewajiban/Kost/UKT Vault` | `20% Dana Aman/House DP` | `40% Dompet Jajan QRIS`) or custom `%`/`Rp` split, and toggles **Impulse Lock** (*Standard PIN* vs *24h Cooling-Off Lock* preventing hasty Shopee/e-wallet sweeps).
  4. **Account / Funding Path:**
     - **Inflow & Allocation:** Salary/BSU/UKT lands in `Batara Payroll / Digital` -> rule engine instantaneously allocates virtual balances into `Obligation Vault` (locked from QRIS/ecommerce VA), `Buffer Vault`, and `Dompet Jajan` (linked to QRIS & BI-FAST).
     - **Qualifying Behavior:** User pays kost/utilities/BPJS/UKT directly from `Obligation Vault` (with instant shareable PDF proof for UKT/expense tracking) and scans daily QRIS (`Rp0` MDR <= `Rp100k` `[M12]`) from `Dompet Jajan` — zero risk of accidentally spending rent/UKT money on Shopee.
     - **Fee Waiver Unlock (Ring-Fenced):** Maintaining active Split + `>=Rp300k` Obligation/Buffer balance exempts `Batara Payroll`, `UKT/BSU Digital`, and below-`Rp1M` `Batara Online` users from `Batara`'s `Rp1M` min-balance penalty (`Rp2,000/mo` transparent digital tier or `Rp0` for contracted payroll/UKT; legacy `Batara Standard Rp12.5k` excluded to prevent organic fee cannibalization).
  5. **BTN Back-Office / Entity Action:**
     - **Legal Entity:** All virtual sub-pockets live inside **BTN Conventional `Batara`** (`BTN Bank-Only` CASA); employees at Islamic employers/campuses opting into `balé Syariah` execute BI-FAST standing transfer to **BSN `Wadiah` Vault** post-consent.
     - **Back-Office:** `balé Korpora` employer payroll batch tags salary credits so the split fires within `<60 seconds` of settlement without blocking BSU/UKT batch throughput.
  6. **Failure / Opt-Out Handling:**
     - *Emergency Liquidity Need (`H5` protection):* If a user in `24h Cooling-Off Lock` has a genuine medical/family emergency, **Emergency Break-Glass Unlock** allows immediate release via **POJK 21/2023 2FA (biometric + OTP + explicit "Unlock Obligation Fund" confirmation)** — never trapping desperate low-income users (`BSU`/`UMR Rp4.5M` earners) out of their own cash.
     - *Partial/Irregular Income:* If salary arrives lower than expected, user receives a **Split Preview** with 1-tap *"Skip Vault This Month"* (prioritizing fixed bills, skipping savings).
     - *Opt-Out:* Zero lock-in fees; users can cancel Split anytime and transfer out via BI-FAST (`Rp2,500` or promo-capped free quota for `>=3-cycle` active Vault holders).
- **5. Accountable Owner & Pilot Gate:**
  - *Owner:* Retail Funding & Transactional Banking (`Batara` / `balé Korpora` Payroll Team).
  - *Pilot Eligibility & Capacity:* `50,000` active BTN Payroll (`439k` pool) + `3` contracted universities (`UKT`), excluding coerced 1-off event/sales signups.
  - *Primary Metric & Stop/Scale Rule:* **Time-to-outflow (`D+7` and `D+15` retained % of payroll inflow)** and **3-cycle voluntary split persistence**. **Stop/Pivot** if `D+15` retained inflow lift is `< +10 percentage points` vs matched control payroll accounts.

---

### Feature 3 (Segment #3 Phase 2 Pipeline): Pre-Akad "KPR Readiness Vault" & SLIK / PayLater Guard

- **1. Description:** Converts aspiring first-jobber / engaged Gen Z homebuyers (`22–29` yrs `[SCENARIO ASSUMPTION]`, Pinhome/Rumah123 leads, Segment 2 campus/payroll alumni) from passive *"KPR doomscroll"* spectators into **externally funded recurring DP savers**. Combines **(a) Consent-Based `iDebku` SLIK & PayLater Guard**, **(b) Transparent `DP + 10–20%` Akad Cost Simulator** (`[OBSERVED X buyer rule-of-thumb, id=1944678698285961298]`, not a BTN tariff), and **(c) Impulse-Proof DP Lock tied to Verifiable Underwriting Readiness & Non-Subsidized/Partner Akad Perks**.
- **2. Root Cause Addressed & Rival Hypothesis:**
  - *Root cause:* `11.6%` of `x_genz_housing` fear PayLater/pinjol killing SLIK OJK (`@fajrek1` `5.4k` likes); `2.1%` warn buyers to reserve `10–20%` beyond DP for akad/notaris/BPHTB/floating costs (`id=1944678698285961298`); `@okky.kurniawan30` admits SeaBank leaks savings to Shopee; `Investa` has `0` exact word-match Play Store visibility due to `Batara` parent friction.
  - *Strongest rival (`H3/H5`):* Gen Z still parks DP in Bibit RDPU or Krom (`4.25%–6%+` yields) for higher return and won't lock DP in BTN unless BTN matches neobank interest rates (which erodes BTN's `1.4%` savings CoF `[E10]`).
  - *Discriminator:* Test whether **KPR Underwriting Readiness + Commercial/Non-Subsidized Provisi Fee Waivers or Partner Developer Perks (`~Rp2M–5M` future value at Akad)** beats pure deposit interest rate subsidies at driving **external recurring monthly DP deposits**.
- **3. Benchmark & Adaptation (`Observe–Imitate–Modify`):**
  - *Benchmark:* `Karlan et al. (2016)` specific goal-reminder mechanism (`[M16]`) + `Bibit + Jago` goal isolation (`[OBSERVED]`) + `Pinhome/Rumah123` origination (`[E15]`).
  - *Modification for BTN:* Instead of fighting a rate war with Krom/Bibit, BTN monetizes its **unmatched KPR underwriting & developer ecosystem**: every month of clean external DP saving + PayLater discipline advances the user's **BTN KPR Readiness Meter** and unlocks partner/commercial Akad fee credits at `11k+` developers (while respecting statutory **BP Tapera FLPP** rate/fee/tenor rules `[M13]` and bank non-collection risk per Case Pack line 277).
- **4. End-to-End Mechanism:**
  1. **Trigger:** User clicks *"Cek Kesiapan KPR & SLIK"* from Pinhome/Rumah123 KPR promo link, `balé Properti`, or receives a graduation/1-year-payroll prompt inside `balé` (Segment 2 -> 3 bridge).
  2. **Actor:** Pre-KPR Gen Z individual or engaged couple (`Joint Target View`, solving `@miillkttaee` pre-marital SLIK check), BTN Consumer Underwriting Rules Engine, Pinhome/Rumah123 / `11k+` developers.
  3. **Customer Choice:** User selects target property price / FLPP vs Non-Subsidized tier (explicitly gated by **BP Tapera FLPP statutory income, first-home, and price caps** `[M13]`, noting blended govt+lender funding & BTN non-collection risk per Case Pack line 277), inputs realistic monthly income (grounded in `Rp4.5M–Rp12M` `[SCENARIO ASSUMPTION]` ranges vs tone-deaf `Rp20M` headlines), uploads their official **OJK `iDebku` PDF** (or grants formal pre-qualification SLIK consent per `POJK 21/2023`), and chooses a monthly **External Auto-Top-Up** (`e.g., Rp500k–Rp2M/mo`) into `DP Vault` + `Biaya Akad (10–20% Buyer Buffer)`.
  4. **Account / Funding Path:**
     - **Onboarding & Anti-Cannibalization:** External users open `Batara Digital` (`Rp0` min-balance penalty while DP Vault auto-debit is active) via 5-minute e-KYC; existing `Batara` users unlock the DP Vault directly (`Investa` yield tier auto-applied only once external DP exceeds `Rp5M`, with bank-level ADB netted).
     - **External Funding Rail:** Standing instruction / scheduled BI-FAST pull or payday auto-split from Bank A / BTN Payroll into **Time-Locked DP Vault** (blocked from Shopee/QRIS; optional Couple Co-Signer lock).
     - **SLIK Guard Loop (No Unauthorized OJK Polling):** Because banks cannot run automated *monthly* OJK SLIK queries on non-applicant savers, initial screening uses the **customer-uploaded `iDebku` PDF or formal pre-qual consent (`POJK 21/2023`)**, while ongoing monthly tracking uses **in-app PayLater/BNPL self-audit reminders + BTN internal delinquency/cashflow signals**, flagging overdue `SPayLater`/pinjol items (`@fajrek1` trap) and assigning an actionable **90-Day SLIK Clean-Up Checklist** before formal OJK SLIK pull at KPR submission.
  5. **BTN Back-Office / Entity Action:**
     - **Legal Entity:** Conventional DP Vault sits on **BTN Conventional**; users preferring `KPR Syariah` route via consented SSO into **BSN (`Mudharabah` DP Vault)** with `0%` riba structure.
     - **Back-Office:** BTN Mortgage Underwriting tags `>=6 consecutive external monthly DP cycles` + clean PayLater/`iDebku` check as a **Fast-Track Verified Saver Flag**. For **non-subsidized/commercial KPR** (and co-funded developer closing perks at `11k+` partners), BTN pre-allocates a conditional **Provisi/Admin Fee Waiver Voucher** redeemable exclusively at Akad (`IDR 0` cash burn if unredeemed); **FLPP loans remain strictly bound by BP Tapera regulated rates, fees, and tenors** (`[M13]`, Case Pack line 277) and use only developer-funded closing/furniture vouchers if applicable.
  6. **Failure / Opt-Out Handling:**
     - *SLIK Red Flag Found:* Instead of silent rejection, app displays exact blocker (e.g., *"Tunggakan PayLater Rp450k — lunasi & tunggu 30–60 hari pembaruan SLIK OJK"*) while keeping DP Vault intact.
     - *Income Shock / Rent-First Pivot:* User can pause monthly DP auto-save without penalty or withdraw funds via 2FA Break-Glass (`POJK 22/2023` zero-penalty liquidity). If user switches to renting, Akad fee voucher simply expires unredeemed (`IDR 0` sunk cash cost to BTN).
- **5. Accountable Owner & Pilot Gate:**
  - *Owner:* Mortgage Origination (`balé Properti` + Pinhome/Rumah123 Alliances) & Credit Risk Analytics.
  - *Pilot Eligibility & Capacity:* `25,000` Pinhome/Rumah123 + Segment 2 alumni leads (Phase 2 launch, Month 4+, only after Phase 0 `v2.8.x` stability & Phase 1 Segments 1–2 pass).
  - *Primary Metric & Stop/Scale Rule:* **External-Funded 3-Cycle DP Repeat Rate** and **Qualified Pre-Screened KPR Lead Conversion**. **Stop/Pivot** if `>25%` of DP Vault inflows are internal `Batara` shifts or 3-cycle external repeat `<15%`.

---

## 5. Bank-Level ADB Logic & Illustrative Unit Economics (`[HYPOTHESIS]`)

> **Accounting Guardrails Enforced (`MIST_Master_AI_Context_Pack.md` pp. 552–605):**  
> 1. **Zero Internal Double-Counting:** Moving money `Batara -> Obligation Vault` or `Batara -> Investa` is netted to **`IDR 0`** at the bank boundary `[line 561]`. Economics count **ONLY Net External Inflows & Prevented Day-1 Run-off** measured via **Consolidated Customer-Level ADB** (sum of end-of-day balances across all included BTN accounts per deduplicated customer `[line 554]`).  
> 2. **Zero Cohort-Mean Extrapolation:** We do **not** claim the `IDR 14.5m vs 8.0m` (`IDR 6.5m`) active-vs-passive gap `[E04]` as causal uplift `[line 170]`.  
> 3. **Consistent Treasury Valuation:** Savings YTD Cost of Funds is `1.4%` (`9M26` `[E10]`), Total CoF is `3.3%` `[E10]`, and BI-Rate is `6.00%` (`Nov 2026` `[M11]`). We model a conservative **Net Marginal Annual Funding Advantage (`spread`) of `2.0%` Base (`1.2%` Downside / `2.6%` Upside)** aligned with Case Pack p. 592 — reflecting incremental replacement of wholesale/time deposits (`IDR 219.9tn` TD `[E09]`) net of deposit interest and LCR stability adjustments (`POJK 19/2024` `[M23]`).

### 5.1 Why "Utility + Conditional Fee-Waiver" Beats Cash Promos (`Case Pack p. 599` Comparison)
In the Case Pack's worked example (p. 599), paying an `IDR 8,000` cash reward to **all** qualifiers (`250,000` assigned, `15%` organic baseline = `37,500` deadweight payouts) produces **`−IDR 250.0m` operating contribution** in the Base Case (requiring `IDR 2.50m` ADB/qualifier or `+8.57 pp` lift just to break even).  

Our **House & Obligation Vault** fixes that broken unit economics by replacing unconditional cash giveaways with:
1. **Segment #1 (Post-Akad):** **Zero cash reward**. Value is **digital deed access + 48h autodebet grace + unified IPL** (which *reduces* KPR servicing/collection calls while retaining `IDR 1.5m–2.5m` persistent home-buffer ADB).
2. **Segment #2 (Payroll/BSU/UKT):** **Zero upfront cash**. Replaces `Rp12.5k` penalty friction with conditional `Rp0` admin *only* when the Obligation Vault stays funded, plus `balé Poin` (`~IDR 3,000` effective capped cost — matching Case Pack p. 603 ceiling!) awarded **only after 3 consecutive monthly cycles** of `>=Rp300k` retained external balance.
3. **Segment #3 (Pre-KPR):** **Contingent Akad Fee Credit** (`0` cost if user leaves; recouped via higher-quality, zero-broker KPR origination if user closes Akad).

### 5.2 Illustrative Annualized Steady-State Run-Rate Model — Year-1 Active Scope (`Segments #1 + #2` Full-Scale Cohort, `[HYPOTHESIS]`)

Using the exact contribution formula from Case Pack line 571 (`Incremental Operating Contribution = Funding Value of Incremental Persistent ADB + Incremental Net Fee/Service Contribution − Foregone Organic Fee Revenue − Reward Cost Across Treated Qualifiers − Incremental Servicing/Fraud Cost − Fixed Program Cost`):

> **Ramp vs. Steady-State Note (`Case Pack line 577`):** The table below presents a **12-month annualized steady-state run-rate** at `250,000` deduplicated households (consistent with Case Pack pp. 579–585; the `~100k` Post-Akad + `~150k` Payroll/UKT split is `[HYPOTHESIS]` pending internal borrower-payroll deduplication per Case Pack line 542). Because Section 6 executes Phase 0 in Months 1–2, Phase 1 Pilot (`100k`) in Months 2–4, and full scale (`250k`) in Months 5–12, **actual Year-1 calendar contribution** earns prorated **incremental balance-days ÷ 365** (`~40–55%` of steady-state funding value), placing Year-1 actuals near break-even / modest investment during ramp-up.

| Parameter / Calculation (All Currency in IDR; Cohort = Deduplicated Steady-State Pool) | Downside | Illustrative Base | Upside | Evidence / Guardrail Note |
|---|---:|---:|---:|---|
| **Treated Deduplicated Households (`Post-Akad #1` + `Payroll/UKT #2`)** | `250,000` | `250,000` | `250,000` | `[HYPOTHESIS]` pending internal borrower-payroll deduplication (`Case Pack line 542`). |
| **Counterfactual Organic Persistence Rate** (would retain buffer without Vault) | `15.0%` | `15.0%` | `15.0%` | Case Pack p. 586 counterfactual anchor. |
| **Incremental Qualifying Lift (`+pp` via Vault & Auto-Split)** | `+3.0 pp` | `+6.0 pp` | `+10.0 pp` | `[HYPOTHESIS]` — requires 90-day RCT verification. |
| **Treated Qualifiers Eligible for `balé Poin` / Perks** | `45,000` | `52,500` | `62,500` | Includes `37,500` organic qualifiers to prevent deadweight omission. |
| **Incremental Persistent Savers (`Net New Retained`)** | **`7,500`** | **`15,000`** | **`25,000`** | `= 250,000 × Incremental Lift`. |
| **Effective Incremental Bank-Level ADB per Incremental Saver** | `IDR 1.00m` | `IDR 1.75m` | `IDR 2.50m` | Consolidated end-of-day balance net of internal `Batara->Vault/Investa` moves; below cohort-mean gaps. |
| **Total Incremental Persistent Bank-Level ADB** | **`IDR 7.50bn`** | **`IDR 26.25bn`** | **`IDR 62.50bn`** | `= Incremental Savers × Effective Incremental ADB`. |
| **Net Marginal Annual Funding Spread (`Treasury FTP − Deposit Rate`)** | `1.20%` | `2.00%` | `2.60%` | Stressed below/around `1.4%` savings CoF vs `6.00%` BI-Rate (`Case Pack p. 592`). |
| **1. Annualized Funding Value (`Incremental ADB × Spread`)** | **`IDR 90.0m`** | **`IDR 525.0m`** | **`IDR 1,625.0m`** | Year-1 actual ramp earns `balance-days / 365 × spread` (`~40–55%` in Year 1 per `line 577`). |
| **2. Incremental Net Payments / IPL / Merchant Fee Contribution** (`per incr. saver`) | `IDR 4,000` (`30.0m`) | `IDR 10,000` (`150.0m`) | `IDR 18,000` (`450.0m`) | Net of BI-FAST/processing cost; respects BI `0%` micro/<=`100k` QRIS MDR (`M12/M18`). |
| **3. Foregone Organic Admin/Penalty Fee Revenue** (`Batara Standard Rp12.5k` excluded) | `IDR 0` | `IDR 0` | `IDR 0` | Ring-fenced: `Batara Standard` `Rp12.5k` is **not** retroactively waived; Phase 1 RCT audits net fee delta on `Batara Online` `Rp2k` tier (`line 571`). |
| **4. Conditional `balé Poin` Cost (Capped `IDR 3,000`/qualifier post-3-cycle)** | `−IDR 135.0m` | `−IDR 157.5m` | `−IDR 187.5m` | Paid across **all** `45k / 52.5k / 62.5k` qualifiers; strictly below Case Pack `IDR 3,000` ceiling (`p. 603`). |
| **5. Incremental Servicing, SMS/Push & Fraud Ops Cost** (`IDR 4,000`/incr. saver) | `−IDR 30.0m` | `−IDR 60.0m` | `−IDR 100.0m` | Offsets in-app Liveness/OTP/IASC screening variable cost. |
| **6. Incremental Fixed Annual Program & Engineering Opex** | `−IDR 300.0m` | `−IDR 300.0m` | `−IDR 300.0m` | `v2.8.x` hotfix is mandatory baseline bank maintenance; `300m` covers Vault/SLIK/IPL orchestration slice. |
| **Net Incremental Annualized Operating Contribution (Funding + Fees Only)** | **`−IDR 345.0m`** | **`+IDR 157.5m`** | **`+IDR 1,487.5m`** | **Excludes** KPR late-fee reduction & Segment #3 Akad cross-sell (kept separate per Case Pack `line 573`). |

#### Break-Even & Sensitivity Boundary (What Reverses the Business Case?)
1. **Break-Even Incremental ADB (Base Case):** `(157.5m + 60m + 300m − 150m) ÷ 2.00% =` **`IDR 18.38bn`** total incremental ADB (or **`IDR 1.23m` per incremental saver** across `15,000` incremental savers) — less than half of the `IDR 2.50m` break-even hurdle in the Case Pack's cash-promo example (`p. 601`).
2. **Minimum Required Behavioral Lift (Base Case):** Net annual value per incremental saver before fixed/organic costs = `1.75m × 2.0% + 10,000 − 4,000 − 3,000 = IDR 38,000`. Required organic+fixed hurdle = `300m + (250,000 × 15% × 3,000) = IDR 412.5m`. Break-even lift = `412.5m ÷ (250,000 × 38,000) =` **`+4.34 pp`** (down from `+8.57 pp` in Case Pack `p. 602`).
3. **Single Variable Most Likely to Reverse Ranking (`Sensitivity`):** **Post-Akad / Payroll Runoff Rate & Marginal Spread Compression.** If `v2.8.1` device locks aren't cleared first (keeping lift at `+3 pp`) *and* BI-Rate cuts compress marginal funding advantage to `1.20%`, annual contribution turns **`−IDR 345.0m`** — proving why **Phase 0 stability (`v2.8.x` fix)** and **non-cash utility perks (`<= IDR 3,000` effective cost)** are non-negotiable preconditions before scale.

---

## 6. Phased Rollout & Governance Summary (`[PROPOSAL]`)

| Phase | Target Window | Scope & Guardrail Gate | Deliverable & Kill/Scale Decision |
|---|---|---|---|
| **Phase 0: Trust & App Rescue** | Months 1–2 | Mandatory **before** any campaign: `v2.8.x` hotfix (tiered RASP, zero-pulsa OTP, `Rp` in push, 3-line sync ledger, BSU/payday cache isolation, IASC scam screen, anti-ghost KYC). | **Gate:** Play Store 1-star share drops from `52.1%` (`Dec 2026`) back to `<15%`, e-wallet->KPR sync errors `<0.1%`. |
| **Phase 1: Beachhead & Defense Pilot** | Months 2–4 | Launch **Feature 1** (`50k` Post-Akad KPR via `50` developers) + **Feature 2** (`50k` BTN Payroll + `3` UKT campuses), conditional `Rp0` Batara min-balance waiver, unified `balé community` IPL tab, `BSN` consent SSO bridge. | **Gate (Day 90 RCT):** Treated vs Control `D+30` consolidated external ADB lift `>= +IDR 1.0m` (`#1`) and `D+15` payroll retention `+10 pp` (`#2`), with `<20%` internal cannibalization. |
| **Phase 2: Pipeline & Ecosystem Scale** | Months 5–12 | Scale Features 1–2 across `11k+` developers, `344k+` home merchants, and `439k` payroll pool; launch **Feature 3** (`Pre-Akad KPR Readiness Vault & SLIK Guard`) on `Pinhome/Rumah123` + graduating UKT/payroll alumni. | **Gate:** 3-cycle external DP repeat rate `>=15%`, contingent Akad fee vouchers strictly self-funded by qualified KPR originations. |
