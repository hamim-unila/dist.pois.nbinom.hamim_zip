# dist.pois.nbinom.hamim_zip
Paket **dist.pois.nbinom.hamim** ini dibuat untuk tujuan perkuliahan dalam analisis distribusi Poisson dan Binomial Negatif pada data hitungan, dengan prosedur pooling kelas sesuai literatur (misalnya Ludwig &amp;  Reynolds, 1988). Paket ini masih tahap pengembangan dan belum tersedia di CRAN. Dibagikan dalam berkas biner (.zip) untuk Windows. Paket ini mendukung *preview* dan *uji kesesuaian* (*goodness-of-fit*, GOF) distribusi **Poisson** dan **Negative Binomial** terhadap data cacah (discrete count).  Paket ini juga mendukung penggabungan otomatis (*auto pooling*) serta beberapa metode estimasi untuk distribusi NegBin (MLE, direct-k, manual, log-iterative).
---
## 📦 Cara Instalasi (Windows, dari file ZIP)
> Pastikan Anda sudah mengunduh file ZIP paket `dist.pois.nbinom.hamim_0.1.0.zip` dari halaman **Releases** repo ini.
---
### 1️⃣ Memastikan paket dependensi tersedia
Jalankan kode berikut di R / RStudio.  
Kode ini akan memeriksa dan menginstal **MASS** dan **ggplot2** jika belum ada.
```r
pkg_list <- c("MASS", "ggplot2")
for (p in pkg_list) {
  if (!require(p, character.only = TRUE)) {
    message("Menginstal paket ", p, " dari CRAN...")
    install.packages(p, dependencies = TRUE)
  } else {
    message("Paket ", p, " sudah terpasang.")
  }
}
