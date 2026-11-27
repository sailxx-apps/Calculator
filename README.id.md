[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · **Bahasa Indonesia** · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — kalkulator Android dalam gaya Okto dengan fitur Google Kalkulator">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Unduh untuk Android"></a>&nbsp; & nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Apa yang baru"></a>

**Okto Calc adalah kalkulator Android dengan rangkaian fitur Google Kalkulator.** Persen, tanda kurung, mode ilmiah dan riwayat perhitungan; tema gelap dan terang dalam gaya [Okto](https://github.com/sailxx/Okto). Ini berfungsi offline, tidak meminta izin dan tidak mengandung iklan.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Fitur: perhitungan, mode ilmiah, sejarah, kenyamanan">

<details>
<summary><b>Detail fitur</b></summary>

### Perhitungan

Persen diambil dari operan kiri, seperti di Google Kalkulator: `50 + 10%` = 55, `50 × 10%` = 5. Itu `( )` kunci mengambil tanda kurung buka atau tutup dengan sendirinya, tanda kurung yang hilang ditutup pada evaluasi, dan perkalian implisit (`2π`, `3(1+3)`) ditangani dengan benar. Pangkat, akar kuadrat, dan faktorial didukung. Hasil dibulatkan menjadi 12 angka penting (`0.1 + 0.2` = 0.3 ); jumlah yang digunakan sangat besar dan sangat kecil `1.5E12` notasi. Kesalahan dilaporkan dalam teks biasa: “Tidak dapat membagi dengan 0”, “Input tidak valid”.

### Modus ilmiah

Itu **f(x)** tombol di layar membuka panel: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **Inv** mengalihkan fungsinya ke kebalikannya: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Sudut dalam derajat atau radian (tombol DEG / RAD); nilai-nilai seperti `sin(180°)` menghasilkan angka nol yang tepat. Dalam orientasi lanskap, kunci ilmiah selalu berada di sebelah kiri kunci utama.

### Sejarah

100 perhitungan terakhir disimpan di perangkat. Mengetuk satu baris akan menyisipkan hasilnya ke dalam ekspresi saat ini; daftarnya dapat dihapus.

### Kenyamanan

Hasilnya ditampilkan di bawah ekspresi saat Anda mengetik. Menekan lama pada layar akan menyalin hasilnya; menekan lama tombol hapus akan menghapus input. Digit-digit bilangan yang panjang dikelompokkan (`1 234 567`). Umpan balik haptik dapat dimatikan di pengaturan.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Tema: Okto gelap dan terang">

<details>
<summary><b>Penampilan</b></summary>

Pengaturan dibuka dengan tombol "Pengaturan" di layar. Kedua tema tersebut menggunakan [Okto](https://sailxx-apps.github.io/Okto/) tata letak: tombol bulat, tampilan tanpa bingkai dengan angka besar, font Golos Text dan JetBrains Mono. Aksennya berwarna oranye dari ikon aplikasi: tombol sama dengan dan tanda operator. Tombol bulat yang ditekan akan membentuk persegi bulat.

- **Gelap** — latar belakang grafit, angka terang.
- **Lampu** — tata letak yang sama dengan latar belakang terang; oranye operator digelapkan agar mudah dibaca.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Berdasarkan nomor: 1.5 MB, 0 izin, 0 iklan, 2 tema, 15 kunci ilmiah">

<details>
<summary><b>Instalasi</b></summary>

1. Unduh [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Buka file di ponsel Anda dan izinkan instalasi dari sumber yang tidak dikenal.
3. Android 8.0 atau yang lebih baru diperlukan.

</details>

<details>
<summary><b>Perkembangan</b></summary>

Kotlin 2.2 dan Jetpack Compose (Materi 3), tanpa perpustakaan pihak ketiga. Evaluator adalah parser keturunan rekursif tulisan tangan yang tercakup dalam pengujian unit.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Memerlukan JDK 17+ dan Android SDK (platform 35).

Gambar README dihasilkan dalam kedua bahasa (teks langsung dalam bahasa `tools/readme/strings.json`); SVG tidak diedit dengan tangan:

```bash
cd tools/readme && npm install && node build.mjs
```

```
app/src/main/java/com/sailxx/oktocalc/
├── MainActivity.kt   — entry point, screens, theme
├── Engine.kt         — expression parsing, evaluation, formatting
├── CalcState.kt      — input, live preview, history
├── CalcScreen.kt     — display and layouts (portrait and landscape)
├── Keys.kt           — the key
├── Panels.kt         — history and settings
└── Theme.kt          — palettes, fonts, strings, settings
```

Font Golos Text dan JetBrains Mono didistribusikan di bawah Lisensi Font Terbuka SIL 1.1.

</details>
