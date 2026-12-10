# Liga Nol Asap · Prototipe Bot Lapor Asap & Dasbor

Prototipe demo dari tim Follibrium untuk AIRIMPACT 2026.

| File | Isi |
| --- | --- |
| `index.html` | Simulasi chat WhatsApp bot **Lapor Asap**, layar penuh, menyesuaikan ukuran HP yang membuka |
| `dasbor.html` | Dasbor yang dibuka dari link di bot: tab **Publik** untuk warga, tab **Kader** (pakai PIN) untuk kader RW |

## Perintah bot

- `LAPOR`: pilih RW, kirim foto (📎 > Kamera), bagikan lokasi (📎 > Lokasi), dapat nomor laporan
- `SKOR`: klasemen Liga RW + link dasbor publik
- `UDARA`: PM2.5 di RW-mu + link grafik
- `DASBOR`: link dasbor publik
- `KADER`: link dasbor kader (di versi asli hanya untuk nomor kader)
- `BANTUAN`: daftar perintah

## Alur demo

1. Buka `index.html`, kirim `LAPOR` sampai dapat nomor laporan.
2. Buka link dasbor kader dari chat, masukkan **PIN demo `2026`**.
3. Ubah status laporan menjadi *Ditindaklanjuti*.
4. Kembali ke tab chat: bot mengirim kabar ke pelapor.

Kedua halaman saling terhubung lewat penyimpanan browser (localStorage), jadi harus dibuka di browser yang sama. Tombol **Reset demo** di bawah dasbor menghapus data demo.

PIN hanya untuk demo dan tidak aman (bisa dibaca di kode). Versi nyata butuh WhatsApp Cloud API, server webhook, database, dan login kader di server. Semua angka adalah **data simulasi**.

## GitHub Pages

Upload ketiga file ke root repo → Settings → Pages → Source: *Deploy from a branch* → branch `main`, folder `/ (root)`. Link chat: `https://<username>.github.io/<repo>/`.

## Tim

Muhammad Faidil Akbar · Marcella Tanisha Ardine · Vincent Jose Alviano S. K. · Universitas Bina Nusantara
