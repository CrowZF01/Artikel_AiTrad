# AiTrad v2 — Rencana Eksperimen (Revisi dari Masukan Dosen)

> **Status: RUN PENUH SELESAI (11 Desember 2026).** `AiTrad_Pipeline_V2.ipynb` sudah dijalankan penuh tanpa error (23/23 sel kode). Hasil ada di `outputs_v2/` dan dirangkum di **bagian 13**.
> Notebook lama (`AiTrad_Pipeline.ipynb`), `README.md`, dan folder `outputs/` **tidak diubah**.

Kode penelitian untuk artikel **"Perbandingan Kinerja Random Forest dan Multilayer Perceptron pada Strategi Trading Saham Bahan Baku Indonesia"**, versi 2.

---

## 1. Masukan Dosen dan Cara Penerapannya

| No | Masukan dosen | Penerapan di v2 |
|---|---|---|
| 1 | Data dari IDX top 10 (fact sheet index di website IDX) | 10 konstituen terbesar **IDXBASIC** dari fact sheet IDX edisi Oktober 2026 |
| 2 | Horizon 5, 10, 15 hari ke depan | Label dihitung dari return 5, 10, dan 15 hari perdagangan ke depan |
| 3 | Target profit > 2%, 4%, 6% | Buy jika return h hari ≥ +2%, +4%, atau +6% |
| 4 | Loss < 1%, 1,5%, 2% | Sell jika return h hari ≤ −1%, −1,5%, atau −2% |
| 5 | Grafik tiap saham ditampilkan di awal | Grafik harga per saham (10 panel) di bagian 1 |
| 6 | Chart pergerakan harga untuk analisis kinerja (misal sulit untung saat downtrend) | Grafik harga per saham dengan periode training / evaluation / backtesting diberi warna, plus grafik "return strategi vs tren harga" di bagian hasil |
| 7 | Indikator dicoba 1 kelompok saja (jangan hanya 1 dari tiap kelompok) | 4 set fitur: Tren saja, Momentum saja, Volatilitas saja, Volume saja. Seleksi Spearman (1 fitur per kelompok) **tidak dipakai lagi** |

---

## 2. Struktur Folder

```
Artikel_AiTrad/
├── AiTrad_Pipeline.ipynb        # v1 (TIDAK diubah)
├── README.md                    # v1 (TIDAK diubah)
├── outputs/                     # hasil v1 (TIDAK diubah, dipakai di PPT lama)
│
├── README_v2.md                 # file ini
├── AiTrad_Pipeline_V2.ipynb     # BARU: pipeline v2
└── outputs_v2/                  # BARU: semua hasil v2
    ├── data/                    # cache CSV OHLCV (s.d. 30 Okt 2026)
    ├── tables/                  # tabel untuk artikel (CSV)
    ├── figures/                 # grafik untuk artikel (PNG)
    └── models/                  # hyperparameter terbaik (JSON, tersimpan bertahap)
```

---

## 3. Daftar Saham

**Sumber:** IDX Index Fact Sheet **IDXBASIC (IDX Sector Basic Materials), Oktober 2026**, tabel *Top 10 Constituents*.
Halaman: https://www.idx.co.id/id/data-pasar/laporan-statistik/fact-sheet-index/
Data harga tetap dari Yahoo Finance (`yfinance`).

| No | Kode | Perusahaan | MC Index (IDR) | Bobot Indeks | Ketersediaan data |
|---|---|---|---|---|---|
| 1 | ANTM | Aneka Tambang Tbk. | 21,94 T | 9,52% | Sejak 2020 |
| 2 | AMMN | Amman Mineral Internasional Tbk. | 21,91 T | 9,50% | Listing Juli 2023 |
| 3 | EMAS | Merdeka Gold Resources Tbk. | 20,27 T | 8,80% | **Listing 23 September 2025** |
| 4 | TPIA | Chandra Asri Pacific Tbk. | 19,99 T | 8,67% | Sejak 2020 |
| 5 | BRPT | Barito Pacific Tbk. | 19,33 T | 8,39% | Sejak 2020 |
| 6 | MDKA | Merdeka Copper Gold Tbk. | 18,53 T | 8,04% | Sejak 2020 |
| 7 | INKP | Indah Kiat Pulp & Paper Tbk. | 14,35 T | 6,23% | Sejak 2020 |
| 8 | BRMS | Bumi Resources Minerals Tbk. | 14,11 T | 6,12% | Sejak 2020 |
| 9 | TINS | Timah Tbk. | 9,44 T | 4,10% | Sejak 2020 |
| 10 | MBMA | Merdeka Battery Materials Tbk. | 8,62 T | 3,74% | Listing April 2023 |

Catatan:
- Semua 10 saham dipakai sesuai arahan dosen, termasuk yang baru listing.
- Tanggal listing AMMN dan MBMA akan dicek ulang dari tanggal data pertama di Yahoo Finance.
- Dibanding v1: **INCO, INTP, PSAB keluar**; **AMMN, EMAS, TPIA, INKP, MBMA masuk**.

---

## 4. Konfigurasi (sel "Konfigurasi" di notebook v2)

| Parameter | Nilai | Keterangan |
|---|---|---|
| `TICKERS` | 10 ticker `.JK` | Bagian 3 |
| `START`, `END` | `2020-01-01`, `2026-10-31` | `END` eksklusif → data terakhir **30 Oktober 2026**, mengikuti tanggal fact sheet |
| `AUTO_ADJUST` | `True` | Sama seperti v1 |
| `HORIZONS` | 5, 10, 15 | Hari perdagangan ke depan |
| `TARGETS` | (+2%, −1%), (+4%, −1,5%), (+6%, −2%) | Pasangan Buy / Sell, **dipasangkan berurutan** (lihat bagian 11) |
| `SPLIT` | 0,70 / 0,20 / 0,10 | Training / evaluation / backtesting, per saham |
| `GAP_SPLIT` | 15 | Gap antarpotongan = horizon terbesar, **sama untuk semua skenario** |
| `CV_FOLDS` | 5 (turun otomatis jika data pendek) | `TimeSeriesSplit(gap = horizon skenario)` |
| `CV_SCORING` | `balanced_accuracy` | Sama seperti v1 |
| `FEATURE_SETS` | Tren, Momentum, Volatilitas, Volume | Bagian 6 |
| `USE_SAVED_PARAMS` | `True` | Hasil tuning yang sudah tersimpan dipakai ulang; yang belum ada di-tuning. Run bisa dilanjutkan jika terputus |
| `RANDOM_STATE` | 42 | |
| `INIT_CASH` | 100.000.000 | Per saham |
| `SIZE` | 0,95 | 95% dari kas tersedia |
| `FEE` | 0,0025 | Per order |
| `FEE_SENS` | 0,0015 dan 0,0035 | Sensitivitas biaya (backtest ulang saja) |
| `SL`, `TP` | 0,04 / 0,08 | Stop loss / take profit di backtest (**tidak berubah**) |
| `SLIPPAGE` | 0 | Disebut sebagai keterbatasan |
| `MIN_TRAIN`, `MIN_CLASS`, `MIN_EVAL`, `MIN_BT` | 100, 15, 20, 20 | Syarat minimum data. Jika tidak terpenuhi, model dilewati dan dicatat di kolom `Status` |

**Kenapa gap split disamakan 15 hari?**
Gap minimal harus sama dengan horizon (label hari t memakai harga t+h). Kalau gap mengikuti horizon (5, 10, 15), periode backtesting tiap skenario bergeser beberapa hari sehingga Buy & Hold dan return tidak bisa dibandingkan secara adil. Dengan gap 15 untuk semua skenario, **periode training, evaluation, dan backtesting identik di semua skenario**, dan tetap bebas kebocoran (15 ≥ 5, 10, 15).

---

## 5. Skenario Label (9 skenario)

```
RET_FWD = Close[t+h] / Close[t] − 1
Buy  (1)  jika RET_FWD ≥ target profit
Sell (0)  jika RET_FWD ≤ −target loss
Neutral   di antaranya → dibuang dari training/evaluation, tetap dilaporkan
```

| Kode | Horizon | Buy | Sell |
|---|---|---|---|
| H5_P2 | 5 hari | ≥ +2% | ≤ −1% |
| H5_P4 | 5 hari | ≥ +4% | ≤ −1,5% |
| H5_P6 | 5 hari | ≥ +6% | ≤ −2% |
| H10_P2 | 10 hari | ≥ +2% | ≤ −1% |
| H10_P4 | 10 hari | ≥ +4% | ≤ −1,5% |
| H10_P6 | 10 hari | ≥ +6% | ≤ −2% |
| H15_P2 | 15 hari | ≥ +2% | ≤ −1% |
| H15_P4 | 15 hari | ≥ +4% | ≤ −1,5% |
| H15_P6 | 15 hari | ≥ +6% | ≤ −2% |

---

## 6. Set Fitur (4 set)

Indikator tetap 11, dengan representasi yang sama seperti v1 (EMA/SMA relatif, ATR/OBV z-score 60 hari, CCI dihitung manual).

| Set | Indikator yang dipakai | Jumlah |
|---|---|---|
| Tren | EMA_20, SMA_20, ADX_14 | 3 |
| Momentum | RSI_14, CCI_20, ROC_5 | 3 |
| Volatilitas | BB_WIDTH, ATR_14, NATR_14 | 3 |
| Volume | OBV, VOL_CHANGE | **2** |

Total percobaan: **10 saham × 9 skenario × 4 set fitur × 2 model = 720 model.**

---

## 7. Tuning Model

Tuning dilakukan **untuk setiap model** (setiap kombinasi saham × skenario × set fitur × model), dengan grid yang diperkecil dari v1 agar 720 model selesai dalam beberapa jam.

**Random Forest** (tanpa scaling), 48 kombinasi:

| Hyperparameter | Nilai |
|---|---|
| `n_estimators` | 100, 200 |
| `max_depth` | 3, 5, 7 |
| `min_samples_leaf` | 1, 3 |
| `max_features` | sqrt, None |
| `class_weight` | balanced, balanced_subsample |

**MLP**, `Pipeline([StandardScaler, MLPClassifier])`, 8 kombinasi:

| Hyperparameter | Nilai |
|---|---|
| `hidden_layer_sizes` | (16,), (32, 16) |
| `activation` | relu, tanh |
| `alpha` | 1e-4, 1e-2 |
| `learning_rate_init` | 1e-3 |
| tetap | `solver="adam"`, `max_iter=1000`, `early_stopping=True`, `random_state=42` |

**Checkpoint:** hasil tuning tiap model langsung disimpan ke `outputs_v2/models/best_params_v2.json`. Jika Run All terputus, run berikutnya melewati model yang sudah selesai.

---

## 8. Alur Notebook v2 (per bagian)

| Bagian | Isi | Perubahan dari v1 |
|---|---|---|
| 0. Import & Konfigurasi | Library, parameter, daftar saham | Parameter baru (bagian 4) |
| 1. Pengumpulan & Pembersihan Data | Unduh OHLCV, buang missing dan volume 0, tabel periode data | **Grafik harga per saham** + grafik basis 100 |
| 2. Fitur Teknikal | 11 indikator | Tidak berubah |
| 3. Pelabelan | Label untuk 9 skenario | Tabel distribusi Buy / Sell / Neutral per skenario dan per saham |
| 4. Split Kronologis + Purging Gap | 70/20/10, gap 15 | **Grafik harga per saham dengan warna periode** + tabel return Buy & Hold tiap periode (konteks tren) + cek rentang fitur |
| 5. Set Fitur per Kelompok | Definisi 4 set fitur | Menggantikan seleksi Spearman |
| 6. Training & Tuning | 720 model, checkpoint | Grid diperkecil, tuning per model |
| 7. Evaluasi Klasifikasi | Metrik di data evaluation + majority baseline | Ringkasan per skenario × set fitur × model (tabel + heatmap) |
| 8. Backtesting | Simulasi long-only vs Buy & Hold | Ringkasan per skenario × set fitur × model, heatmap return, konfigurasi terbaik per saham (**dipilih dari balanced accuracy di data evaluation**, bukan dari return backtest, supaya tidak bias), **grafik return strategi vs tren saham** |
| 9. Sensitivitas Biaya | Fee 0,15% dan 0,35% | Hanya fee (threshold dan horizon sudah masuk eksperimen utama) |
| 10. Sinyal & Daftar Transaksi | Grafik sinyal beli/jual, daftar transaksi | Grafik untuk konfigurasi terbaik per saham; daftar transaksi dan sinyal harian untuk semua model |

---

## 9. Penanganan Data Pendek (EMAS, AMMN, MBMA)

- Tiap saham dibagi 70/20/10 dari **datanya sendiri**, jadi saham yang baru listing punya periode training yang lebih pendek dan mulai lebih lambat.
- Jika data training terlalu sedikit untuk 5 fold, jumlah fold dikurangi otomatis (minimal 2).
- Jika tetap tidak cukup, atau salah satu kelas (Buy/Sell) hampir tidak ada, model **dilewati dan dicatat** di kolom `Status` (bukan error).
- **Hasil uji: EMAS dilewati.** Data EMAS hanya 267 hari bursa (23 Sep 2025 – 30 Okt 2026). Setelah warm-up indikator dan gap 15 hari, training hanya 136 hari, evaluation 24 hari, dan **backtesting hanya 5 hari** (< `MIN_BT` 20). Semua 72 model EMAS tercatat `Dilewati` di `tabel_hyperparameter_terbaik.csv`, sehingga yang benar-benar diuji 9 saham (648 model). Ini perlu disebut di artikel.
- AMMN (backtest ±55 hari) dan MBMA (±62 hari) tetap diuji, tapi periodenya lebih pendek dari saham lain (±143 hari).

---

## 10. Output yang Dihasilkan (`outputs_v2/`)

**Tabel (CSV):** periode data, distribusi label per skenario, pembagian data, return Buy & Hold per periode, cek rentang fitur, hyperparameter terbaik, evaluasi klasifikasi (648 baris, model OK), ringkasan klasifikasi per skenario × set fitur, backtesting (648 baris), ringkasan backtesting, konfigurasi terbaik per saham, sensitivitas fee, daftar transaksi, sinyal harian.

**Grafik (PNG):** harga per saham, harga basis 100, harga per saham dengan periode, distribusi label, heatmap balanced accuracy (skenario × set fitur, RF dan MLP), heatmap return backtesting, return strategi vs tren saham, kurva ekuitas, sinyal beli/jual.

---

## 11. Asumsi yang Perlu Dikonfirmasi

1. **Pasangan target profit dan loss dipasangkan berurutan** (+2%/−1%, +4%/−1,5%, +6%/−2%) → 9 skenario. Jika dosen maksudnya semua kombinasi, menjadi 27 skenario dan waktu run ±3× lebih lama.
2. **Data sampai 30 Oktober 2026**, mengikuti tanggal fact sheet.
3. **Gap split = 15 hari untuk semua skenario.**
4. **Grid tuning diperkecil** (RF 48, MLP 8 kombinasi).
5. **Sensitivitas fee tetap dipertahankan** (ada di rumusan masalah proposal).
6. **Take profit 8% / stop loss 4% di backtest tidak berubah**; target profit dan loss dosen hanya dipakai untuk label.

---

## 12. Yang Diperkirakan Terjadi

- **Hasil berbeda total dari v1** (saham, periode, label, dan fitur berganti). PPT dan kesimpulan lama tidak berlaku untuk v2.
- **Periode backtesting jatuh di masa penurunan tajam.** Menurut fact sheet, IDXBASIC turun 23,9% di Oktober 2026 dan 38,3% sejak awal 2026. Buy & Hold kemungkinan negatif di sebagian besar saham, dan strategi long-only juga cenderung rugi. Grafik tren per saham dipakai untuk menjelaskan ini.
- **Neutral bertambah pada target besar** (+6% / −2%), sehingga data latih berkurang dan kelas bisa tidak seimbang. Balanced accuracy menjadi metrik utama.
- **Set Volume hanya 2 indikator**, perlu disebut saat membandingkan antarkelompok.
- **EMAS** (dan sebagian AMMN/MBMA) datanya pendek, hasilnya dicatat sebagai keterbatasan.

*Bagian ini ditulis sebelum run. Hasil sebenarnya ada di bagian 13: dugaan downtrend, EMAS dilewati, dan periode pendek AMMN/MBMA terbukti.*

---

## 13. Hasil Run Penuh (v2)

> Angka di bawah diambil dari `outputs_v2/tables/`. Return backtest adalah return periode backtesting (±Apr–Okt 2026; AMMN dan MBMA mulai Agustus 2026).

### 13.1 Status model

| Status | Jumlah |
|---|---|
| OK (diuji) | **648** (9 saham × 9 skenario × 4 set fitur × 2 model) |
| Dilewati | 72, **semuanya EMAS** (evaluation < 20 baris atau training < 100 baris) |

### 13.2 RF vs MLP (rata-rata 648 model)

| Metrik | RF | MLP |
|---|---|---|
| Balanced Accuracy (evaluation) | **0,525** | 0,513 |
| Model di atas majority baseline | **34,6%** | 25,0% |
| Return backtest | −19,3% | **−12,1%** |
| Max Drawdown | 32,1% | **18,9%** |
| Sharpe Ratio | −1,00 | **−0,88** |
| Win Rate | 36,3% | 37,1% |
| Rata-rata jumlah trade | 20,5 | 8,8 |
| Model yang mengalahkan Buy & Hold | 81,5% | **84,9%** |
| Buy & Hold rata-rata (9 saham) | −34,1% | −34,1% |

**Interpretasi singkat:**
- **Klasifikasi:** RF sedikit lebih baik dari MLP. Namun kedua model hanya sedikit di atas 0,5, jadi daya prediksinya lemah.
- **Backtest:** semua rata-rata negatif karena periode backtesting adalah downtrend tajam (B&H −34,1%). MLP rugi lebih kecil karena jauh lebih jarang masuk posisi (8,8 vs 20,5 trade), bukan karena prediksinya lebih akurat.
- Strategi kedua model **rata-rata tetap lebih baik dari Buy & Hold**, karena sering berada di kas saat harga turun.

### 13.3 Per set fitur

| Set Fitur | BA RF | BA MLP | Return RF | Return MLP |
|---|---|---|---|---|
| Tren | **0,540** | 0,517 | −20,4% | −11,0% |
| Momentum | 0,531 | 0,515 | **−15,1%** | **−6,7%** |
| Volatilitas | 0,511 | **0,521** | −22,6% | −16,3% |
| Volume (2 indikator) | 0,518 | 0,497 | −19,1% | −14,5% |

- **Set fitur terbaik:** Tren untuk akurasi RF, Momentum untuk return kedua model.
- **Set Volume** paling lemah untuk MLP (BA < 0,5).

### 13.4 Per skenario

| Skenario | BA RF | BA MLP | Return RF | Return MLP |
|---|---|---|---|---|
| H5_P2 | 0,524 | 0,513 | −20,1% | −13,2% |
| H5_P4 | 0,514 | 0,504 | −18,3% | −6,7% |
| H5_P6 | 0,522 | 0,510 | −18,5% | **−6,1%** |
| H10_P2 | 0,530 | 0,506 | −18,3% | −13,5% |
| H10_P4 | 0,523 | 0,513 | −18,7% | −12,3% |
| H10_P6 | **0,541** | 0,518 | −19,1% | −8,5% |
| H15_P2 | 0,513 | 0,517 | −22,6% | −18,4% |
| H15_P4 | 0,538 | 0,518 | −17,4% | −15,9% |
| H15_P6 | 0,517 | 0,515 | −20,8% | −14,5% |

- RF unggul di BA pada 8 dari 9 skenario; MLP hanya unggul di H15_P2.
- Untuk MLP, target besar (P6) cenderung memberi return lebih baik, karena sinyal Buy lebih selektif.

### 13.5 Konfigurasi terbaik per saham (dipilih dari BA evaluation)

| Saham | B&H backtest | RF: konfigurasi → return | MLP: konfigurasi → return |
|---|---|---|---|
| ANTM | −24,2% | H10_P6 Momentum → −22,1% | H5_P6 Volatilitas → −17,2% |
| AMMN | −14,1% | H10_P2 Volatilitas → −4,1% | H15_P2 Tren → **+14,6%** |
| TPIA | −69,2% | H10_P6 Volume → −40,9% | H15_P2 Volatilitas → −66,2% |
| BRPT | −26,6% | H10_P6 Volatilitas → −8,5% | H10_P6 Momentum → −12,0% |
| MDKA | −44,2% | H15_P6 Volume → −31,6% | H15_P2 Tren → −51,4% ✗ |
| INKP | −33,2% | H10_P6 Momentum → −13,3% | H15_P4 Tren → −4,9% |
| BRMS | −61,2% | H5_P2 Tren → −51,0% | H10_P2 Tren → −61,2% ✗ |
| TINS | +10,9% | H15_P4 Volume → **+13,0%** | H15_P6 Tren → −4,7% ✗ |
| MBMA | −45,3% | H15_P4 Volume → −23,9% | H15_P4 Volume → −16,9% |

✗ = kalah dari Buy & Hold.

| Ringkasan konfigurasi terbaik | RF | MLP |
|---|---|---|
| Rata-rata BA | **0,638** | 0,614 |
| Rata-rata return | **−20,3%** | −24,4% |
| Mengalahkan B&H | **9/9** | 6/9 |

- Hanya **dua konfigurasi yang return-nya positif**: AMMN MLP (+14,6%) dan TINS RF (+13,0%).
- **TINS adalah satu-satunya saham yang naik** di periode backtesting, dan hanya RF yang berhasil mengalahkannya.

### 13.6 Sensitivitas biaya (rata-rata return)

| Fee/order | RF (semua model) | MLP (semua model) | RF (terbaik) | MLP (terbaik) |
|---|---|---|---|---|
| 0,15% | −16,2% | −10,9% | −18,0% | −23,1% |
| 0,25% | −19,3% | −12,1% | −20,3% | −24,4% |
| 0,35% | −22,3% | −13,3% | −22,5% | −25,7% |

- RF lebih sensitif terhadap fee karena jumlah trade-nya lebih banyak.
- Urutan RF vs MLP tidak berubah di semua level fee.

### 13.7 Alasan keluar posisi (semua model)

| Model | Sinyal Sell | Stop Loss | Take Profit | Akhir Periode |
|---|---|---|---|---|
| RF | 3760 (−0,14%) | 2011 (−7,7%) | 769 (+12,4%) | 100 (−5,3%) |
| MLP | 1303 (−0,06%) | 1131 (−8,1%) | 380 (+12,8%) | 46 (−4,6%) |

Angka dalam kurung = rata-rata return per transaksi. Stop loss terjadi ±2,6–3× lebih sering daripada take profit, sesuai kondisi downtrend.

### 13.8 Kesimpulan sementara untuk artikel

1. **Akurasi:** RF sedikit lebih unggul (BA 0,525 vs 0,513; konfigurasi terbaik 0,638 vs 0,614), tetapi kedua model hanya sedikit di atas tebakan acak.
2. **Rata-rata semua model:** MLP rugi lebih kecil, terutama karena lebih jarang trading.
3. **Konfigurasi terbaik:** RF lebih konsisten (mengalahkan B&H di 9/9 saham).
4. **Kondisi pasar sangat menentukan.** Periode backtesting adalah downtrend tajam (IDXBASIC −38,3% YTD), sehingga strategi long-only hampir selalu rugi. Keunggulan strategi terletak pada **mengurangi kerugian dibanding Buy & Hold**, bukan menghasilkan profit. Gunakan `harga_per_periode.png` dan `return_strategi_vs_tren.png` sebagai pendukung.
5. **Keterbatasan:**
   - EMAS tidak dapat diuji.
   - Backtest AMMN/MBMA pendek (57/62 hari).
   - Slippage 0.
   - Satu periode backtest saja.

---

## 14. Waktu Run

- v1: 16 model, ±50 menit.
- v2: 720 model (648 dilatih).
- Run berikutnya (semua tuning sudah tersimpan di `best_params_v2.json`) hanya butuh beberapa menit.

---

## 15. Langkah Kerja

- [x] Menyusun rencana (file ini)
- [x] Membuat `AiTrad_Pipeline_V2.ipynb` dan menguji logikanya dengan versi kecil (tanpa menyentuh notebook v1)
- [ ] Konfirmasi asumsi di bagian 11 ke dosen
- [x] Run All di laptop
- [x] Mengecek hasil, termasuk EMAS dan model yang dilewati (bagian 13)
- [ ] Memperbarui PPT dan menulis artikel dari hasil v2
