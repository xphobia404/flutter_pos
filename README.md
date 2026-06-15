# Flutter POS - Aplikasi Kasir Sederhana

Aplikasi POS (Point of Sale) sederhana untuk satu toko, dibangun dengan Flutter menggunakan Clean Architecture.

## Fitur

- **Dashboard** - Ringkasan penjualan harian
- **Master Barang** - CRUD produk dengan status aktif/nonaktif
- **Transaksi Penjualan** - Keranjang belanja dengan harga negotiasi
- **Riwayat Transaksi** - Histori semua transaksi
- **Laporan Penjualan** - Laporan dengan filter periode
- **Pengaturan** - Profil toko, struk, dan tema

## Teknologi

| Teknologi | Versi |
|---|---|
| Flutter | Latest Stable |
| Provider | ^6.1.2 |
| sqflite | ^2.3.3+1 |
| google_fonts | ^6.2.1 |
| intl | ^0.19.0 |

## Struktur Project

```
lib/
├── core/
│   ├── constants/      # Konstanta aplikasi
│   ├── database/       # SQLite helper
│   ├── helpers/        # Currency, Date, Invoice helper
│   └── theme/          # Light & Dark theme
├── models/             # Data models
├── repositories/       # Akses database
├── providers/          # State management
├── screens/
│   ├── dashboard/      # Halaman utama
│   ├── products/       # Master barang
│   ├── sales/          # Transaksi kasir
│   ├── history/        # Riwayat transaksi
│   ├── reports/        # Laporan penjualan
│   └── settings/       # Pengaturan aplikasi
└── widgets/            # Reusable components
```

## Cara Menjalankan

```bash
# Clone repository
git clone https://github.com/xphobia404/flutter_pos.git
cd flutter_pos

# Install dependencies
flutter pub get

# Jalankan aplikasi
flutter run
```

## License

MIT License
