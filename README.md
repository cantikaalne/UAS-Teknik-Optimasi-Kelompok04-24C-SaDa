### **UAS Teknik Optimasi – Kelompok 04**

# Analisis Persoalan Penugasan pada JNE Express untuk Minimasi Ongkos Kirim Antar Kota Menggunakan Metode Hungarian

### Anggota Kelompok
- Cantika Latifatul Nur Ella (24031554023)
- Sofia Dwi Kinasih (24031554079)
- Fajria Rasmi Ridha Rumkel (24031554191)

**Program Studi Sains Data, FMIPA, Universitas Negeri Surabaya**

---

### Daftar File
1. `UAS_TO_Kelompok04.pdf` — *Mini Journal Review*.
2. `UAS_TO_Kelompok04.ipynb` — Implementasi Python untuk verifikasi Skenario 1, pengembangan Big-M Skenario 2, serta visualisasi *heatmap*.
3. `UAS_TO_Kelompok04.xlsx` — Perhitungan manual Metode Hungarian dengan Excel (matriks biaya awal, reduksi baris/kolom, dan ringkasan hasil kedua skenario).

---

## 1. Deskripsi Singkat Permasalahan
Repositori ini memuat kajian, verifikasi komputasional, dan pengembangan model ***Assignment Problem*** menggunakan Metode Hungarian untuk meminimalkan total ongkos kirim layanan **JNE Trucking (JTR)** paket seberat **10 kg** pada enam kota besar di Indonesia (**Jakarta, Medan, Banjarmasin, Makassar, Denpasar, dan Jayapura**) berdasarkan data tarif situs resmi JNE bulan Oktober 2025 (mengacu pada artikel Khairani *et al.*, 2025).

Permasalahan dimodelkan sebagai matriks biaya persegi seimbang berukuran 6 × 6 dengan aturan penugasan satu-ke-satu (*one-to-one*), di mana setiap kota asal hanya melayani tepat satu kota tujuan dan setiap kota tujuan hanya menerima kiriman dari tepat satu kota asal. Penyelesaian dilakukan melalui perhitungan manual Metode Hungarian, perbandingan dengan LINDO (hasil artikel), serta implementasi Python (`scipy.optimize.linear_sum_assignment`) pada dua skenario:
1. **Skenario 1 (Replikasi Model Artikel):** Mengizinkan pengiriman ke kota yang sama (rute intra-kota, <i>i</i> = <i>j</i>) untuk memverifikasi kesesuaian solusi manual Metode Hungarian dan LINDO.
2. **Skenario 2 (Pengembangan Murni Antar-Kota):** Menambahkan kendala larangan rute intra-kota (<i>x</i><sub><i>ii</i></sub> = 0) melalui teknik **penalti Big-M** (<i>M</i> = 10<sup>9</sup>) agar solusi optimal benar-benar merepresentasikan distribusi pengiriman lintas kota/pulau.

---

## 2. Formulasi dan Parameter Model

### A. Parameter Model

| Parameter | Keterangan |
| :--- | :--- |
| **Orde Matriks** (<i>n</i> × <i>n</i>) | 6 × 6 |
| **Indeks Kota Asal & Tujuan** (<i>i, j</i>) | <i>i, j</i> ∈ {1, 2, 3, 4, 5, 6} berturut-turut mewakili: (1) Jakarta, (2) Medan, (3) Banjarmasin, (4) Makassar, (5) Denpasar, (6) Jayapura |
| **Tarif Pengiriman** (<i>c</i><sub><i>ij</i></sub>) | Biaya pengiriman layanan JTR 10 kg dari kota asal <i>i</i> ke kota tujuan <i>j</i> (satuan Rupiah) |
| **Konstanta Penalti Big-M** (<i>M</i>) | <i>M</i> = 10<sup>9</sup> (khusus elemen diagonal utama <i>i</i> = <i>j</i> pada Skenario 2 untuk mengeliminasi rute intra-kota secara aman tanpa *overflow* numerik) |
| **Pemecahan Komputasi** | `scipy.optimize.linear_sum_assignment` (Python) |

**Matriks Parameter Biaya <i>c</i><sub><i>ij</i></sub> (dalam Rupiah):**

| Asal / Tujuan | Jakarta | Medan | Banjarmasin | Makassar | Denpasar | Jayapura |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Jakarta** | 40.000 | 75.000 | 130.000 | 160.000 | 85.000 | 260.000 |
| **Medan** | 105.000 | 50.000 | 270.000 | 280.000 | 165.000 | 340.000 |
| **Banjarmasin** | 170.000 | 265.000 | 40.000 | 220.000 | 175.000 | 300.000 |
| **Makassar** | 170.000 | 220.000 | 160.000 | 65.000 | 135.000 | 315.000 |
| **Denpasar** | 95.000 | 130.000 | 135.000 | 150.000 | 40.000 | 205.000 |
| **Jayapura** | 460.000 | 435.000 | 480.000 | 340.000 | 550.000 | 115.000 |

### B. Variabel Keputusan (36 Variabel Biner)

> <i>x</i><sub><i>ij</i></sub> = 1, jika kota asal <i>i</i> ditugaskan mengirim ke kota tujuan <i>j</i><br>
> <i>x</i><sub><i>ij</i></sub> = 0, jika tidak ditugaskan

### C. Fungsi Tujuan

**Skenario 1 (Model Asli Artikel):**

> Minimize <i>Z</i> = ∑<sub><i>i</i>=1</sub><sup>6</sup> ∑<sub><i>j</i>=1</sub><sup>6</sup> <i>c</i><sub><i>ij</i></sub> <i>x</i><sub><i>ij</i></sub>

**Skenario 2 (Pengembangan Antar-Kota dengan Penalti Big-M):**

> Minimize <i>Z</i> = ∑<sub><i>i</i>=1</sub><sup>6</sup> ∑<sub><i>j</i>=1</sub><sup>6</sup> <i>c'</i><sub><i>ij</i></sub> <i>x</i><sub><i>ij</i></sub><br>
> dengan:<br>
> • <i>c'</i><sub><i>ij</i></sub> = <i>M</i> = 10<sup>9</sup>, untuk <i>i</i> = <i>j</i><br>
> • <i>c'</i><sub><i>ij</i></sub> = <i>c</i><sub><i>ij</i></sub>, untuk <i>i</i> ≠ <i>j</i>

### D. Kendala Model

**1. Kendala Kota Asal (6 persamaan)** — setiap kota asal hanya mengirim ke tepat satu kota tujuan:

> ∑<sub><i>j</i>=1</sub><sup>6</sup> <i>x</i><sub><i>ij</i></sub> = 1, &emsp; ∀ <i>i</i> ∈ {1, 2, 3, 4, 5, 6}

**2. Kendala Kota Tujuan (6 persamaan)** — setiap kota tujuan hanya menerima kiriman dari tepat satu kota asal:

> ∑<sub><i>i</i>=1</sub><sup>6</sup> <i>x</i><sub><i>ij</i></sub> = 1, &emsp; ∀ <i>j</i> ∈ {1, 2, 3, 4, 5, 6}

**3. Kendala Biner:**

> <i>x</i><sub><i>ij</i></sub> ∈ {0, 1}, &emsp; ∀ <i>i, j</i> ∈ {1, 2, 3, 4, 5, 6}

**4. Kendala Tambahan Khusus Skenario 2 (6 persamaan larangan intra-kota, total 18 kendala):**

> <i>x</i><sub><i>ii</i></sub> = 0, &emsp; ∀ <i>i</i> ∈ {1, 2, 3, 4, 5, 6}

---

## 3. Ringkasan Hasil Optimasi

| Kota Asal | Skenario 1: Artikel / Replikasi (Manual, LINDO, Python) | Skenario 2: Pengembangan Big-M Antar-Kota (Python) |
| :--- | :--- | :--- |
| **Jakarta** | Jakarta (Rp40.000) | Medan (Rp75.000) |
| **Medan** | Medan (Rp50.000) | Jakarta (Rp105.000) |
| **Banjarmasin** | Banjarmasin (Rp40.000) | Denpasar (Rp175.000) |
| **Makassar** | Makassar (Rp65.000) | Banjarmasin (Rp160.000) |
| **Denpasar** | Denpasar (Rp40.000) | Jayapura (Rp205.000) |
| **Jayapura** | Jayapura (Rp115.000) | Makassar (Rp340.000) |
| **Total Biaya Minimum** | **Rp350.000** | **Rp1.060.000** *(+Rp710.000)* |

---

## Referensi Utama
N. Khairani, M. S. Nazahra, K. Aqilah, and T. G. O. Simanjuntak, "Analisis persoalan penugasan pada JNE Express untuk minimasi ongkos kirim antar kota menggunakan metode Hungarian," *Buana Matematika: Jurnal Ilmiah Matematika dan Pendidikan Matematika*, vol. 15, no. 2, pp. 99–114, 2025. https://jurnal.unipasby.ac.id/buana_matematika/article/view/10814/6561
