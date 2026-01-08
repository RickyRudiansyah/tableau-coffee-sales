# ☕ Coffee Sales Analysis – Tableau Dashboard

## 📊 Gambaran Proyek
Project ini merupakan analisis data penjualan coffee shop yang bertujuan untuk
menghasilkan insight bisnis melalui **data cleaning**, **data analysis**, dan
**visualisasi interaktif menggunakan Tableau**.

Analisis difokuskan pada:
- Performa pendapatan
- Produk terlaris
- Pola penjualan berdasarkan waktu
- Dampak data cleaning terhadap kualitas analisis

Project ini dibuat sebagai **portfolio Data Analyst** dan bagian dari seleksi **IT Division**.

---

## 🧹 Ringkasan Data Cleaning
| Keterangan | Nilai |
|-----------|------|
| Data Awal | 5.000 baris |
| Data Bersih | 4.948 baris |
| Data Dihapus | 52 baris (1,04%) |
| Data Diperbaiki | 429 baris |
| Retensi Data | 98,96% |

### Proses Cleaning yang Dilakukan:
- Menghapus transaksi tidak valid & test data
- Memperbaiki nilai pembayaran yang tidak sesuai
- Menyesuaikan kolom `Time_of_Day` berdasarkan `hour_of_day`
- Memperbaiki kesalahan `Weekday` berdasarkan kolom `Date`
- Menghapus transaksi di luar jam operasional
- Menstandarkan nilai bulan (`Month_name`)

---

## 🧠 Feature Engineering
Kolom **`size` (Small, Medium, Large)** ditambahkan pada tahap data cleaning.

> Kolom ini **tidak tersedia di dataset asli**, namun dibuat untuk:
- Mendukung analisis distribusi ukuran cup
- Menganalisis kontribusi revenue berdasarkan size
- Digunakan pada visualisasi Tableau

Penambahan fitur ini merupakan bagian dari **analytical decision**, bukan kesalahan data.

---

## 📈 Insight Dashboard
Dashboard Tableau menampilkan beberapa insight utama:
- **Total Revenue & Average Order Value**
- **Produk Terlaris**
- **Distribusi Transaksi Berdasarkan Waktu (Morning / Afternoon / Night)**
- **Tren Transaksi per Jam**
- **Distribusi Penjualan Berdasarkan Ukuran Cup**
- **Ringkasan Dampak Data Cleaning**

---

## 📂 Struktur Folder
tableau-coffee-sales/
├── data/
│ ├── raw/ # Dataset asli
│ └── clean/ # Dataset setelah cleaning
├── cleaning/
│ ├── Coffee Sales Data Cleaning.ipynb
│ ├── Coffee_Sales_CLEAN.csv
│ └── Coffee_Sales_CLEAN_WITH_SIZE.csv
├── screenshots/ # Screenshot dashboard & analisis
├── tableau/ # File Tableau (.twbx)
└── README.md


---

## 🛠 Tools & Teknologi
- **Python (Pandas)** – Data Cleaning & Feature Engineering
- **Tableau** – Data Visualization & Dashboard
- **Git & GitHub** – Version Control & Portfolio

---

## 👤 Author
**Ricky Rudiansyah**  
Portfolio Project – Data Analyst
