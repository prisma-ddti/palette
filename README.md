# Palet Warna Perpustakaan dan Kearsipan UNISMA

Dokumen ini berisi panduan warna untuk aplikasi dan desain Perpustakaan dan Kearsipan UNISMA.
Semua pasangan warna di dokumen ini mudah dibaca dan memenuhi standar aksesibilitas WCAG 2.2 level AA.

![Palet warna: warna primer teal, warna aksen amber, skala teal, netral, dan amber, warna status, warna grafik, serta contoh antarmuka mode terang dan mode gelap](palette.svg)

## Warna Utama

| Warna        | Kode      | Dipakai untuk                    | Warna teks di atasnya |
| ------------ | --------- | -------------------------------- | --------------------- |
| Primer: teal | `#027E82` | Tombol utama, menu aktif, tautan | Putih `#FFFFFF`       |
| Aksen: amber | `#FBA100` | Sorotan, lencana, item unggulan  | Gelap `#091111`       |

Amber menjadi pasangan teal karena merah sudah dipakai untuk tanda bahaya.

## Warna Status

| Status     | Dipakai untuk                    | Mode terang | Mode gelap |
| ---------- | -------------------------------- | ----------- | ---------- |
| Sukses     | Proses berhasil                  | `#007132`   | `#6CE98D`  |
| Peringatan | Hal yang perlu perhatian         | `#AE5001`   | `#F27C2A`  |
| Bahaya     | Kesalahan atau tindakan berisiko | `#C13C3B`   | `#FB716A`  |
| Info       | Informasi umum                   | `#0D6BCC`   | `#509EFF`  |

Peringatan memakai oranye agar tidak tertukar dengan amber.

## Warna Grafik

Pakai warna ini untuk diagram batang, garis, atau lingkaran, sesuai urutan seri.

| Seri | Warna      | Mode terang | Mode gelap |
| ---- | ---------- | ----------- | ---------- |
| 1    | Teal       | `#027E82`   | `#60ADB0`  |
| 2    | Amber      | `#C98000`   | `#FBA100`  |
| 3    | Merah bata | `#993A2E`   | `#D67161`  |
| 4    | Ungu       | `#8B85DE`   | `#8B85DE`  |
| 5    | Hijau      | `#2CA470`   | `#76E5AD`  |
| 6    | Merah muda | `#B566A5`   | `#FFAAEC`  |

- Satu grafik memakai paling banyak 6 warna. Gabungkan kategori sisanya menjadi "Lainnya".
- Selalu tampilkan label atau legenda.
- Warna grafik bukan warna status. Hijau di grafik tidak berarti sukses.

## Mode Terang dan Mode Gelap

Mode mengikuti pengaturan perangkat pengguna.

| Bagian            | Mode terang                 | Mode gelap                      |
| ----------------- | --------------------------- | ------------------------------- |
| Latar halaman     | `#FFFFFF`                   | `#091111`                       |
| Latar kartu       | `#F6FAFA`                   | `#192121`                       |
| Teks utama        | `#192121`                   | `#F6FAFA`                       |
| Teks sekunder     | `#5C6566`                   | `#9CA7A7`                       |
| Garis kolom isian | `#737D7D`                   | `#9CA7A7`                       |
| Tombol primer     | `#027E82` dengan teks putih | `#60ADB0` dengan teks `#002021` |
| Tautan            | `#026265`                   | `#89CBCE`                       |
| Teks aksen        | `#9D6300`                   | `#FFBB69`                       |

## Aturan Pemakaian

- Teks di atas teal selalu putih. Teks di atas amber selalu gelap.
- Jangan menaruh teks amber di atas teal, atau teks teal di atas amber.
- Pakai amber secukupnya, cukup satu sorotan per layar.
- Pakai warna status hanya untuk pesan sistem.
- Jangan memakai warna sebagai satu-satunya penanda. Tambahkan teks atau ikon, dan beri garis bawah pada tautan.

## Untuk Developer

<details>
<summary>Variabel CSS</summary>

```css
:root {
	color-scheme: light dark;

	--color-bg: light-dark(#ffffff, #091111);
	--color-surface: light-dark(#f6fafa, #192121);
	--color-surface-sunken: light-dark(#edf4f4, #2c3535);

	--color-text: light-dark(#192121, #f6fafa);
	--color-text-muted: light-dark(#5c6566, #9ca7a7);

	--color-border: light-dark(#dce7e7, #464f4f);
	--color-border-strong: light-dark(#737d7d, #9ca7a7);

	--color-primary: light-dark(#027e82, #60adb0);
	--color-primary-hover: light-dark(#026265, #89cbce);
	--color-primary-active: light-dark(#004d4f, #aae4e6);
	--color-on-primary: light-dark(#ffffff, #002021);
	--color-primary-subtle: light-dark(#e6f6f6, #01383a);
	--color-on-primary-subtle: light-dark(#004d4f, #c2f7f9);

	--color-link: light-dark(#026265, #89cbce);
	--color-link-hover: light-dark(#004d4f, #aae4e6);

	--color-accent: #fba100;
	--color-on-accent: #091111;
	--color-accent-text: light-dark(#9d6300, #ffbb69);

	--color-success: light-dark(#007132, #6ce98d);
	--color-on-success: light-dark(#ffffff, #091111);
	--color-success-subtle: light-dark(#e0f7e4, #0f3118);

	--color-warning: light-dark(#ae5001, #f27c2a);
	--color-on-warning: light-dark(#ffffff, #091111);
	--color-warning-subtle: light-dark(#ffece2, #401f0a);

	--color-danger: light-dark(#c13c3b, #fb716a);
	--color-on-danger: light-dark(#ffffff, #091111);
	--color-danger-subtle: light-dark(#ffebe9, #421c19);

	--color-info: light-dark(#0d6bcc, #509eff);
	--color-on-info: light-dark(#ffffff, #091111);
	--color-info-subtle: light-dark(#e7f1ff, #132946);

	--color-chart-1: light-dark(#027e82, #60adb0);
	--color-chart-2: light-dark(#c98000, #fba100);
	--color-chart-3: light-dark(#993a2e, #d67161);
	--color-chart-4: #8b85de;
	--color-chart-5: light-dark(#2ca470, #76e5ad);
	--color-chart-6: light-dark(#b566a5, #ffaaec);

	--color-focus-ring: light-dark(#027e82, #89cbce);
}

[data-theme="light"] {
	color-scheme: light;
}

[data-theme="dark"] {
	color-scheme: dark;
}
```

Untuk mengunci satu mode, pasang `data-theme="light"` atau `data-theme="dark"` pada elemen `<html>`.
Fungsi `light-dark()` memerlukan Chrome 123, Firefox 120, Safari 17.5, atau versi yang lebih baru.

</details>

## Untuk AI Agent

```text
Use the color palette in https://raw.githubusercontent.com/prisma-ddti/palette/main/README.md. Use only its --color-* CSS variables and follow its usage rules.
```
