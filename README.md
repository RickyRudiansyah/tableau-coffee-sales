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

Project ini dibuat sebagai **portfolio Data Analyst** 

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
## 📸 Preview Dashboard & Analisis (Screenshots)

### 01) Dashboard Overview
![Dashboard Overview](screenshots/01_dashboard_overview.png)

### 02) Product Performance
![Product Performance](screenshots/02_product_performance.png)

### 03) Time Analysis
![Time Analysis](screenshots/03_time_analysis.png)

### 03b) Time of Day (Pie)
![Time of Day Pie](screenshots/03b_timeofday_pie.png)

### 04) Data Cleaning Summary
![Data Cleaning Summary](screenshots/04_data_cleaning_summary.png)

### 05) Size Distribution
![Size Distribution](screenshots/05_size_distribution.png)


## 📈 Insight Dashboard
Dashboard Tableau menampilkan beberapa insight utama:
- **Total Revenue & Average Order Value**
- **Produk Terlaris**
- **Distribusi Transaksi Berdasarkan Waktu (Morning / Afternoon / Night)**
- **Tren Transaksi per Jam**
- **Distribusi Penjualan Berdasarkan Ukuran Cup**
- **Ringkasan Dampak Data Cleaning**

---
## 🛠 Tools & Teknologi
- **Python (Pandas)** – Data Cleaning & Feature Engineering
- **Tableau** – Data Visualization & Dashboard
- **Git & GitHub** – Version Control & Portfolio

---

## 👤 Author
**Ricky Rudiansyah**  
Portfolio Project – Data Analyst
