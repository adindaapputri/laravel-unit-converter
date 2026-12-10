# Laravel Unit Converter

Aplikasi web konversi satuan berbasis **Laravel 13** dan **PHP 8.4** yang memproses perhitungan di sisi server dengan validasi input ketat serta pengujian otomatis (*Unit Test* & *Feature Test*).

## Live Demo
- **Production URL:** https://laravel-unit-converter-production.up.railway.app

## Fitur Utama
- **Konversi Panjang (Length):** Millimeter (`mm`), Centimeter (`cm`), Meter (`m`), Kilometer (`km`), Inch (`in`), Foot (`ft`), Yard (`yd`), dan Mile (`mi`) dengan validasi nilai non-negatif.
- **Konversi Berat (Weight):** Milligram (`mg`), Gram (`g`), Kilogram (`kg`), Ounce (`oz`), dan Pound (`lb`) dengan validasi nilai non-negatif.
- **Konversi Suhu (Temperature):** Celsius (`°C`), Fahrenheit (`°F`), dan Kelvin (`K`) dengan validasi batas nol mutlak (`-273.15 °C`, `-459.67 °F`, `0 K`).

## Struktur Komponen Utama
- `app/Services/UnitConverterService.php` — Logika perhitungan konversi dan validasi domain.
- `app/Http/Controllers/UnitConverterController.php` — Penanganan request form dan pengiriman hasil ke view.
- `resources/views/` — Antarmuka pengguna berbasis Blade template.
- `tests/Unit/UnitConverterServiceTest.php` — Pengujian unit untuk setiap rumus dan batas validasi.
- `tests/Feature/UnitConverterFeatureTest.php` — Pengujian alur HTTP GET/POST dan tampilan hasil.
- `Dockerfile` — Konfigurasi container produksi berbasis `php:8.4-cli`.

## Cara Menjalankan di Lokal
1. **Clone repositori**
   ```bash
   git clone [https://github.com/adindaapputri/laravel-unit-converter.git](https://github.com/adindaapputri/laravel-unit-converter.git)
   cd laravel-unit-converter