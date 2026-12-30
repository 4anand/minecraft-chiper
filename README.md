# Minecraft Item Cipher (Multi-Layer Advanced Pipeline)

Program enkripsi dan dekripsi unik yang menggabungkan token berbasis item Minecraft klasik dengan pipeline transformasi kriptografi bertingkat (*multi-layer encoding pipeline*).

---

## 🚀 Fitur Utama

1. **Minecraft Tokenization (Dasar)**: 
   Setiap kata unik pada plaintext dipetakan secara unik ke item Minecraft (mengambil huruf konsonan kapital dari nama item + ID numerik item, misal: `Diamond_Pickaxe(278)` → `DMNDPCKX278`).
2. **Multi-Layer Encoding Pipeline**:
   Ciphertext dasar kemudian melalui 5 lapisan transformasi berturut-turut untuk menghasilkan string acak yang sangat kompleks:
   * **ROT13**: Pergeseran alfabet dasar.
   * **Base64**: Konversi format string standar web.
   * **Hexdump**: Representasi heksadesimal.
   * **Charcode**: Konversi nilai ordinal karakter.
   * **Octal**: Representasi akhir dalam basis 8 (angka oktal).
3. **Web Version & Python Version**:
   Tersedia dalam bentuk script Python CLI (`minecraft_cipher.py`) maupun aplikasi web interaktif berbasis tab (`minecraft_cipher_web.html`) yang dapat dijalankan langsung di browser atau di-hosting secara publik (misalnya via Netlify / GitHub Pages).

---

## 🛠️ Cara Penggunaan (Python CLI)

Jalankan skrip menggunakan Python 3:
```bash
python minecraft_cipher.py
```
Menu interaktif akan muncul:
1. **Enkripsi**: Mengubah plaintext menjadi ciphertext oktal bertingkat (menyimpan state ke `codebook.json`).
2. **Dekripsi**: Mengembalikan ciphertext ke plaintext semula menggunakan `codebook.json`.
3. **Lihat codebook**: Menampilkan daftar kata yang telah diterjemahkan beserta token itemnya.
4. **Reset codebook**: Menghapus atau mereset pemetaan kunci.

---

## 🌐 Cara Penggunaan (Versi Web)

1. Buka file `minecraft_cipher_web.html` di browser Anda (atau akses melalui URL publik jika sudah di-deploy ke Netlify/GitHub Pages).
2. Gunakan tab **Enkripsi** untuk memasukkan kalimat dan menghasilkan ciphertext oktal.
3. Gunakan tab **Dekripsi** untuk mengembalikan ciphertext ke kalimat asli.
4. Gunakan tab **Codebook** untuk memantau pemetaan kata yang aktif pada sesi tersebut.

---

## 📝 Lisensi
Proyek ini bersifat open-source dan dibuat untuk keperluan edukasi serta kreativitas pemrograman.

---

##link
https://4anand.github.io/minecraft-chiper/minecraft_cipher_web.html

