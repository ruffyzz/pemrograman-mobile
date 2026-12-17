# RafiApp

Tugas mata kuliah Pemrograman Mobile (Sesi 5), dibuat dengan Flutter.

## Fitur

Aplikasi satu layar dengan empat halaman yang bisa dibuka dari **Drawer** (menu samping) maupun **BottomNavigationBar**:

| Halaman | Isi |
|---------|-----|
| Home | Halaman utama |
| About | Tentang aplikasi |
| Biodata | Data mahasiswa |
| Contact Me | Kontak |

Perpindahan halaman memakai `StatefulWidget` dan `setState`, tanpa route terpisah. Kode utama ada di `lib/main.dart`.

## Cara menjalankan

Butuh Flutter SDK dengan Dart `^3.5.3`.

```bash
flutter pub get
flutter run
```

## Struktur

```
lib/main.dart            MyApp, HomeScreen (Drawer + BottomNavigationBar)
test/widget_test.dart    widget test
android/ ios/ web/ ...   folder platform bawaan Flutter
```
