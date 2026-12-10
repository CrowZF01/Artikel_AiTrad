# AiTrad — Random Forest vs Multilayer Perceptron pada Saham Bahan Baku Indonesia

Kode penelitian untuk artikel **"Perbandingan Kinerja Random Forest dan Multilayer Perceptron pada Strategi Trading Saham Bahan Baku Indonesia"** (Tugas Akhir AI for Trading, Informatika UKDW).

Model **tidak memprediksi harga**. Model mengklasifikasikan sinyal **Buy (1) / Sell (0)** untuk horizon 5 hari. Sinyal itu lalu diuji lewat backtesting long-only dan dibandingkan dengan Buy & Hold.

Proposal: [AiTrad_Proposal_Artikel.pdf](AiTrad_Proposal_Artikel.pdf) · Artikel acuan: [Artikel_Contoh.pdf](Artikel_Contoh.pdf)

---

## 1. Struktur Folder

```
Artikel_AiTrad/
├── README.md
├── requirements.txt
├── AiTrad_Pipeline.ipynb     # Seluruh pipeline (tahap 1–9), dijalankan dari atas ke bawah
│                             #   Sel "Konfigurasi" = satu-satunya tempat parameter eksperimen
└── outputs/
    ├── data/                 # Cache CSV OHLCV mentah per saham
    ├── tables/               # Tabel untuk artikel (CSV)
    ├── figures/              # Grafik untuk artikel (PNG)
    └── models/               # Hyperparameter terbaik (JSON)
```

Setiap tahap di bawah ini adalah satu bagian (heading) di notebook. Nama modul `.py` yang disebut di judul tahap hanya penanda jika nanti kode dipecah menjadi script.

## 2. Instalasi

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

Versi library dikunci di [requirements.txt](requirements.txt).

> Setelah instalasi, catat **versi persis** tiap library (`pip freeze`). Versi ini dilaporkan di artikel untuk reprodusibilitas, seperti di artikel contoh.

## 3. Konfigurasi (sel "Konfigurasi" di notebook)

Semua angka eksperimen ditaruh di satu file supaya skenario sensitivitas cukup mengganti nilai, tanpa menyalin kode.

| Parameter | Nilai dasar | Keterangan |
|---|---|---|
| `TICKERS` | 8 ticker `.JK` | Lihat bagian 4 |
| `START`, `END` | `2020-01-01`, `2026-05-01` | `end` bersifat eksklusif di yfinance |
| `AUTO_ADJUST` | `True` | Dijelaskan alasannya di artikel |
| `HORIZON` | 5 | Hari perdagangan ke depan |
| `BUY_TH`, `SELL_TH` | +1,0%, −0,5% | Reward-to-risk 2:1 |
| `SPLIT` | 0,70 / 0,20 / 0,10 | Training / evaluation / backtesting |
| `GAP` | 5 | Purging gap = horizon |
| `CV_FOLDS` | 5 | `TimeSeriesSplit(n_splits=5, gap=5)` |
| `CV_SCORING` | `balanced_accuracy` | Kriteria pemilihan hyperparameter |
| `USE_SAVED_PARAMS` | `True` | `True`: pakai `best_params.json` (Run All sekitar 1 menit). `False`: GridSearch ulang (sekitar 50 menit). Hasilnya identik. |
| `RANDOM_STATE` | 42 | |
| `INIT_CASH` | 100.000.000 | Per saham |
| `SIZE` | 0,95 | 95% dari kas tersedia |
| `FEE` | 0,0025 | Per order |
| `SL`, `TP` | 0,04 / 0,08 | Stop loss / take profit |
| `SLIPPAGE` | 0 | Disebut sebagai keterbatasan |

## 4. Pemilihan 8 Saham

**Sumber:** daftar sektor *Non-Energy Minerals* Indonesia di TradingView (diakses 10 Desember 2026). Ini sumber yang sama dengan klaim ukuran sektor di latar belakang proposal. Data harga tetap dari Yahoo Finance (`yfinance`).

**Kriteria:**
1. Termasuk sektor Non-Energy Minerals menurut TradingView.
2. Memiliki data harian lengkap sejak Januari 2020, sehingga semua saham punya periode training, evaluation, dan backtesting yang sama.
3. Bisnis utamanya mineral atau material.
4. Diambil 8 saham dengan kapitalisasi pasar terbesar yang memenuhi kriteria 1–3.

**Daftar final:**

| No | Kode | Perusahaan | Mkt cap (TradingView) |
|---|---|---|---|
| 1 | ANTM | PT Aneka Tambang (Persero) Tbk | 66,3 T |
| 2 | BRPT | PT Barito Pacific Tbk | 64,3 T |
| 3 | MDKA | PT Merdeka Copper Gold Tbk | 49,3 T |
| 4 | BRMS | PT Bumi Resources Minerals Tbk | 43,1 T |
| 5 | INCO | PT Vale Indonesia Tbk | 37,6 T |
| 6 | TINS | PT Timah (Persero) Tbk | 24,1 T |
| 7 | INTP | PT Indocement Tunggal Prakarsa Tbk | 21,4 T |
| 8 | PSAB | PT J Resources Asia Pasifik Tbk | 10,9 T |

**Dikeluarkan (dicatat di bagian keterbatasan artikel):**
- AMMN, EMAS, NCKL, MBMA, CUAN, ARCI, CMNT: listing setelah Januari 2020.
- DSNG: bisnis utama kelapa sawit, bukan mineral.

## 5. Alur Pipeline

```
 Data → Fitur → Label → Split → Seleksi Fitur → Training & Tuning
   → Evaluasi Klasifikasi → Backtesting → Analisis Sensitivitas
```

### Tahap 1 — Pengumpulan & Pembersihan Data (`data_loader.py`)
- Unduh OHLCV harian per ticker dengan `yf.download(..., interval="1d", auto_adjust=AUTO_ADJUST, multi_level_index=False, progress=False)`.
- Periksa missing values dan hapus baris dengan harga kosong. Buang juga baris dengan volume 0 (hari tanpa perdagangan) jika ada.
- **Output:** `outputs/data/raw_{ticker}.csv`
- **Tabel artikel:** daftar saham, serta tanggal awal, tanggal akhir, dan jumlah observasi per saham.

### Tahap 2 — Fitur Teknikal (`features.py`)
Dihitung per saham dengan `pandas_ta`:

| Kelompok | Indikator |
|---|---|
| Tren | `EMA_20`, `SMA_20`, `ADX_14` |
| Momentum | `RSI_14`, `CCI_20`, `ROC_5` |
| Volatilitas | `BB_WIDTH`, `ATR_14`, `NATR_14` |
| Volume | `OBV`, `VOL_CHANGE` (persentase perubahan volume) |

**Representasi ke model.** Indikator tetap 11 di atas, tetapi yang nilainya mengikuti level harga atau bersifat kumulatif dibuat relatif supaya stasioner:

| Indikator | Nilai yang masuk ke model |
|---|---|
| EMA_20, SMA_20 | `(Close / MA − 1) × 100`, jarak harga terhadap moving average (%) |
| ATR_14 | z-score bergulir 60 hari (dinormalisasi dengan Close akan identik dengan NATR_14) |
| OBV | z-score bergulir 60 hari |
| Lainnya | apa adanya (sudah berupa rasio atau berskala tetap) |

Alasannya: pada run pertama, nilai mentah EMA_20 dan OBV di periode backtesting **100% berada di luar rentang training**, karena harga naik jauh dari 2020 ke 2026. Akibatnya RF memprediksi Sell terus dan beberapa saham tidak punya transaksi sama sekali. Setelah dibuat relatif, nilai di luar rentang tinggal sekitar 0–5% per fitur (lihat `outputs/tables/cek_rentang_fitur.csv`).

> 🔒 **Daftar indikator dikunci sesuai proposal (11 indikator di atas).** Jangan menambah indikator lain (misalnya MACD, BB_UPPER/BB_LOWER, Stochastic, dan sebagainya), walaupun dipakai di artikel contoh.

- Semua indikator hanya memakai data sampai hari ke-t (tidak melihat masa depan).
- Baris awal yang masih NaN karena warm-up indikator dibuang.
- **Output:** `outputs/data/features_{ticker}.csv`
- **Artikel:** rumus tiap indikator ditulis di bagian metodologi.

### Tahap 3 — Pelabelan (`labeling.py`)
```
ret_fwd = Close[t+h] / Close[t] - 1
Buy  (1)  jika ret_fwd >= BUY_TH
Sell (0)  jika ret_fwd <= SELL_TH
Neutral   di antaranya  → dibuang dari training/evaluation klasifikasi
```
- `h` hari terakhir tidak punya label (NaN), jadi dibuang dari data klasifikasi.
- Neutral **tetap dihitung dan dilaporkan**.
- **Tabel artikel:** distribusi kelas per saham (total baris, baris valid, Buy, Sell, Neutral).

### Tahap 4 — Split Kronologis + Purging Gap (`splitting.py`)
- Split dilakukan pada **timeline penuh** per saham (sebelum Neutral dibuang): training sampai sekitar 70%, evaluation sampai sekitar 90%, sisanya backtesting.
- Ada **5 baris gap** antara training dan evaluation, serta antara evaluation dan backtesting. Baris gap tidak dipakai di mana pun.
- Training dan evaluation hanya berisi Buy/Sell. Backtesting memakai **timeline penuh** supaya model memberi sinyal setiap hari.
- **Tabel artikel:** jumlah baris training / evaluation / backtesting per saham.

### Tahap 5 — Seleksi Fitur (`feature_selection.py`)
- Hanya memakai **data training**.
- Untuk setiap saham, hitung `|Spearman(fitur, label)|` untuk tiap indikator, lalu pilih 1 fitur terbaik per kelompok, sehingga ada 4 fitur.
- **Keputusan desain (wajib dipilih dan ditulis di artikel):**
  - **Opsi A — per saham:** tiap saham memakai 4 fitur pilihannya sendiri (sesuai Haryono dkk., 2025).
  - **Opsi B — global:** hitung frekuensi fitur terpilih di semua saham, lalu ambil yang paling sering per kelompok sebagai fitur final untuk semua saham (seperti artikel contoh).
- **Output:** `outputs/tables/feature_selection.csv`
- **Tabel artikel:** frekuensi fitur terpilih.

### Tahap 6 — Training & Hyperparameter Tuning (`models.py`)
Model dilatih **terpisah per saham**. Tuning memakai `GridSearchCV(cv=TimeSeriesSplit(n_splits=5, gap=5), scoring="balanced_accuracy")` pada data training saja.

> **Kenapa balanced accuracy, bukan accuracy?** Pada run dengan `scoring="accuracy"`, MLP di beberapa saham (BRMS, INCO, TINS, BRPT) selalu memprediksi Sell (recall ≈ 0). Itu "aman" karena Sell sedikit lebih banyak. RF terlindungi oleh `class_weight="balanced"`, sedangkan MLP tidak punya parameter itu. Dengan balanced accuracy, kedua model dituning dengan kriteria yang sama dan tidak bisa menang hanya dengan menebak kelas mayoritas.

**Random Forest** (tanpa scaling, karena model berbasis pohon):

| Hyperparameter | Nilai |
|---|---|
| `n_estimators` | 100, 150, 200 |
| `criterion` | gini, entropy |
| `max_depth` | 3, 5, 7, 9 |
| `min_samples_split` | 2, 4, 6 |
| `min_samples_leaf` | 1, 2, 3 |
| `max_features` | sqrt, log2 |
| `class_weight` | balanced, balanced_subsample |

**Multilayer Perceptron**, dengan `Pipeline([("scaler", StandardScaler()), ("mlp", MLPClassifier(...))])`:

| Hyperparameter | Nilai |
|---|---|
| `hidden_layer_sizes` | (16,), (32,), (32, 16), (64, 32) |
| `activation` | relu, tanh |
| `alpha` | 1e-4, 1e-3, 1e-2 |
| `learning_rate_init` | 1e-3, 1e-2 |
| tetap | `solver="adam"`, `max_iter=1000`, `early_stopping=True`, `random_state=42` |

> ⚠️ **Scaler wajib berada di dalam `Pipeline`.** Dengan begitu `StandardScaler` hanya di-fit pada fold training di setiap split CV, dan pada data training saat fit final. Kalau scaler di-fit di luar pipeline pada seluruh data, terjadi **data leakage**.
>
> MLP tidak punya `class_weight`. Ketidakseimbangan kelas dibahas lewat balanced accuracy dan baseline.

- **Output:** `outputs/models/best_params.json`
- **Tabel artikel:** ruang grid dan hyperparameter terbaik per saham per model.

### Tahap 7 — Evaluasi Klasifikasi (`evaluation.py`)
Pada data **evaluation**, Buy dipakai sebagai kelas positif:
- Confusion matrix, accuracy, balanced accuracy, precision, recall, F1-score.
- **Majority-class baseline** = proporsi kelas terbanyak di data evaluation.
- **Output:** `outputs/tables/classification.csv`, `outputs/figures/accuracy_rf_vs_mlp.png`, dan confusion matrix per saham.

### Tahap 8 — Backtesting (`backtest.py`)
Pada periode **backtesting** (timeline penuh):
1. Model memprediksi sinyal setiap hari.
2. **Sinyal digeser 1 hari** (`shift(1)`), sehingga keputusan di hari t dieksekusi di hari t+1.
3. Buy membuka posisi long jika sedang flat. Sell menutup posisi.
4. Backtest dijalankan dengan `vbt.Portfolio.from_signals(close, entries, exits, init_cash, size=0.95, size_type="percent", fees=0.0025, sl_stop=0.04, tp_stop=0.08, freq="1D")`.
5. Posisi yang masih terbuka di akhir periode ditutup di harga close terakhir.
6. Buy & Hold dihitung pada periode backtesting yang sama.

- **Metrik:** total return, Buy & Hold return, max drawdown, win rate, total trades, Sharpe ratio.
- **Output:** `outputs/tables/backtest.csv`, kurva ekuitas per saham (`outputs/figures/equity_{ticker}.png`), dan grafik harga indeks basis 100 untuk 8 saham.

### Tahap 9 — Analisis Sensitivitas OFAT (`sensitivity.py`)
Satu parameter diubah per skenario, sementara yang lain tetap di nilai dasar.

| Skenario | Buy | Sell | Horizon | Fee | Perlu retrain? |
|---|---|---|---|---|---|
| Baseline | +1,00% | −0,50% | 5 | 0,25% | — |
| Threshold rendah | +0,75% | −0,375% | 5 | 0,25% | Ya (label berubah) |
| Threshold tinggi | +1,50% | −0,75% | 5 | 0,25% | Ya |
| Fee rendah | +1,00% | −0,50% | 5 | 0,15% | Tidak (backtest saja) |
| Fee tinggi | +1,00% | −0,50% | 5 | 0,35% | Tidak |
| Horizon pendek | +1,00% | −0,50% | 3 | 0,25% | Ya (gap ikut = 3) |
| Horizon panjang | +1,00% | −0,50% | 10 | 0,25% | Ya (gap ikut = 10) |

- Fitur final dan hyperparameter terbaik diambil dari baseline (tidak di-tuning ulang).
- **Output:** `outputs/tables/sensitivity.csv` (mean accuracy, mean balanced accuracy, dan mean return per skenario per model).

### Tahap 10 — Visualisasi Sinyal & Daftar Transaksi
Menampilkan apa yang sebenarnya dilakukan model di periode backtesting:
- `outputs/figures/sinyal/sinyal_{KODE}.png`: harga dengan ▲ beli dan ▼ jual, RF di atas dan MLP di bawah, satu file per saham.
- `outputs/figures/sinyal_semua_saham.png`: ringkasan 8 saham × 2 model (untuk lampiran).
- `outputs/tables/daftar_transaksi.csv`: setiap transaksi (tanggal, harga masuk dan keluar, hari ditahan, return, PnL, alasan keluar: Sinyal Sell / Take Profit / Stop Loss / Akhir Periode).
- `outputs/tables/sinyal_harian.csv`: prediksi Buy/Sell setiap hari.
- `outputs/tables/ringkasan_alasan_keluar.csv` dan `proporsi_sinyal_buy.csv`.

> Stop loss dan take profit dicek pada **harga penutupan** (data harian), sehingga kerugian aktual bisa melewati 4%. Rata-rata transaksi yang kena stop loss rugi sekitar 7–7,5%. Ini perlu disebut di bagian keterbatasan.

## 6. Cara Menjalankan

Buka `AiTrad_Pipeline.ipynb` di VS Code/Jupyter dengan interpreter `.venv`, lalu **Run All**. Atau jalankan dari terminal:

```powershell
.venv\Scripts\python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 --ExecutePreprocessor.kernel_name=aitrad AiTrad_Pipeline.ipynb
```

Kernel `aitrad` didaftarkan sekali di dalam `.venv`:

```powershell
.venv\Scripts\python -m ipykernel install --prefix .venv --name aitrad --display-name "Python (AiTrad .venv)"
```

> Pakai `python -m nbconvert`, **bukan** `python -m jupyter nbconvert`. Perintah kedua bisa memanggil `jupyter-nbconvert` global, sehingga notebook berjalan di Python global, bukan di `.venv`.

Notebook menjalankan tahap 1–9 berurutan untuk semua ticker, lalu menyimpan semua tabel dan grafik ke `outputs/`.

> Catatan instalasi: `vectorbt` belum kompatibel dengan `plotly` 6/7, jadi `requirements.txt` mengunci `plotly<6`.

## 7. Checklist Anti-Leakage

- [ ] Indikator (termasuk z-score bergulir) hanya memakai data sampai hari t.
- [ ] Fitur level harga dan kumulatif sudah dibuat relatif (cek `cek_rentang_fitur.csv`).
- [ ] Split kronologis tanpa shuffle.
- [ ] Ada purging gap = horizon di antara periode.
- [ ] Seleksi fitur hanya di data training.
- [ ] `StandardScaler` berada di dalam `Pipeline`.
- [ ] `TimeSeriesSplit` memakai `gap` = horizon.
- [ ] Sinyal digeser 1 hari sebelum eksekusi.
- [ ] Data evaluation dan backtesting tidak pernah dipakai untuk tuning.

## 8. Urutan Pengerjaan yang Disarankan

1. Atur parameter di sel **Konfigurasi** notebook (8 ticker sudah final, lihat bagian 4).
2. Kerjakan tahap 1–3, lalu cek distribusi label (jangan sampai terlalu timpang).
3. Kerjakan tahap 4–5, lalu cek jumlah data per split dan fitur yang terpilih.
4. Kerjakan tahap 6–7 untuk **satu saham dulu**, lalu cek apakah MLP konvergen dan metriknya masuk akal.
5. Kerjakan tahap 8 untuk satu saham, lalu bandingkan visual sinyal dengan kurva ekuitas.
6. Jalankan untuk semua saham.
7. Kerjakan tahap 9.
8. Rapikan tabel dan grafik untuk artikel.
