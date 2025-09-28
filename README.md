# Employee Lateness Clustering Analysis

Proyek ini bertujuan untuk menganalisis pola keterlambatan karyawan menggunakan metode **K-Means Clustering**. Dataset berasal dari data absensi karyawan yang mencakup jam masuk, divisi/jabatan, dan informasi keterlambatan.

## 📂 Isi Project
- **Data Preprocessing**
  - Konversi jam masuk ke format datetime
  - Perhitungan `Menit Terlambat` terhadap jam masuk standar (07:30)
  - Agregasi `Jumlah Karyawan` per nilai keterlambatan
- **K-Means Clustering**
  - Penentuan cluster berdasarkan fitur `Menit Terlambat` dan `Jumlah Karyawan`
  - Visualisasi scatter plot dengan centroid
  - Evaluasi dengan **Inertia** (Elbow Method) dan **Silhouette Score**
- **Heatmap Analysis**
  - Distribusi keterlambatan per divisi/jabatan dalam tiap cluster
  - Membandingkan perilaku antar divisi

## 📊 Tools & Library
- Python 3.x
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## 📈 Hasil Utama
- Terdapat **3 cluster utama**:
  1. **Cluster 1 (Biru):** Karyawan dengan kecenderungan datang terlambat.
  2. **Cluster 2 (Merah):** Karyawan yang datang jauh lebih awal.
  3. **Cluster 3 (Ungu):** Karyawan yang datang sedikit lebih awal.
- Divisi **Sekretaris Perusahaan** memiliki tingkat keterlambatan tertinggi pada semua cluster.
- **Silhouette Score (k=3) ≈ 0.56** menunjukkan struktur klaster cukup baik.

## 🚀 Cara Menjalankan
1. Clone repository ini:
   ```bash
   git clone https://github.com/USERNAME/kmeans-employee-clustering.git
