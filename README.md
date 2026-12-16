# 📊 Analisis Performa Penjualan, Profitabilitas Varian, dan Klasifikasi Perputaran Stok Produk Ritel Kosmetik

Proyek **Data Visualization & Business Intelligence** untuk memetakan struktur pendapatan, daya beli konsumen, tren penjualan bulanan, serta klasifikasi perputaran stok (*Fast, Medium, Slow Moving*) pada toko ritel kosmetik.

**Disusun oleh:** Muhammad Rizky Akbar (`2410817210016`)  
**Mata Kuliah:** Visualisasi Data — Teknologi Informasi, Universitas Lambung Mangkurat (2026)

---

## 1. Problem & Urgensi
Toko ritel kecantikan mengelola ribuan transaksi dan ratusan SKU (*Stock Keeping Unit*) dengan berbagai merek serta varian. Pengelolaan berbasis tabel mentah menyulitkan pemilik usaha dalam menjawab tiga masalah utama:
1. Belum terlihatnya proporsi penguasaan pasar tiap merek dan produk penopang utama omzet harian.
2. Belum terpetakannya daya beli konsumen berdasarkan segmentasi kelas harga (*Ekonomis, Menengah, Premium*) untuk efisiensi alokasi modal.
3. Sulitnya memantau tren penjualan bulanan serta mengklasifikasikan produk **Laris** (*Fast Moving*), **Sedang** (*Medium Moving*), dan **Macet** (*Slow Moving*) untuk mencegah *out of stock* maupun *dead stock*.

---

## 2. Dataset
* **Sumber Data:** Data primer catatan penjualan harian toko ritel kosmetik.
* **Periode:** Februari 2026 – April 2026 (3 bulan).
* **Volume Data:** `2.724` baris transaksi bersih | `437` SKU aktif | `7` merek utama.
* **Atribut Utama:** `Periode`, `Product`, `Varian`, `Group` (Merek), `QTY Sold`, dan `Total Sales`.
* **Atribut Turunan (*Calculated Fields* di Tableau):**
  * `Unit Price` (`Total Sales / QTY Sold`)
  * `Kelas Harga` (*Ekonomis* `<Rp100rb`, *Menengah* `Rp100rb–Rp200rb`, *Premium* `>Rp200rb`)
  * `Status Stok` (*Laris*, *Sedang*, *Macet*)

---

## 3. Tools yang Digunakan
* **Microsoft Excel** — *Data cleaning* (penghapusan nilai *null*/duplikasi, standardisasi nama merek, dan validasi tipe data).
* **Tableau Public** — Pembuatan *Calculated Field*, lima visualisasi inti, dan *interactive dashboard*.
* **Canva / PowerPoint** — Perancangan **Poster Data Story A3**.

---

## 4. Dashboard Final & Poster A3

### Dashboard Interaktif (Tableau)
![Dashboard Final Tableau](assets/Dashboard_Final.png)

**Ringkasan KPI (Februari – April 2026):**
| Indikator KPI | Nilai Aktual |
| :--- | :--- |
| **Total Pendapatan (Omzet)** | **Rp2.889.592.045** (Rp2,89 Miliar) |
| **Total Produk Terjual** | **28.703 Unit (Pcs)** |
| **Produk Aktif Terjual** | **437 SKU** |
| **Rata-Rata Harga per Unit** | **Rp100.672** |

### Poster Data Story A3
![Poster Data Story A3](assets/Poster_Visdat_Final.png)

---

## 5. Key Insights (`WHAT → WHY → SO WHAT → NOW WHAT`)

1. **Ketergantungan Tinggi pada 2 Merek Utama (71,10% Omzet)**
   * **What:** Skintific (`48,99%` / Rp1,42 M) dan Wardah (`22,11%` / Rp638,83 Jt) menguasai `71,10%` total omzet, sedangkan 5 merek lain berbagi sisa `28,90%`.
   * **Why:** Tingginya *brand awareness* dan *repeat order* pada lini *skincare* harian.
   * **So What:** Risiko konsentrasi tinggi; kekosongan stok sesaat akan langsung menurunkan omzet harian secara tajam.
   * **Now What:** Terapkan *safety stock* ketat dengan *reorder* otomatis saat stok tersisa `20%`.

2. **Kelas Harga Menengah Sebagai Tulang Punggung (*The Sweet Spot*)**
   * **What:** Kelas Menengah (`Rp100rb–Rp200rb`) menyumbang `63,70%` omzet (`13.125 pcs`), Ekonomis (`<Rp100rb`) unggul volume (`14.889 pcs` / `30,26%` omzet), dan Premium (`>Rp200rb`) hanya `6,04%` (`689 pcs`).
   * **Why:** Konsumen memprioritaskan keseimbangan kualitas bahan aktif dan harga terjangkau (rata-rata harga unit `Rp100.672`).
   * **So What:** Belanja berlebih di segmen `>Rp200rb` berisiko tinggi menimbulkan modal macet.
   * **Now What:** Alokasikan `60–70%` modal belanja ke segmen Menengah dan tahan penambahan varian baru `>Rp200rb`.

3. **Dominasi 10 Produk Unggulan (*Hero Products*)**
   * **What:** `7 dari 10` produk terlaris berasal dari Skintific, dengan Top 3 (*5X Ceramide Moisture Gel* `Rp100,33 Jt`, *MYB Super Stay Lip Matte Ink* `Rp96,51 Jt`, *Cover Glow Cushion* `Rp95,99 Jt`) mencetak omzet hampir 2x lipat peringkat 4 ke bawah.
   * **Why:** Produk kebutuhan harian yang cepat habis (*consumables*) dengan tingkat pembelian ulang tinggi.
   * **So What:** Menjadi motor utama arus kas sekaligus peluang *cross-selling* antara *skincare* dan *lip product*.
   * **Now What:** Prioritaskan *restock* mingguan Top 10 SKU dan jadikan Top 3 jangkar paket *bundling*.

4. **Lonjakan Penjualan Bulanan pada Maret 2026 (+61,13%)**
   * **What:** Omzet naik dari `Rp781,04 Jt` (Februari) ke `Rp1,26 M` (Maret, `+61,13%`), lalu terkoreksi ke `Rp850,07 Jt` (April, `-32,45%`).
   * **Why:** Karakteristik pasar kosmetik yang sangat dipengaruhi faktor musiman (*seasonal demand*) dan momentum promo.
   * **So What:** Risiko *lost sales* saat puncak permintaan dan *overstock* di bulan pasca-puncak.
   * **Now What:** Siapkan *buffer stock* 2–3 minggu sebelum periode puncak dan jalankan promo retensi di bulan normal.

5. **Dominasi Produk Laris vs Keberadaan Stok Macet (*Slow Moving*)**
   * **What:** Mayoritas SKU berstatus **Laris** (`290–303 SKU/bulan`; `295 SKU` di April), **Sedang** (`60–76 SKU`; `60 SKU` di April), dan **Macet** (`12–22 SKU/bulan`; `~18 SKU` di April).
   * **Why:** Sebagian varian warna/ukuran memiliki permintaan jauh lebih rendah dibanding produk inti.
   * **So What:** Penumpukan SKU Macet mengikat modal kerja dan berisiko kedaluwarsa.
   * **Now What:** Lakukan promo *flush out* / *bundling* bulanan untuk SKU Macet serta pertimbangkan *delisting* bila tidak bergerak >90 hari.

---

## 6. Rekomendasi Aksi Bisnis
* **Alokasi Modal:** Fokuskan **60–70%** anggaran pengadaan pada rentang harga `Rp100rb–Rp200rb` dan tahan belanja varian `>Rp200rb`.
* **Safety Stock Ketat:** Pasang ambang *reorder* otomatis untuk **Skintific & Wardah** agar tidak pernah *out of stock*.
* **Restock & Bundling:** Jadwalkan *restock* mingguan untuk **Top 10 SKU** dan paketkan produk terlaris dengan **12–22 SKU Macet**.
* **Antisipasi Musiman:** Tambahkan *buffer stock* menjelang puncak permintaan bulanan.

---

## 7. Struktur Repositori
```text
├── README.md
├── data/
│   └── data_transaksi_kosmetik_sample.csv
├── dashboard/
│   └── Visualisasi_Kosmetik_Final.twbx
└── assets/
    ├── dashboard_final.png
    └── poster_a3.png
