# Kalkulator POWERCOR 6020

Kalkulator biaya dan break even inhibitor pickling POWERCOR 6020 (PT Zeus Kimiatama Indonesia). Satu file HTML mandiri, tanpa server-side code.

## Cara pakai
- Buka `index.html` lewat web server (hosting, subdomain, atau `python3 -m http.server`). Dibuka langsung dari file (dobel klik) juga jalan, kecuali link penawaran.
- Tab: `#hitung` (default), `#produk`, `#buat` (generator link penawaran).
- Link penawaran pribadi: `index.html#o-KODE` atau `index.html?k=KODE`, membaca `offers/KODE.json`. Harga tidak ada di URL.

## Membuat link penawaran
1. Penawaran resmi dibuat di Odoo.
2. Buka `#buat`, isi data sesuai surat penawaran, klik "Buat file dan link".
3. Simpan isi JSON sebagai `offers/KODE.json` di server (jangan di-commit ke repo ini, sudah diatur di `.gitignore`).
4. Kirim link ke customer.

## Pengaturan (`CONFIG` di bagian atas script)
- `rec`: dosis rekomendasi % di bak per asam, `[min,max]`. `null` = kartu disembunyikan.
- `wa`: nomor WA bisnis (format 62...). Kosong = tombol kontak pakai email.
- `trialPrice`: `true` bila rupiah trial boleh tampil.
- `builder`: `false` untuk versi website publik (halaman `#buat` dimatikan).
- `range`: rentang wajar untuk peringatan angka.

## Sebelum dipasang publik
- `builder:false`, folder `offers` tidak bisa di-list, file penawaran kedaluwarsa dihapus.
- Tag `noindex` masih aktif selama pilot.
