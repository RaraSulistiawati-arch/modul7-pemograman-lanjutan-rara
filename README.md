# Modul 7: Inheritance dan Method Overriding

Repositori ini berisi contoh dan latihan Python untuk memahami pewarisan kelas (*inheritance*) dan penggantian method (*method overriding*). Materinya menggunakan contoh sederhana seperti hewan, produk toko, dan rekening bank.

## Untuk siapa?

Materi ini cocok untuk pemula yang sudah mengenal dasar Python, seperti variabel, fungsi, dan kelas.

## Persiapan

1. Pasang Python 3 di komputer.
2. Buka terminal atau PowerShell pada folder proyek.
3. Periksa Python sudah tersedia:

   ```powershell
   python --version
   ```

Tidak ada pustaka tambahan yang perlu dipasang.

## Cara menjalankan

Setiap berkas merupakan contoh yang dapat dijalankan secara terpisah. Misalnya:

```powershell
python .\KonsepInheritance.py
```

Ganti nama berkas dengan contoh yang ingin dicoba. Untuk nama berkas yang mengandung tanda kurung, gunakan tanda kutip:

```powershell
python ".\MetodeSuper().py"
```

## Daftar materi

### Inheritance (pewarisan)

- `KonsepInheritance.py` — contoh kelas anak mewarisi method dari kelas induk.
- `SingleInheritance.py` — contoh pewarisan tunggal.
- `SubclassdariSuperclass.py` — hubungan subclass dan superclass.
- `PewarisanBertingkat.py` — contoh pewarisan bertingkat.
- `MetodeSuper().py` — penggunaan `super()` untuk memanggil method kelas induk.
- `TokoOnlineInheritance.py` — contoh pewarisan menggunakan produk toko.
- `LatihanInheritance.py` — latihan tentang inheritance.
- `TugasInheritance.py` — tugas inheritance dengan kelas produk, buku, dan laptop.

### Method overriding

- `KonsepOverriding.py` — pengenalan overriding method.
- `OverridingMetode.py` — contoh mengganti method dari kelas induk.
- `StudiKasusOverriding.py` — studi kasus penggunaan overriding.
- `TugasBankAccountOverriding.py` — overriding pada jenis rekening bank.
- `LatihanOverriding.py` — latihan tentang overriding.
- `OverloadingTidakDidukungPython.py` — contoh dan pembahasan singkat tentang perbedaan overriding dan overloading di Python.

## Istilah penting

- **Superclass (kelas induk):** kelas yang menyediakan atribut atau method untuk diwariskan.
- **Subclass (kelas anak):** kelas yang mewarisi dari superclass dan dapat menambahkan perilaku sendiri.
- **Inheritance:** cara menggunakan kembali atribut dan method dari kelas lain.
- **Overriding:** cara subclass mengganti implementasi method yang diwarisi.
- **`super()`:** fungsi untuk mengakses method superclass, misalnya saat subclass ingin melanjutkan perilaku kelas induk.

## Catatan belajar

Coba jalankan satu berkas setiap kali, lalu ubah nama kelas, nilai, atau isi method dan jalankan kembali. Dengan begitu, perubahan perilaku antara kelas induk dan kelas anak akan lebih mudah dipahami.
