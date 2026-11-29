# Assisten Belajar

Aplikasi berbasis web untuk membantu pengelolaan administrasi Bimbingan Belajar Assisten Belajar, mulai dari pendaftaran murid hingga pengelolaan data dan kehadiran murid maupun tutor.

## Fitur Utama

**1. Pengunjung**
- Melihat informasi dan paket bimbingan belajar.
- Melakukan pendaftaran murid secara online.
- Mengakses halaman login.

**2. Admin**
- Dashboard dan ringkasan data.
- Mengelola data murid (tambah, lihat, edit, dan hapus).
- Memverifikasi pendaftaran murid.
- Mengelola data dan pendaftaran tutor.
- Mengelola paket belajar dan harga.
- Mengelola absensi murid dan tutor.

**3. Tutor**
- Login menggunakan akun tutor.
- Melihat dan mengelola absensi murid.
- Mengisi absensi tutor.
- Melihat riwayat absensi.

## Teknologi

- Python
- Streamlit
- Pandas
- OpenPyXL
- Plotly
- Google Drive API

## Database

Aplikasi menggunakan Microsoft Excel (`.xlsx`) sebagai penyimpanan data. Database diintegrasikan dengan Google Drive API untuk membaca dan menyimpan perubahan data secara online.

## Struktur Proyek

```text
assisten-belajar/
├── app.py
├── logo.png
├── poster.png
├── requirements.txt
└── README.md
```

## Instalasi dan Menjalankan Aplikasi

1. Clone repository:

```bash
git clone https://github.com/septindwikurnia/assisten-belajar.git
```

2. Masuk ke direktori proyek:

```bash
cd assisten-belajar
```

3. Instal dependensi:

```bash
pip install -r requirements.txt
```

4. Konfigurasikan kredensial Google Drive API dan akun admin melalui Streamlit Secrets.

5. Jalankan aplikasi:

```bash
streamlit run app.py
```

---

**Developer:** Septin Dwi Kurnia  
**Project:** Assisten Belajar
