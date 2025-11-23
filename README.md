# Cara Pakai AI Deteksi Gerakan Tangan

Halo teman-teman! Ini panduan mudah supaya kalian bisa **merekam gerakan tangan sendiri** dan membuat dataset untuk AI. Jangan khawatir, nggak perlu ngerti coding.

---

## 1. Persiapan

1. Pastikan kalian sudah download dan extract folder **`MediapipeTwoHands`**.

   - Misal: `C:\Users\NamaKamu\MediapipeTwoHands`

2. Folder **`dist\MediapipeTwoHands`** sudah lengkap. Jangan pindah file di dalamnya.

3. **Tidak perlu install Python lagi**, exe sudah siap jalan.

---

## 2. Cara Menjalankan Program

1. Buka **Windows Command Prompt (CMD)**.

   - Caranya: tekan **Win + R**, ketik `cmd`, tekan Enter.

2. Masuk ke folder `MediapipeTwoHands` yang sudah kalian unzip.

   - Contoh:

     ```cmd
     cd C:\Users\NamaKamu\MediapipeTwoHands
     ```

3. Jalankan program:

   ```cmd
   MediapipeTwoHands.exe
   ```

4. Kalau kamera menyala, kalian siap mulai capture gerakan tangan.

---

## 3. Cara Menentukan Label

- **Label** = nama gerakan yang ingin direkam.
- Misal: `A`, `B`, `C`… atau kata `makan`, `minum`, `halo`.
- Aturan sederhana:

  1. Tentukan label sebelum mulai.
  2. Misal mau capture 50 kali gerakan untuk label `A`, langsung lakukan gerakan itu di depan kamera.
  3. Program akan otomatis menyimpan data ke CSV.

> Tips: Ambil beberapa gerakan untuk setiap label supaya dataset lengkap.

---

## 4. Lokasi File Hasil Capture (CSV)

- Semua gerakan yang kalian capture otomatis disimpan **di folder yang sama dengan exe**, namanya:

  ```txt
  live_samples.csv
  ```

- Jadi kalau kalian lupa, cari file ini di folder:

  ```
  MediapipeTwoHands\live_samples.csv
  ```

- Format CSV:

  - Setiap baris = satu capture gerakan tangan.
  - Kolom = posisi/jari/landmark tangan (bisa langsung dipakai untuk latihan AI).

---

## 5. Apa yang Dilakukan Setelah Capture

1. Setelah capture beberapa label:

   - Pastikan semua data ada di `live_samples.csv`.

2. Lanjut ke **latih model AI**:

   - Jalankan file `train.py` untuk membuat model.
   - Contoh CMD:

     ```cmd
     python train.py
     ```

   - Setelah selesai, akan terbentuk file:

     ```txt
     model_sibi.pkl
     ```

   - File ini adalah model AI yang siap dipakai untuk prediksi gerakan tangan.

3. Model siap digunakan untuk prediksi **real-time** di program `MediapipeTwoHands.exe`.

---

## 6. Tips Tambahan

- Jangan ubah nama atau pindahkan CSV / model.
- Ambil **cukup banyak gerakan untuk setiap label** supaya AI lebih akurat.
- Kalau ingin buat label baru, cukup jalankan lagi program dan capture label itu. CSV akan ditambahkan.

---

Kalau kamu mau, Alph, aku bisa buat **versi README + gambar ilustrasi**: contoh tombol run, posisi tangan di kamera, lokasi CSV, supaya temanmu langsung lihat dan nggak bingung. Ini biasanya sangat membantu untuk pemula total.

Apakah mau aku buat versi itu juga?
