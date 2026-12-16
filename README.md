# Palet Warna Perpustakaan dan Kearsipan UNISMA

Dokumen ini menjadi acuan palet warna untuk aplikasi dan desain Perpustakaan dan Kearsipan UNISMA.
Warna primer adalah teal `#027E82`.
Warna aksen adalah amber `#FBA100`.
Warna aksen berfungsi sebagai warna kontras untuk warna primer.
Di luar kalimat sebelumnya, dokumen ini memakai kata "kontras" hanya untuk rasio kontras WCAG.
Semua rasio kontras di dokumen ini adalah hasil hitung dengan rumus WCAG 2.2 (SC 1.4.3, 1.4.6, dan 1.4.11).

![Palet warna: warna primer teal, warna aksen amber, skala teal, netral, dan amber, serta contoh antarmuka mode terang dan mode gelap](palette.svg)

## Warna Merek

| Peran  | Hex       | OKLCH                    | Warna teks             | Rasio  | Level |
| ------ | --------- | ------------------------ | ---------------------- | ------ | ----- |
| Primer | `#027E82` | `oklch(0.539 0.091 199)` | `#FFFFFF` (putih)      | 4,87:1 | AA    |
| Aksen  | `#FBA100` | `oklch(0.780 0.170 70)`  | `#091111` (netral 950) | 9,27:1 | AAA   |

Teks hitam di atas warna primer hanya mencapai rasio 4,31:1.
Karena itu, teks di atas isian teal selalu memakai warna putih.

Teks putih di atas warna aksen hanya mencapai rasio 2,06:1.
Karena itu, teks di atas isian amber selalu memakai warna gelap.

Komplemen tepat dari teal adalah merah (hue ±19°).
Dokumen ini tidak memakai merah sebagai warna aksen karena merah menandai kesalahan (error) dan bahaya.
Amber tetap membentuk pasangan warna hangat dan dingin dengan teal.

## Skala

Semua tingkat skala memakai hue warna primer, yaitu 199° pada OKLCH.
Tingkat 600 pada skala teal adalah warna primer.

| Tingkat | Teal      | Netral    |
| ------- | --------- | --------- |
| 50      | `#E6F6F6` | `#F6FAFA` |
| 100     | `#C2F7F9` | `#EDF4F4` |
| 200     | `#AAE4E6` | `#DCE7E7` |
| 300     | `#89CBCE` | `#CCD7D7` |
| 400     | `#60ADB0` | `#9CA7A7` |
| 500     | `#3D9699` | `#737D7D` |
| 600     | `#027E82` | `#5C6566` |
| 700     | `#026265` | `#464F4F` |
| 800     | `#004D4F` | `#2C3535` |
| 900     | `#01383A` | `#192121` |
| 950     | `#002021` | `#091111` |

| Tingkat | Amber     | Penggunaan                                 |
| ------- | --------- | ------------------------------------------ |
| 300     | `#FFBB69` | Teks aksen pada mode gelap                 |
| 400     | `#FBA100` | Isian aksen (lencana, sorotan, tombol CTA) |
| 700     | `#9D6300` | Teks aksen pada mode terang                |

```css
:root {
	--teal-50: #e6f6f6;
	--teal-100: #c2f7f9;
	--teal-200: #aae4e6;
	--teal-300: #89cbce;
	--teal-400: #60adb0;
	--teal-500: #3d9699;
	--teal-600: #027e82;
	--teal-700: #026265;
	--teal-800: #004d4f;
	--teal-900: #01383a;
	--teal-950: #002021;

	--neutral-50: #f6fafa;
	--neutral-100: #edf4f4;
	--neutral-200: #dce7e7;
	--neutral-300: #ccd7d7;
	--neutral-400: #9ca7a7;
	--neutral-500: #737d7d;
	--neutral-600: #5c6566;
	--neutral-700: #464f4f;
	--neutral-800: #2c3535;
	--neutral-900: #192121;
	--neutral-950: #091111;

	--amber-300: #ffbb69;
	--amber-400: #fba100;
	--amber-700: #9d6300;
}
```

## Mode Terang

Mode terang adalah tema bawaan.

```css
:root {
	color-scheme: light;

	--color-bg: #ffffff;
	--color-surface: var(--neutral-50);
	--color-surface-sunken: var(--neutral-100);

	--color-text: var(--neutral-900);
	--color-text-muted: var(--neutral-600);

	--color-border: var(--neutral-200);
	--color-border-strong: var(--neutral-500);

	--color-primary: var(--teal-600);
	--color-primary-hover: var(--teal-700);
	--color-primary-active: var(--teal-800);
	--color-on-primary: #ffffff;

	--color-primary-subtle: var(--teal-50);
	--color-on-primary-subtle: var(--teal-800);

	--color-link: var(--teal-700);
	--color-link-hover: var(--teal-800);

	--color-accent: var(--amber-400);
	--color-on-accent: var(--neutral-950);
	--color-accent-text: var(--amber-700);

	--color-focus-ring: var(--teal-600);
}
```

## Mode Gelap

Browser mengaktifkan mode gelap jika pengaturan sistem pengguna memilih tema gelap.
Pada mode gelap, isian warna primer berubah ke teal-400.
Teks di atas isian tersebut memakai warna gelap teal-950.

```css
@media (prefers-color-scheme: dark) {
	:root {
		color-scheme: dark;

		--color-bg: var(--neutral-950);
		--color-surface: var(--neutral-900);
		--color-surface-sunken: var(--neutral-800);

		--color-text: var(--neutral-50);
		--color-text-muted: var(--neutral-400);

		--color-border: var(--neutral-700);
		--color-border-strong: var(--neutral-400);

		--color-primary: var(--teal-400);
		--color-primary-hover: var(--teal-300);
		--color-primary-active: var(--teal-200);
		--color-on-primary: var(--teal-950);

		--color-primary-subtle: var(--teal-900);
		--color-on-primary-subtle: var(--teal-100);

		--color-link: var(--teal-300);
		--color-link-hover: var(--teal-200);

		--color-accent: var(--amber-400);
		--color-on-accent: var(--neutral-950);
		--color-accent-text: var(--amber-300);

		--color-focus-ring: var(--teal-300);
	}
}
```

## Pemeriksaan Rasio Kontras

Ambang WCAG untuk setiap jenis elemen:

- Teks normal: 4,5:1 untuk AA, atau 7:1 untuk AAA.
- Teks besar (minimal 24px, atau minimal 18,66px tebal): 3:1 untuk AA.
- Batas komponen UI dan indikator fokus: 3:1.

Satu token dapat berada di atas beberapa latar.
Untuk token tersebut, tabel mencantumkan rasio terendah.

### Mode terang

| Teks atau komponen              | Latar                         | Rasio | Hasil    |
| ------------------------------- | ----------------------------- | ----- | -------- |
| text `#192121`                  | bg / surface                  | 15,59 | AAA      |
| text-muted `#5C6566`            | bg / surface / surface-sunken | 5,37  | AA       |
| on-primary `#FFFFFF`            | primary `#027E82`             | 4,87  | AA       |
| on-primary `#FFFFFF`            | primary-hover `#026265`       | 7,15  | AAA      |
| on-primary `#FFFFFF`            | primary-active `#004D4F`      | 9,66  | AAA      |
| on-primary-subtle `#004D4F`     | primary-subtle `#E6F6F6`      | 8,68  | AAA      |
| link `#026265`                  | bg / surface / surface-sunken | 6,42  | AA       |
| on-accent `#091111`             | accent `#FBA100`              | 9,27  | AAA      |
| accent-text `#9D6300`           | bg / surface                  | 4,73  | AA       |
| border-strong `#737D7D` (input) | bg / surface                  | 4,03  | UI lolos |
| focus-ring `#027E82`            | bg / surface                  | 4,63  | UI lolos |

### Mode gelap

| Teks atau komponen              | Latar                         | Rasio | Hasil    |
| ------------------------------- | ----------------------------- | ----- | -------- |
| text `#F6FAFA`                  | bg / surface / surface-sunken | 11,98 | AAA      |
| text-muted `#9CA7A7`            | bg / surface / surface-sunken | 5,10  | AA       |
| on-primary `#002021`            | primary `#60ADB0`             | 6,59  | AA       |
| on-primary `#002021`            | primary-hover `#89CBCE`       | 9,36  | AAA      |
| on-primary `#002021`            | primary-active `#AAE4E6`      | 12,17 | AAA      |
| on-primary-subtle `#C2F7F9`     | primary-subtle `#01383A`      | 11,04 | AAA      |
| link `#89CBCE`                  | bg / surface / surface-sunken | 6,89  | AA       |
| on-accent `#091111`             | accent `#FBA100`              | 9,27  | AAA      |
| accent-text `#FFBB69`           | bg / surface / surface-sunken | 7,53  | AAA      |
| border-strong `#9CA7A7` (input) | bg / surface / surface-sunken | 5,10  | UI lolos |
| primary `#60ADB0` (tepi tombol) | bg / surface                  | 6,33  | UI lolos |
| focus-ring `#89CBCE`            | bg / surface                  | 8,98  | UI lolos |

## Pasangan yang Harus Dihindari

| Pasangan                                                 | Rasio | Alasan                                           |
| -------------------------------------------------------- | ----- | ------------------------------------------------ |
| Teks hitam `#000000` di atas primer `#027E82`            | 4,31  | Rasio di bawah 4,5:1 untuk teks normal           |
| Teks putih `#FFFFFF` di atas aksen `#FBA100`             | 2,06  | Rasio di bawah 3:1, juga untuk teks besar        |
| Teks aksen `#FBA100` di atas primer `#027E82`            | 2,37  | Kecerahan amber dan teal hampir sama             |
| Teks putih `#FFFFFF` di atas primer mode gelap `#60ADB0` | 2,59  | Mode gelap memakai teks gelap di atas isian teal |
| Teks primer `#027E82` di atas surface-sunken `#EDF4F4`   | 4,37  | Pakai `--color-link` (teal-700) di latar ini     |
| Teks primer `#027E82` di atas primary-subtle `#E6F6F6`   | 4,38  | Pakai `--color-on-primary-subtle` di latar ini   |

## Aturan Penggunaan

- Pakai warna primer untuk aksi utama, menu navigasi aktif, dan tautan.
- Pakai warna aksen secukupnya, yaitu satu sorotan per layar, misalnya lencana atau item unggulan.
- Jangan menaruh teks amber di atas latar teal atau teks teal di atas latar amber. Pisahkan kedua warna dengan putih atau warna netral.
- Pakai `--color-border` hanya untuk dekorasi. Kolom input, kotak centang, dan kontrol lain yang tepinya harus terlihat memakai `--color-border-strong`.
- Jangan memakai warna sebagai satu-satunya penanda. Tautan tetap memakai garis bawah. Kolom wajib, pesan kesalahan, dan status juga memakai teks atau ikon.
- Kontrol nonaktif tidak wajib memenuhi ambang rasio kontras. Kontrol tersebut tetap memerlukan penanda selain warna, misalnya atribut `disabled` dan opasitas rendah.
