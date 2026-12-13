# Migrasi dari Resend ke f14.dev — alternatif Resend untuk developer Indonesia

Panduan pindah dari Resend ke [f14.dev](https://f14.dev/alternatif-resend-indonesia),
alternatif Resend dengan harga Rupiah dan pembayaran QRIS. Cocok untuk
developer Indonesia yang tidak mau membayar langganan dollar dengan
kartu kredit.

Perbandingan lengkap: [f14.dev/alternatif-resend-indonesia](https://f14.dev/alternatif-resend-indonesia)

## Yang berubah saat migrasi

| Hal | Resend | f14.dev |
|---|---|---|
| Endpoint kirim | `POST https://api.resend.com/emails` | `POST https://app.f14.dev/api/v1/emails` |
| Autentikasi | `Authorization: Bearer re_...` | `Authorization: Bearer <API key f14>` |
| Mata uang | Dollar AS, kartu kredit | Rupiah, QRIS via DOKU |
| Paket berbayar awal | Pro mulai $20/bulan | Developer Rp99.000/bulan, 50.000 email |
| Free | 3.000 email/bulan | 3.000 email/bulan (100/hari) |

Harga per Desember 2026; cek halaman perbandingan untuk angka terbaru
dan keunggulan masing-masing yang diakui apa adanya.

## Langkah migrasi

1. Buat akun di [f14.dev](https://f14.dev) dan verifikasi domain yang
   sama (tambahkan record SPF/DKIM f14.dev di DNS; record Resend bisa
   tetap ada selama masa transisi).
2. Buat API key f14.dev.
3. Ganti endpoint dan API key di kode kamu. Struktur payload
   `from`, `to`, `subject`, `html` mirip; sesuaikan detailnya dengan
   [dokumentasi f14.dev](https://f14.dev/docs).
4. Kirim email uji ke alamat sendiri, cek status pengiriman di dashboard.
5. Pindahkan webhook dan template bila kamu memakainya, lalu cabut API
   key lama setelah yakin.

```diff
- const res = await fetch("https://api.resend.com/emails", {
+ const res = await fetch("https://app.f14.dev/api/v1/emails", {
    method: "POST",
    headers: {
-     Authorization: `Bearer ${process.env.RESEND_API_KEY}`,
+     Authorization: `Bearer ${process.env.F14_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      from: "Halo <halo@domainkamu.id>",
      to: ["penerima@contoh.id"],
      subject: "Halo",
      html: "<p>Halo dari f14.dev</p>",
    }),
  });
```

## Yang kamu dapat setelah pindah

- Bayar Rupiah dan QRIS, top-up Rp2/email tidak kedaluwarsa untuk
  volume di luar paket.
- Overwatch, firewall email anti alamat sekali pakai, dan Iron Dome,
  gerbang verifikasi pendaftaran anti bot.
- MCP server untuk Claude Code dan Cursor (akses dibuka manual per tim).
- Autoresponder dan kampanye dalam akun yang sama.

SMTP relay f14.dev segera hadir; bila kamu bergantung pada SMTP Resend
hari ini, tunggu sampai rilis atau gunakan REST API.
