# Restricted Textarea

Proyek ini adalah implementasi komponen *Textarea* dengan fitur pembatasan karakter (character limit). Dikembangkan menggunakan HTML, CSS, dan JavaScript murni (Vanilla) dengan antarmuka modern bertema *Dark Mode*.

Proyek ini dibuat berdasarkan tantangan frontend dari [roadmap.sh](https://roadmap.sh/projects/restricted-textarea).

## 📸 Gambar Proyek

![Restricted Textarea](Project-image.png)

## 🌟 Fitur Utama

* **Penghitung Karakter Real-time**: Menampilkan jumlah karakter yang diketik vs batas maksimum.
* **Pembatasan Input Fisik**: Menggunakan atribut `maxlength` untuk mencegah input berlebih secara otomatis.
* **Indikator Visual Dinamis**:
    * 🟢 **Normal**: Border dan progress bar berwarna hijau.
    * 🟠 **Peringatan**: Berubah menjadi oranye saat sisa karakter < 10.
    * 🔴 **Batas Tercapai**: Berubah menjadi merah saat kapasitas penuh.
* **Progress Bar**: Garis visual di bagian bawah textarea yang memanjang sesuai jumlah ketikan.
* **Dark Mode UI**: Tema gelap yang nyaman di mata dengan kontras warna yang jelas.

## 🛠️ Teknologi yang Digunakan

* **HTML5**: Struktur semantik.
* **CSS3**: Styling, CSS Variables, dan Transisi animasi.
* **JavaScript (ES6+)**: Logika penghitungan dan manipulasi DOM.

## 🚀 Cara Menjalankan

1.  Clone repository ini atau unduh file project.
2.  Pastikan Anda memiliki file `index.html` (yang berisi kode HTML, CSS, dan JS).
3.  Buka file `index.html` menggunakan web browser modern apa saja (Chrome, Firefox, Edge, Brave, dll).

## 📂 Struktur Proyek

```text
/
├── index.html     # File utama
├── Project-image.png      # Gambar Proyek
└── README.md      # Dokumentasi proyek
```
---

## 🔗 Acknowledgments

Tantangan ini adalah bagian dari kurikulum Frontend Developer di [roadmap.sh](https://roadmap.sh).
Link Project: [https://roadmap.sh/projects/restricted-textarea](https://roadmap.sh/projects/restricted-textarea)

---
*Created by ❤️ Arizal Anshori*