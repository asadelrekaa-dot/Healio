# 🏥 Healio - Healthcare Solution App

![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)
![Dart](https://img.shields.io/badge/dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white)

**Healio** (Doctor Here) adalah aplikasi manajemen kesehatan modern yang dikembangkan menggunakan **Flutter**. Aplikasi ini dirancang untuk mendigitalisasi pengalaman medis pasien, mulai dari pencarian dokter spesialis, penjadwalan janji temu (*appointment*), hingga riwayat medis yang terintegrasi.

---

## 🎨 Tampilan UI (Preview)
| Dashboard | Doctor Details | Booking & Chat | Settings |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/dashboard.png" width="200"> | <img src="screenshots/details.png" width="200"> | <img src="screenshots/chat.png" width="200"> | <img src="screenshots/settings.png" width="200"> |

---

## ✨ Fitur Utama
* **🩺 Pencarian Dokter & Spesialis:** Temukan dokter terbaik berdasarkan kategori (Umum, Gigi, Anak, dll) beserta rating dan biografi lengkap.
* **📅 Sistem Reservasi (Booking):** Jadwalkan kunjungan rumah sakit atau klinik langsung dari aplikasi dengan sistem kalender yang sinkron.
* **💬 Konsultasi Chat:** Fitur pesan instan untuk konsultasi jarak jauh dengan tenaga medis profesional.
* **📝 Manajemen Jadwal & Riwayat:** Pantau jadwal mendatang (*Upcoming*) dan lihat riwayat konsultasi masa lalu secara rapi.
* **⚙️ Kontrol Pengguna:** Pengaturan profil, ubah kata sandi, dan dukungan **Mode Gelap (Dark Mode)** untuk kenyamanan mata.

---

## 🛠️ Detail Teknis
* **UI Framework:** Flutter (Target: Android & iOS).
* **Theming:** Custom `ThemeData` dengan palet warna khusus:
    * Primary: `#4DB6AC` (Tosca Green)
    * Accent: `#1A237E` (Deep Blue)
* **Architecture:** Folder-based structure for clarity and maintainability.

---

## 📂 Struktur Proyek (Project Structure)
Berdasarkan struktur direktori `lib/`:
```text
lib/
├── models/      # Blueprint data (User, Doctor, Appointment, Message)
├── pages/       # Layar utama (Home, Detail, Chat, Profile, Settings)
├── widgets/     # Komponen UI kustom (DoctorCard, CustomButton, Sidebar)
└── main.dart    # Titik masuk utama aplikasi
