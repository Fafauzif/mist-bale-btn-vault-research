# BTN / balé Pain-Point & Customer Leakage Evidence Dossier

> **Scope & Sources Verified (All 4 Local Datasets)**
> 1. **Google Play Store (`btn_mobile_banking_reviews.csv`)**: **17,927** reviews (`2023-01-25` to `2026-12-10`), overall avg **3.37 / 5.00** (`5,682` 1-star = **31.7%**, `1,161` 2-star = **6.5%**, `1,095` 3-star = **6.1%**, `826` 4-star = **4.6%**, `9,163` 5-star = **51.1%**).
> 2. **X / Twitter (`x_all_deduped.json`)**: **2,207** deduplicated tweets across 4 slices: `existing_tweets_1540.json` (`1,540`), `x_genz_housing_tweets.json` (`284`), `x_viral_thread_replies.json` (`216`), `x_vault_splitting_tweets.json` (`167`). *(Note: raw keyword matches are explicitly noise-filtered below to exclude Gareth Bale / jacket-bale / non-BTN promo spam.)*
> 3. **TikTok Comments (`tiktok_comments_all.json`)**: **322** comments across 8 viral videos (`@officialinews`, `@btn`, `@lensightid`, `@engkeskes`, `@mmshiraz`, `@finanza_id`, `@mangtp07`, `@doddybicarainvestasi`).
> 4. **TikTok Videos (`existing_tiktoks_136.json`)**: **136** videos totaling **170,150,517** plays, **1,203,520** likes (`diggCount`), **25,277** comments, **133,116** shares, and **187,834** saves (`collectCount`).

---

## 1. Play Store Macro Trajectory & Why December 2026 Spiked to 52.1% 1-Star

### 1.1 Era & Version Deterioration (`BTN Mobile` v1.x vs `balé` v2.x)
The rebrand/upgrade from `BTN Mobile` (`v1.x`) to `balé by BTN` (`v2.x`, starting Dec 2024 with `v2.0.1`) triggered a structural sentiment collapse:

| App Era / Version Cohort | Reviews (`n`) | 1-Star (`n`, `%`) | 5-Star (`n`, `%`) | Avg Score | Active Date Range |
|---|---:|---:|---:|---:|---|
| **`v1.x` (`BTN Mobile` era)** | 9,653 | 2,597 (26.9%) | 5,382 (55.8%) | **3.56** | `2023-01-25`..`2026-11-12` |
| **`v2.x` (`balé by BTN` era)** | 4,713 | 1,929 (40.9%) | 1,877 (39.8%) | **2.95** | `2024-12-14`..`2026-12-10` |
| **Unknown version (blank)** | 3,561 | 1,156 (32.5%) | 1,904 (53.5%) | **3.40** | `2023-01-27`..`2026-12-10` |
| **Key Spike Releases** | | | | | |
| `v1.10.0` (Jul 2024 wave) | 458 | 212 (46.3%) | 181 (39.5%) | 2.84 | `2024-07-04`..`2025-09-15` |
| `v2.0.1` (Dec 2024–Q1 2025 rebrand) | 1,019 | 418 (41.0%) | 406 (39.8%) | 2.94 | `2024-12-14`..`2026-09-05` |
| `v2.4.0` / `v2.4.1` (Sep–Nov 2025) | 85 / 447 | 45 (52.9%) / 224 (50.1%) | 26 (30.6%) / 126 (28.2%) | 2.47 / 2.53 | `2025-09-04`..`2026-10-05` |
| `v2.5.0` (Dec 2025–2026) | 459 | 220 (47.9%) | 154 (33.6%) | 2.70 | `2025-12-05`..`2026-11-06` |
| `v2.7.1` (pre-2.8 recovery) | 381 | 106 (27.8%) | 222 (58.3%) | 3.60 | `2026-08-07`..`2026-12-10` |
| `v2.8.0` (late Sep–Dec 2026) | 393 | 139 (35.4%) | 187 (47.6%) | 3.22 | `2026-09-24`..`2026-12-10` |
| **`v2.8.1` (Nov 28–Dec 10, 2026)** | **132** | **76 (57.6%)** | **33 (25.0%)** | **2.30** | `2026-11-28`..`2026-12-10` |

### 1.2 Monthly Trend & Diagnosis of the Dec 2026 52.1% 1-Star Spike
- **2026 Q3–Q4 Recovery → Sudden Relapse**: After recovering in Aug–Oct 2026 (`2026-08`: `n=272`, 1-star **29.8%**, avg **3.57**; `2026-09`: `n=299`, 1-star **29.1%**, avg **3.55**; `2026-10`: `n=421`, 1-star **29.0%**, avg **3.57**), 1-star share climbed in `2026-11` (`n=226`, **38.1%** 1-star, avg **3.16**) and surged in **`2026-12` (Dec 1–10)**: **`n=165`**, **`86` 1-star (`52.1%`)**, **`45` 5-star (`27.3%`)**, avg **`2.47`**.
- **Root Cause of Dec 2026 Spike (`v2.8.1` regression)**:
  - **`v2.8.1`** represents **119 / 165 (`72.1%`)** of all Dec 2026 reviews and **67 / 86 (`77.9%`)** of Dec 2026 1-star reviews (`56.3%` 1-star rate inside Dec 2026; `v2.8.0` adds `7/11` = `63.6%` 1-star).
  - Inside Dec 2026 1-star reviews (`n=86`):
    - **Login / cannot open / account lock / fingerprint failure**: **26 / 86 (`30.2%`)** (`21 / 76 = 27.6%` in `v2.8.1` 1-star).
    - **UI / rebrand / missing mutasi / numpad confusion**: **21 / 86 (`24.4%`)** (`16 / 76 = 21.1%` in `v2.8.1` 1-star).
    - **QRIS / transfer / e-wallet top-up / KPR payment sync failure**: **13 / 86 (`15.1%`)** (`12 / 76 = 15.8%` in `v2.8.1` 1-star).
    - **False-positive "Malware / aplikasi pihak ke-3 / Play Protect / aplikasi tidak resmi" blocks**: **7 / 86 (`8.1%`)** (`7 / 76 = 9.2%` in `v2.8.1` 1-star) — including the **#1 most-upvoted review of Dec 2026 (`up=110`)**, plus branch/CS staff telling users to factory-reset or buy a new phone.
    - **ADB / Developer Options / root blocks**: **2 / 86 (`2.3%`)** (`3 / 76 = 3.9%` in `v2.8.1` 1-star).
- **Historical Spike Context**: Earlier spikes show the same release-regression pattern — `2024-07` (`48.0%` 1-star, `n=356`, driven by `v1.10.0` login/e-wallet deduction bugs), `2025-Q1` (`50.1%` 1-star across Jan–Mar 2025, `n=742`, driven by `v2.0.1` `balé` rebrand forced migration), and `2025-Sep–Nov` (`49.3%` 1-star, `n=681`, driven by `v2.4.0`/`v2.4.1`).

---

## 2. Quantified Pain-Point Breakdown Across (A), (B), (C), (D)

### 2.1 Theme (A): App & Transaction Friction

| Sub-Theme | Play Store All (`n=17,927`) | Play Store 1-Star (`n=5,682`) | X Clean Organic BTN (`n=230`*) | Exact Diagnosis & Mechanism |
|---|---:|---:|---:|---|
| **UI / Rebrand (`balé` vs `BTN Mobile`) / Update Friction** | 3,926 (21.9%) | 1,294 (22.8%) | *(incl. in app block below)* | Forced migration from old BTN Mobile (`v1.x`) to `balé` (`v2.x`) raised 1-star share from 26.9% to 40.9%; randomized numpad & buried *mutasi* / transaction history frustrate daily users. |
| **Login / Crash / App Cannot Open** | 1,906 (10.6%) | 1,171 (20.6%) | **76** (33.0% of organic BTN; incl. app/login/QRIS) | Chronic force-closes, 1-to-3x wrong-PIN instant lock requiring branch (`KC`) visit, and `v2.8.1` registration bug asking for password when only PIN was created. |
| **QRIS / BI-FAST / E-Wallet Top-Up Failures** | 2,041 (11.4%) | 759 (13.4%) | *(overlap above)* | "Saldo terpotong tapi tidak masuk" (balance deducted without receipt/ledger trace) and QRIS checkout failures at food/retail merchants. |
| **OTP / Face / Verification Loops** | 1,474 (8.2%) | 904 (15.9%) | *(overlap above)* | Missing SMS/email OTPs and forced re-verification loops locking users out. |
| **Device Security / ADB / Malware / Play Protect Ban** | 728 (4.1%) [ADB exact: 22; Malware/PP exact: 16] | 417 (7.3%) [ADB: 14; Malware/PP: 11] | *(overlap above)* | Over-aggressive RASP/Play Protect/ADB checks blocking standard Play Store devices (`v2.7.0` ADB lock; `v2.8.1` "aplikasi pihak ke-3 / Malware" lock). |
| **CS & Escalation Friction** | 614 (3.4%) | 409 (7.2%) | — | 10-day dispute SLAs for stuck transfers; branch staff advising phone factory resets. |
| **Batara Min-Balance / Admin Fees (`Rp1M` / `Rp12.5k` vs `Rp2k`)** | 604 (3.4%) [exact `saldo minimal/mengendap/1jt`: 28; `admin/12.500`: 96] | 384 (6.8%) [17 / 32] | **37** (16.1%) | Unexplained admin/card-close deductions, Rp5k–Rp12.5k fee opacity, Rp1M Batara free-admin threshold, and `Investa` having **0 exact word-match** mentions (`\binvesta\b`: `0 / 17,927` Play Store reviews). |
| **BSU / Bansos Payout Crashes** | 128 (0.7%) [exact `bsu`: 10, avg **2.10**] | 51 (0.9%) [exact `bsu`: 5] | **3** (in `org_btn` / 6 in broader BTN slice) | 3-day onboarding stalls & `balé` crashes on BSU disbursement day (`2026-12-10`), driving users to open Livin' Mandiri in 3 minutes. |

*\*Note on X denominator: Across `x_all_deduped.json` (`n=2,207`), `421` matched raw BTN/bale/Batara keywords; after removing official `@bankbtn`/`@bankbsn_id`/promo accounts and English/Spanish false positives ("Gareth Bale", "jacket bales"), **`230` genuine organic Indonesian BTN tweets** remain.*

**Verbatim Quotes — Theme (A):**
- **Malware / 3rd-party false positive (`v2.8.1`, Dec 2026)**: `reviewId=91e861f6-f33c-48b2-ba4c-d61fb8623c72` (`2026-12-01`, `1★`, `v2.8.1`, `up=110`): *"Aplikasi tidak bisa masuk, curiga aplikasi pihak ke 3, menggangu aktifitas keuangan saya, sudah update masih aja.. aplikasi keuangan bank sebelah enggak begini, dan tidak semua merk hp di beri update scurity"*
- **Malware lock -> switching banks (`v2.8.1`, Dec 2026)**: `reviewId=f38fbfc6-1458-4db3-a916-7c7a181e3954` (`2026-12-02`, `1★`, `v2.8.1`, `up=21`): *"mau login malah ada notifikasi terdeteksi Malware ,SDH di instal ulang TDK bisa,ke cab BTN malah suruh di reset hpnya,sementara aplikasi bank lain aman2 saja,daripada ribet reset hp mengorbankan aplikasi yg lain. auto pindahkan saja saldo ke bank lain."*
- **Play Protect false loop (`v2.8.1`, Dec 2026)**: `reviewId=606b7396-2ab5-437b-b618-ed26b4aa1daf` (`2026-12-08`, `1★`, `v2.8.1`, `up=5`): *"setiap mau transaksi ada ' informasi terkait play protect belum aktif, padahal saya sudah check ok aktif dan terus menerus menutup aplikasi, gimana ni BTN. hanya bank ini saja"*
- **ADB Debugging lock (`v2.7.0`)**: `reviewId=50d944a7-7c92-46b2-b346-41b6314b2875` (`2026-08-02`, `1★`, `v2.7.0`, `up=20`): *"aplikasi BTN tidak bisa di buka. ada pesan tidak diijinkan menjalankan aplikasi pada perangkat yang terhubung ADB Debugging. sangat mengecewakan saat mau digunakan."*
- **QRIS failure at checkout**: `reviewId=f823613f-b0bf-4846-b10d-1e49ac4b13dd` (`2026-11-06`, `1★`, `v2.8.0`, `up=66`): *"ini mobile banking nya sering banget gak bisa login, sehari paling tidak sekali error, tolong di perbaiki lah , apalagi pas mau bayar pake qris ya Allah sampai malu gaj jadi beli"*
- **UI / Rebrand regression**: `reviewId=0a2dbc6d-10b0-40a8-b8ce-2d5a72b12cc9` (`2024-12-21`, `1★`, `v2.0.1`, `up=299`): *"Semenjak update jadi bale malah makin kacau, aplikasi suka keluar sendiri, top up e-wallet kadang sering nyangkut, aplikasinya kadang ga bisa dibuka, kadang juga lemot. Kalo saya pribadi sih lebih suka BTN mobile versi sebelumnya"*
- **Admin fee / card closure opacity**: `reviewId=f3a549b1-4a7d-4186-9348-0537db344c60` (`2026-08-24`, `1★`, `v2.7.1`, `up=32`): *"baru dibuat, eh kartunya malah close. alasannya karena ada biaya administrasi yg terpotong tiap bulan dan kartu nya akan close kalau tdk ada potongan biaya administrasi nya. gak disampaikan dari awal"*
- **Batara Rp1M threshold**: X `id=1934069888362127714` (`@vanillajukebbox`, `2025-06-15`, `like=15`, `https://x.com/vanillajukebbox/status/1934069888362127714`): *"@tanyakanrl Pake BTN batara pos. Setauku di atas 1jt udah free admin. Cuma biaya ATM doang 2500 sama admin sms."*
- **BSU payout churn to Livin'**: `reviewId=7b7c5fd7-1e9b-46b2-894f-fc2094ded201` (`2025-07-03`, `1★`, `v2.2.0`, `up=3`): *"sdh 3 hari pengajuan sedang dalam proses... jd lbh baik ku uninstal sj aplikasi nya & ku instal livin mandiri, alhamdulillah hanya 3 menit rekening sdh jd & BSU pun sdh cair ke rekening mandi"*
- **Dec 2026 BSU + login crashes on X**:
  - `id=2131010819639083204` (`@YunitaV00`, `2026-12-10`, `https://x.com/YunitaV00/status/2131010819639083204`): *"BSU masuk langsung bale nya eror kenapa nih ? @bankbtn"*
  - `id=2130855455543181723` (`@janjingschild`, `2026-12-10`, `https://x.com/janjingschild/status/2130855455543181723`): *"Hari ini, Aplikasi bale by btn ga bisa login nih? Kenapa ya, lagi gangguan? @bankbtn"*
- **TikTok "free admin" credibility gap** (`@btn/video/7485965582429408519`, 1.6M plays): `cid=7633329622020997908` (`@wahyudaffaaa`, `2026-04-27`, `digg=24`): *"bebas admin? palsuu marketing doang mana ada free"*; `cid=7501595396105061138` (`@elloc_monroe`, `2025-05-07`, `digg=24`): *"soalnya aku py bale btn sebelumnya transfer bayar"*.

---

### 2.2 Theme (B): Gen Z Housing & Pre-Akad Anxiety

| Sub-Theme | `x_genz_housing` (`n=284`) | TikTok Comments (`n=322`) | TikTok Videos (`n=136`) | Core Insight |
|---|---:|---:|---:|---|
| **Rent/Kost vs Buy / FLPP / Income Anxiety** | **98 (34.5%)** | **66 (20.5%)** *(KPR/gaji/riba/cicilan)* | **31 (22.8%)** *(KPR/rumah/SLIK/DP)* | Gen Z views homeownership in their 20s without parental help as "legendary mode"; buruh/UMR Rp4.5M wages clash with Rp20M MBT headlines (`@officialinews` comments). |
| **SLIK OJK / PayLater / Pinjol Fear** | **33 (11.6%)** | 0 (0.0%) | *(included in 31)* | PayLater / legal pinjol lateness silently blacklists first-jobbers during KPR credit checks; "check SLIK before marriage" is viral Gen Z advice. |
| **KPR Rejection / Approval Friction** | **29 (10.2%)** | *(overlap above)* | *(overlap above)* | Fear of rejection + floating-rate shock after fixed period (`Rp1M` KPR surrender stories). |
| **DP Wall (`Uang Muka`)** | **13 (4.6%)** | *(overlap above)* | *(overlap above)* | Saving the initial DP feels exhausting and fragile against daily cost-of-living shocks. |
| **Hidden Akad / Notaris / BPHTB / Provisi Fees** | **6 (2.1%)** | *(overlap above)* | *(overlap above)* | Veterans warn first-time buyers to reserve **10–20% above DP** for akad/notaris/BPHTB/PPN/floating-refinance costs, while BTN's `balé properti` ads (`n=31` BTN mentions in `x_genz_housing`) push promo discounts rather than cost-clarity tools. |

**Verbatim Quotes — Theme (B):**
- **SLIK OJK / Pinjol-to-KPR rejection**: X `id=2120320613621596637` (`2026-11-11`, `like=5,444`): *"Temen gw 9 tahun jadi analis kredit KPR di bank. Kerjanya tiap hari mantengin SLIK OJK orang. Kemarin gw tanya iseng: 'Bro, sekarang ada pinjol legal di SLIK, ngaruh nggak ke KPR?' Dia ketawa kecil. 'Pinjol 3 juta yg telat bayar? Itu yg bikin gue berhenti scroll.'"*
- **Pre-marital / annual SLIK anxiety**: X `id=2068582397386645718` (`2026-06-21`, `like=1,372`): *"Kalian yang tidak pakai pinjol, sangat disarankan banget untuk normalisasi rutin cek slik OJK min 1 tahun sekali"*; X `id=2037366481428815994` (`2026-03-27`, `like=688`): *"normalisasi sebelum menikah cek SLIK OJK / BI checking pasangannya masing masing plis jangan mau nanti ujungnya jadi utang bersama"*
- **Hidden 10–20% post-DP akad/floating costs**: X `id=1944678698285961298` (`2025-07-14`, `like=811`): *"Tips KPR, stlh DP sediain dana ± 10-20% dr harga rumah buat biaya2 KPR. di periode flat nabung at least dana yg sama buat biaya KPR pindah bank stlh floating."*
- **DP wall & Gen Z hopelessness**: X `id=1992611492248813969` (`2025-11-23`, `like=571`): *"Gapapa bang di era gen Z ini hampir semua homeless (ga dapet rumah warisan dan belum bisa DP KPR)"*; X `id=2034155017356328971` (`2026-03-18`, `like=9,747`): *"Mustahil beli rumah di usia 20-an tanpa bantuan ortu atau 'luck'... Lo gak gagal, lo lagi main di level legendary mode."*
- **Wage reality gap on MBT KPR (`@officialinews/video/7717485188330130709`)**: TikTok `cid=7717501516064031496` (`@edi.mariadi8`, `2026-12-10`, `digg=196`): *"rata rata gajih buruh 4 juta 500 .asal ngomong aja 20 juta .knp pemerintah tambah ngk ada otak nya"*.

---

### 2.3 Theme (C): Post-Akad KPR & Home-Lifecycle Friction

| Sub-Theme | Play Store All (`n=17,927`) | Play Store 1-Star (`n=5,682`) | Other Sources | Core Mechanism |
|---|---:|---:|---|---|
| **Dual-Account / Rekening Friction** | 1,267 (7.1%) [exact `2 rekening/rekening kpr`: 57] | 477 (8.4%) [exact: 23] | X `id=2034405308085490002` | KPR users treat BTN strictly as a forced pass-through ("penampungan sementara" / "bayar cicilan rumah" only) while keeping salary/savings elsewhere; forced physical ATM card rules and branch friction alienate them. |
| **KPR / Angsuran General** | 479 (2.7%) | 128 (2.3%) | X `org_btn`: **52** (22.6%) | High KPR usage, yet post-akad digital experience forces users back to branches/developers. |
| **Autodebet / Denda Opacity & Balance Sync Bugs** | 327 (1.8%) | 171 (3.0%) | X `@mightcatcherr` (`2026-12-08`) | E-wallet -> BTN top-ups for KPR autodebet show "success" yet main balance displays `Rp0` / "saldo tertahan" for hours; hidden `DENDA Rp5.000` below min balance and unlabelled fee debits break trust. |
| **Missing SHGB/SHM Certificate Copies & Roya / Pelunasan** | 29 (0.2%) [exact `roya/pelunasan`: 18] | 21 (0.4%) | TikTok **52/322 (16.1%)** (`@mangtp07` & `@mmshiraz`) | Menu "Cek Dokumen Legalitas" fails even at 30 months; borrowers finishing KPR discover they never held document copies, face developer-vs-BTN blame over SHGB->SHM, and envy BCA's free 1-day email copy delivery. |
| **Siloed `bale community` IPL App** | 67 (0.4%) [exact `bale community`: 1] | 34 (0.6%) | — | Residential IPL/estate management is isolated in a separate, unstable `bale community` app ("1 minggu tetap gak bisa masuk"). |

**Verbatim Quotes — Theme (C):**
- **E-wallet -> KPR autodebet sync failure (`v2.8.1`, Dec 2026)**: `reviewId=8ef2e39b-406a-40d1-b044-ca9b89df07e4` (`2026-12-07`, `1★`, `v2.8.1`, `up=53`): *"sudah 2x saya transfer untuk bayar KPR lewat e-wallet. Notifikasi berhasil. Di APLIKASI BALE juga ada notifikasi masuk. Tapi di rekening utama tidak ada saldo masuk & nominal 0.Padahal transfer sudah dilebihkan. Berjam-jam ditunggu, tiba2 ada SMS Notifikasi penarikan"* (echoed on X `id=2130191601645572604`, `@mightcatcherr`, `2026-12-08`: *"mau TF saldonya ga kedetect padahal kalau dicek saldonya masih ada"*).
- **Hidden autodebet minimum-balance penalty**: `reviewId=01e5c910-68c1-4f08-a73f-0b005808ecc2` (`2026-09-02`, `1★`, `v2.7.1`, `up=23`): *"dari awal buka rekening 9tahun yll tidak di info ada DENDA 5.000 jika saldo dibawah ketentuan... pas iseng ngecek mutasi ada Denda 5.000 saldo dibawah ketentuan"*
- **Forced pass-through KPR account & mandatory card**: `reviewId=3039eb75-66c6-40f3-9b16-d080007ce063` (`2024-03-01`, `1★`, `v1.7.0`, `up=13`): *"Sya punya rek BTN karena ikut KPR. Untuk penampungan sementara karena sistemnya bayar KPR melalui Auto Debet rekening tabungan. Gak harus punya Kartu Fisik dong... Tapi ini di logo putih WAJIB punya Kartu"*
- **Pass-through multi-bank reality**: X `id=2034405308085490002` (`2026-03-18`, `like=3`): *"BRK (bank daerah): gaji | BTN: bayar cicilan rumah | BRI: transaksi pegadaian | BCA: kebutuhan harian | Seabank: deposito"*
- **Missing digital certificate / SHGB->SHM finger-pointing**:
  - Play Store `reviewId=f0af404e-82e1-4b50-ae50-a757d36d9752` (`2026-04-22`, `1★`, `v2.6.0`, `up=10`): *"Mau cek dokumen dan unduh sertifikat rumah kpr subsidi di aplikasi kok gak bisa di akses? Padahal sudah kredit 30 bulan. Katanya syarat nya harus 2 tahun kredit baru bisa akses ke menu cek dokumen legalitas"*
  - Play Store `reviewId=b6261cc7-2829-46ec-b2ce-c59e07ee20d9` (`2025-05-04`, `1★`): *"BTN itu harus bertanggung jawab kepada Developer yg bilang rumah SHM, Tapi setelah dilunasi Surat masih SHGB atau GIRIK... ketika di tanya ke BTN bilangnya tgng jawab Developer, begitu jg sebaliknya"*
  - TikTok `@mangtp07/video/7691578305748864264`: `cid=7692299877447058194` (`@cindhy_21`, `2026-10-03`, `digg=39`): *"saya yang setahun lagi KPR lunas,,baru tau ini😂,,ga pegang salinan surat apa2😂"*; `cid=7692041292336268039` (`@assa.widhi`, `2026-10-02`, `digg=7`): *"kok bayar , di bca minta gratis..g perlu datang juga..cukup pengajuan lewat email , sehari langsung di kirim berkasnya.."*
- **Early payoff / roya confusion** (`@mmshiraz/video/7634934776243178760`): `cid=7635081021620749077` (`@al_adawiyah13`, `2026-05-02`, `digg=54`): *"kak klo mau ngelunasin gini berarti bayar pokoknya aja kan ya ?"*
- **Siloed `bale community` downtime**: `reviewId=bd3806f0-3b9d-41d0-9158-938aeef67c3c` (`2026-05-19`, `1★`): *"bale community sdh coba selama 1 minggu tetap gak bisa masuk , entah sampai kapan pemeliharaan aplikasi selesai"*

---

### 2.4 Theme (D): Why Gen Z Leaks Cash to SeaBank / Jago / Blu / BCA (+ Shopee Impulse & Rp17B / BUMN Trust)

#### Competitor Share & Drivers in X (`n=2,207`) & TikTok Comments (`n=322`)
- **Bank Share of Voice in X (`n=2,207`)**: BTN/bale/Batara `418` (`18.9%` clean; `230` organic), BCA `361` (`16.4%`), Bank Jago `129` (`5.8%`), BRI/BRImo `102` (`4.6%`), Mandiri/Livin `97` (`4.4%`), SeaBank `77` (`3.5%`), Blu `36` (`1.6%`).
- **Why Gen Z Parks Cash in Competitors (`558` organic X tweets matching `\b(seabank|jago|blu|bca)\b`, excl. official accounts)**:
  1. **Kantong / Pocket Budgeting & Cash Isolation**: **88 / 558 (`15.8%`)** — Bank Jago's `Kantong` (linked with Bibit/Gopay) is the default Gen Z budgeting OS (`1993269061820760218`, `like=337`: *"1. Gajian = Bank Jago 2. Budgeting bulanan = Bank Jago 3. Dana darurat = RDPU di Bibit & Kantong Jago"*).
  2. **Shopee / Ecosystem Checkout Pull (Double-Edged Impulse Risk)**: **80 / 558 (`14.3%`)** — SeaBank wins on Shopee discounts & daily interest (`21 / 558 = 3.8%` daily-interest mentions), yet Gen Z openly confesses it leaks their savings into impulse checkout!
  3. **Zero Admin & Free Transfer / QRIS**: **74 / 558 (`13.3%`)** — Zero monthly fees + free BI-FAST/e-wallet top-ups vs BTN's perceived admin fees.
  4. **App Speed, Stability & Scam-Detection UX**: **71 / 558 (`12.7%`)** — e.g., viral praise for BCA Mobile blocking transfers to suspected scammer accounts (`id=2131098046075408399`, `like=10,531`, `view=797,760`), while Play Store 1-star reviewers (`177 / 5,682 = 3.1%` citing competitors) say Livin'/BCA/Jago/SeaBank never crash or lock devices.
  5. **Private-Bank Trust vs BUMN Skepticism & Rp17B Crisis**: **44 / 558 (`7.9%`)** on X; **53 / 322 (`16.5%`)** of TikTok comments (`Rp17B` / missing-balance fear); and **5 / 136 (`3.7%`)** TikTok videos covering the **Shabrina Adfi Rp17B BTN case** (alone driving **5.6M+ plays** across `@lensightid` 3.4M, `@info.tren` 1.6M, `@strategiid` 632.5k!).

#### TikTok Brand-Ad vs Creator Engagement Gap (`n=136` videos)
BTN's official TikTok ads generate massive paid/top-of-funnel views with **near-zero engagement**, while organic creator/news content drives **21.6x higher engagement rate**:
- **Official `@btn` (`9` videos)**: **143,589,280** plays (`84.4%` of all 170.15M dataset plays!), `254,838` likes, `3,236` comments, `15,180` shares → **Engagement Rate `(likes+comments+shares)/plays` = `0.190%`** (e.g., `@btn/video/7342056283446578438`: 75.7M plays, `0.188%` ER; `@btn/video/7469616501058850055`: 32.8M plays, `0.132%` ER; `@btn/video/7606306351186283794` lifestyle tickets ad: 14.6M plays, `0.220%` ER).
- **Creators & News (`127` videos)**: **26,561,237** plays, `948,682` likes, `22,041` comments, `117,936` shares → **Engagement Rate = `4.099%`**.
- Even `@btn`'s campus UKT reach (`@engkeskes/video/7644056210093870344`, 3.2M plays, 227.2k likes) had top comments joking about the creator's leopard Vespa (`37.8k` & `33.3k` likes) rather than BTN's product.

**Verbatim Quotes — Theme (D):**
- **Shopee impulse-spend confession on SeaBank**:
  - TikTok `cid=7678636062843339528` (`@okky.kurniawan30`, `2026-08-27`, `digg=80`, on `@finanza_id/video/7678319445840006421`): *"aku team seabank, tapi hati hati kalap untuk belanja d shopee hehehehe"*
  - X `id=2091097546739573014` (`@nurulmarzuqi`, `2026-08-22`, `https://x.com/nurulmarzuqi/status/2091097546739573014`): *"Seabank sih, apalagi yang seneng co shopee suka dapet potongan kalo pembayaran seabank"*
  - X `id=2129511864208064615` (`@dyphliez`, `2026-12-06`, `https://x.com/dyphliez/status/2129511864208064615`): *"aku pindah ke seabank yg sekarang bisa tarik tunai ke bca, gopay sama shopeepay BRI ku matiin karna kebanyakan admin mlz"*
- **Rp17B crisis spillover onto BTN's own promo video**:
  - TikTok `cid=7694058886404571956` (`@joycehijau`, `2026-10-07`, `digg=25`, directly on `@btn/video/7485965582429408519`): *"takut ah duit raib kaya yg lai viral sgeeea pindah guyss ke bank lainnn nnti di curi wkwkw"*
  - TikTok `@lensightid/video/7683766210181238037` (`3.4M` plays, `2,308` comments): `cid=7683789069003899655` (`@shunkwo`, `2026-09-10`, `digg=4,328`): *"3 thn kerja belum tentu dapet 17M . pantas korupsi merajalela"*; `cid=7683809533281698567` (`@oize_48`, `2026-09-10`, `digg=115`): *"secara aturan sih mestinya Bank mengganti kalo terbukti bahwa kehilangannya bukan karena kelalaian nasabah... Simpanan di Bank BUMN..."*
- **BUMN skepticism vs Private Bank (BCA/CIMB/Blu) safety flight**:
  - X `id=2115659775325458927` (`@skipberat`, `2026-10-29`, `like=30,886`, `view=496,034`, `https://x.com/skipberat/status/2115659775325458927`): *"BCA please tetep swasta gw nangis darah si kalo jd BUMN…. SIMPEN PAKE APALAGI GWAHHHH?!! kendi aladdin???? 😂😂😂"*
  - X `id=2115741287832064011` (`@Auzty`, `2026-10-29`, `like=17`, `https://x.com/Auzty/status/2115741287832064011`): *"udah pindah semua dari BUMN ke CIMB, hati jadi tentang, sekarang cm pegang bca & cimb ._. pengen rasanya buka tabungan luar negeri aja 😭"*
  - TikTok `cid=7680181078330508049` (`@hshsksoidhsn`, `2026-08-31`, `digg=132`, on `@finanza_id/video/7678319445840006421`): *"Aku di team blu, karna paling aman, backingan kuat + benefit kerja sama dengan garuda👌"*
  - X `id=2131098046075408399` (`@mortaliel`, `2026-12-10`, `like=10,531`, `view=797,760`, `https://x.com/mortaliel/status/2131098046075408399`): *"eh keren bgt mbanking bca bisa ngedetect rekening penipu dan langsung menggagalkan transaksinya. mbanking lain ada fitur gininya juga ngga?"*

---

## 3. Strategic Takeaway for Product & Campaign Architecture
1. **Fix `v2.8.1` before scaling acquisition**: You cannot pour marketing into a bucket where **57.6%** of `v2.8.1` reviewers give 1-star due to false-positive malware/Play Protect locks, e-wallet->KPR balance display lag, and branch-only PIN resets.
2. **Weaponize the "Shopee Impulse Trap" + BTN's Housing Monopoly**: Gen Z already knows SeaBank makes them *kalap* on Shopee, and Jago has no housing moat. BTN cannot out-promo SeaBank on lifestyle or daily interest; BTN's winning wedge is turning forced KPR/payroll/BSU rails into a **locked "House & Obligation Vault"** that protects housing/bill cash from impulse leakage *and* resolves SLIK anxiety, autodebet opacity, and certificate/SHGB->SHM/roya invisibility inside one unified `balé` flow.
3. **Repair BUMN/Rp17B Trust Explicitly & Shift TikTok Spend**: Replace `0.19%`-ER lifestyle mega-ads with transparent security controls (scam-account alerts, instant lock/audit trail) and creator-led proof loops (`4.10%` ER).
