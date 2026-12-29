# Nusa

Simpan pinjam untuk 60 koperasi desa. **Bekerja tanpa sinyal, menyinkron saat jaringan kembali.**

**[Buka buku kasnya →](https://antonocik.github.io/nusa-koperasi/)**

## Yang berubah

| | |
|---|---|
| Koperasi di jaringan | **60** (12 provinsi, 4.812 anggota) |
| Catatan hilang karena sinyal | 0 |
| Waktu tunggu pencatatan | 0 detik (lokal) |

Petugas koperasi mencatat di lapangan — di kebun, di pasar, di rumah anggota. Menunggu sinyal berarti menunda, dan menunda berarti lupa.

## Yang bisa dicoba

1. Pilih anggota → **Setor / Tarik / Pinjam / Angsur** → masukkan nominal di keypad → simpan.
2. Saldo anggota, ringkasan, dan buku besar langsung berubah — **tanpa jaringan**.
3. Catatan baru masuk **Keranjang kirim**.
4. Tekan sakelar **Jaringan** di kanan atas untuk memutus sinyal. Tambah beberapa catatan. Nyalakan kembali: antrean terkirim sendiri, satu per satu, dan riwayat sinkron mencatat tiap langkah.

## Aturan yang ditegakkan

- Penarikan tidak boleh melebihi simpanan.
- Angsuran tidak boleh melebihi sisa pinjaman.
- Plafon pinjaman 3× simpanan.
- Dua perangkat mengubah catatan yang sama → **versi dengan waktu terbaru menang**, yang kalah tetap tersimpan di riwayat.

## Teknis

- Offline-first: `localStorage` sebagai sumber kebenaran di perangkat, outbox eksplisit, service worker untuk memuat aplikasi saat luring.
- Bisa dipasang ke layar utama (manifest + ikon).
- Sakelar jaringan adalah simulasi untuk demo; antrean, penyimpanan, dan penyelesaian konfliknya nyata.
