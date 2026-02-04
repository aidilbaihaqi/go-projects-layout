# Go Backend Template

[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go)](https://go.dev/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Architecture](https://img.shields.io/badge/Architecture-Clean-green.svg)](docs/ARCHITECTURE.md)

🌐 **[Read in English](README.md)**

Template backend Go yang siap produksi, menggabungkan keunggulan struktur organisasi **golang-standards/project-layout** dengan ketegasan arsitektur **Clean Architecture**. Template ini menyediakan fondasi yang kokoh untuk membangun aplikasi backend yang skalabel, mudah dirawat, dan mudah diuji.

---

## 🌟 Mengapa Template Ini?

Memulai proyek backend Go baru seringkali berarti menghabiskan waktu berjam-jam untuk menyiapkan struktur folder, konfigurasi, middleware, dan kode boilerplate. Template ini menghilangkan kendala tersebut dengan menyediakan struktur yang sudah teruji dan menerapkan best practices sejak hari pertama.

Arsitektur ini mengikuti **Dependency Rule**: dependensi hanya mengarah ke dalam, memastikan bahwa logika bisnis Anda tetap independen dari framework, database, dan layanan eksternal. Ini membuat codebase Anda sangat mudah diuji dan mudah beradaptasi terhadap perubahan.

---

## 📁 Struktur Proyek

```
go-backend-template/
├── api/                    # Spesifikasi API (OpenAPI/Swagger)
├── build/                  # Konfigurasi build dan packaging
│   └── docker/
├── cmd/                    # Entry point aplikasi
│   └── api/
├── configs/                # Template file konfigurasi
├── deployments/            # Konfigurasi container orchestration
├── docs/                   # Dokumentasi proyek
├── internal/               # Kode aplikasi private
│   ├── config/
│   ├── domain/
│   ├── repository/
│   ├── usecase/
│   ├── delivery/
│   ├── middleware/
│   ├── infrastructure/
│   └── shared/
├── migrations/             # File migrasi database
├── pkg/                    # Package publik yang dapat digunakan ulang
├── scripts/                # Script utilitas
└── test/                   # Resource pengujian tambahan
```

---

## 📂 Penjelasan Detail Setiap Folder

### `api/`
Folder ini berisi spesifikasi API Anda, terutama dokumen OpenAPI (Swagger) yang mendefinisikan endpoint REST, skema request/response, dan persyaratan autentikasi. Memiliki spesifikasi API terpusat memastikan bahwa tim frontend, konsumen API, dan dokumentasi tetap sinkron dengan implementasi aktual Anda.

Spesifikasi OpenAPI berfungsi sebagai sumber kebenaran tunggal untuk kontrak API Anda. Anda dapat menggunakan tools seperti Swagger UI untuk memvisualisasikan endpoint, men-generate client SDK secara otomatis, atau memvalidasi request terhadap skema selama pengembangan dan pengujian.

### `build/`
Direktori build menampung semua konfigurasi yang terkait dengan packaging dan continuous integration. Ini termasuk Dockerfile, konfigurasi pipeline CI/CD, dan script apa pun yang diperlukan untuk membuat artifact yang dapat didistribusikan. Memisahkan concern build dari kode aplikasi memudahkan pemeliharaan dan pembaruan pipeline deployment.

Saat ini berisi Dockerfile multi-stage yang dioptimalkan untuk produksi: ukuran image kecil (~20MB), non-root user untuk keamanan, dan health check bawaan. Anda dapat memperluas folder ini dengan Dockerfile tambahan untuk development atau konfigurasi untuk build khusus cloud.

### `cmd/`
Folder ini berisi entry point utama untuk aplikasi Anda. Setiap subdirektori mewakili binary executable. Subdirektori `api/` berisi server HTTP utama, yang bertanggung jawab untuk menghubungkan semua dependensi (konfigurasi, database, repository, use case, dan handler) dan memulai server.

Mengikuti prinsip menjaga `main.go` tetap tipis, entry point hanya menangani dependency injection dan inisialisasi server. Semua logika bisnis berada di direktori `internal/`, membuat aplikasi lebih mudah diuji dan dirawat.

### `configs/`
Template konfigurasi dan file contoh berada di sini. Ini termasuk file konfigurasi contoh yang menunjukkan struktur dan nilai yang diharapkan untuk lingkungan yang berbeda (development, staging, production). Template ini membantu developer baru memahami opsi konfigurasi apa saja yang tersedia.

Tidak seperti file `.env` yang berisi secret aktual, folder ini berisi file template (seperti `config.example.yaml`) yang dapat di-commit dengan aman ke version control. Secret yang sebenarnya tidak boleh disimpan di repository.

### `deployments/`
Konfigurasi container orchestration dan deployment berada di folder ini. Termasuk file Docker Compose untuk development lokal, manifest Kubernetes untuk deployment produksi, dan template infrastructure-as-code (Terraform, CloudFormation).

`docker-compose.yml` yang disertakan menyediakan stack development lokal lengkap dengan PostgreSQL, Redis, dan aplikasi itu sendiri. Ini memungkinkan developer untuk menjalankan seluruh environment dengan satu perintah, memastikan konsistensi di seluruh mesin development.

### `docs/`
Dokumentasi proyek di luar komentar kode berada di sini. Ini termasuk architecture decision records (ADRs), dokumentasi API, panduan pengembangan, dan best practices. Dokumentasi yang terpelihara dengan baik mengurangi waktu onboarding dan berfungsi sebagai referensi untuk keputusan arsitektur.

Saat ini termasuk `ARCHITECTURE.md` (menjelaskan implementasi Clean Architecture) dan `BEST_PRACTICES.md` (standar coding dan pattern). Seiring pertumbuhan proyek, pertimbangkan untuk menambahkan panduan deployment, dokumen troubleshooting, dan panduan kontribusi.

### `internal/`
Jantung aplikasi Anda, berisi semua kode private yang tidak boleh diimpor oleh proyek eksternal. Go menerapkan ini di level compiler: kode di dalam `internal/` tidak dapat diimpor dari luar modul. Di sinilah layer Clean Architecture berada.

Layer Clean Architecture menerapkan aturan dependensi yang ketat: **Domain** (entitas, interface) → **Use Cases** (logika bisnis) → **Delivery** (HTTP handler) dan **Repository** (akses data). Setiap layer hanya bergantung pada layer dalam, tidak pernah layer luar, membuat codebase sangat modular dan mudah diuji.

#### `internal/config/`
Manajemen konfigurasi aplikasi. Package ini memuat pengaturan dari environment variable dan menyediakan akses bertipe ke nilai konfigurasi. Menggunakan konfigurasi terstruktur (bukan panggilan `os.Getenv` yang tersebar) memudahkan validasi pengaturan saat startup dan mencegah error runtime dari konfigurasi yang hilang.

#### `internal/domain/`
Layer paling dalam berisi entitas bisnis murni dan interface repository. Layer ini memiliki **nol dependensi eksternal** — tanpa framework, tanpa database, hanya struct dan interface Go biasa. Entitas berisi method logika bisnis (validasi, kalkulasi), sementara interface mendefinisikan kontrak yang harus diimplementasikan layer luar.

#### `internal/repository/`
Layer akses data yang mengimplementasikan interface yang didefinisikan di domain. Setiap repository menangani operasi database (CRUD, query) dan menerjemahkan antara entitas domain dan model database. Menjaga model database terpisah dari entitas domain memastikan bahwa concern khusus ORM tidak bocor ke logika bisnis.

#### `internal/usecase/`
Logika bisnis aplikasi yang diorganisir per fitur. Setiap file mewakili satu operasi (Create, Read, Update, Delete) mengikuti Single Responsibility Principle. Use case mengorkestrasi aliran data: memvalidasi input, menerapkan aturan bisnis, berinteraksi dengan repository, dan mengembalikan output terstruktur.

#### `internal/delivery/`
Layer transport yang menangani HTTP request dan response. Ini termasuk Gin handler, registrasi route, request DTO (dengan tag validasi), dan formatting response standar. Handler dibuat tipis — mereka mem-parse request, memanggil use case, dan memformat response tanpa mengandung logika bisnis.

#### `internal/middleware/`
HTTP middleware untuk cross-cutting concerns seperti autentikasi (validasi JWT), penanganan CORS, logging request, rate limiting, dan security header. Middleware memusatkan concern ini, menjaga handler tetap fokus pada tanggung jawab utama mereka.

#### `internal/infrastructure/`
Koneksi layanan eksternal: client database, client cache (Redis), layanan email, cloud storage, dan message queue. Layer ini mengabstraksi detail infrastruktur, memungkinkan Anda mengganti implementasi (misalnya PostgreSQL ke MySQL) tanpa mempengaruhi logika bisnis.

#### `internal/shared/`
Utilitas dan konstanta bersama yang digunakan di seluruh aplikasi. Ini termasuk fungsi helper (hashing password, manipulasi string), utilitas token JWT, dan konstanta aplikasi. Kode di sini harus stateless dan tidak memiliki dependensi pada layer lain.

### `migrations/`
File migrasi skema database menggunakan pendekatan berversi. Setiap migrasi memiliki file "up" (terapkan perubahan) dan file "down" (rollback perubahan). Penomoran sekuensial (000001, 000002) memastikan migrasi berjalan dalam urutan yang benar dan memberikan histori yang jelas tentang evolusi skema.

Menggunakan migrasi SQL (bukan auto-migration ORM) memberi Anda kontrol penuh atas perubahan skema dan memungkinkan operasi kompleks seperti transformasi data. Selalu tulis dan uji script rollback sebelum men-deploy ke produksi.

### `pkg/`
Package publik yang dapat diimpor oleh proyek eksternal. Gunakan folder ini dengan hemat — hanya untuk library yang benar-benar dapat digunakan ulang dan memberikan nilai di luar aplikasi Anda. Tidak seperti `internal/`, kode di `pkg/` tidak memiliki batasan impor.

Pertimbangkan menggunakan `pkg/` untuk utilitas generik seperti validator kustom, wrapper logging, atau helper HTTP client yang mungkin bermanfaat bagi proyek lain di organisasi Anda. Jika ragu, mulai di `internal/` dan pindahkan ke `pkg/` hanya ketika penggunaan ulang menjadi diperlukan.

### `scripts/`
Shell script untuk tugas pengembangan umum: setup proyek, migrasi database, code generation, otomatisasi deployment. Script ini melengkapi Makefile dengan menangani operasi multi-langkah yang lebih kompleks yang mendapat manfaat dari shell scripting.

Termasuk `setup.sh` (setup proyek pertama kali) dan `migrate.sh` (helper migrasi database). Untuk pengguna Windows, sebagian besar operasi juga tersedia melalui Makefile yang memanggil perintah Go secara langsung.

### `test/`
Resource pengujian tambahan di luar unit test. Ini termasuk integration test, end-to-end test, test fixture (sample data), dan utilitas pengujian. Unit test berada di samping kode yang mereka uji (misalnya `create_test.go`), sementara test yang lebih luas berada di sini.

Memisahkan integration test dari unit test memungkinkan strategi pengujian yang berbeda: unit test berjalan cepat di setiap commit, sementara integration test berjalan lebih jarang dan mungkin memerlukan layanan eksternal.

---

## 🚀 Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| **Clean Architecture** | Pemisahan layer yang ketat dengan dependency inversion |
| **Self-Documenting** | 22 file README di seluruh direktori |
| **API Versioning** | Prefix `/api/v1` dengan spesifikasi OpenAPI |
| **JWT Authentication** | Dukungan access & refresh token dengan middleware |
| **Database Migrations** | Migrasi SQL berversi dengan dukungan rollback |
| **Docker Ready** | Build multi-stage, Docker Compose untuk dev lokal |
| **Makefile Lengkap** | 20+ perintah untuk building, testing, deploying |
| **Security Best Practices** | Bcrypt hashing, secure headers, CORS middleware |

---

## 🛠️ Quick Start

### Prasyarat

- Go 1.21+
- PostgreSQL 15+
- Docker & Docker Compose (opsional)

### Setup

```bash
# Clone repository
git clone https://github.com/aidilbaihaqi/go-projects-layout.git
cd go-projects-layout

# Copy file environment
cp .env.example .env

# Opsi 1: Jalankan dengan Docker
make docker-up

# Opsi 2: Jalankan secara lokal
make migrate-up
make run
```

### Verifikasi Instalasi

```bash
curl http://localhost:8080/health
# Expected: {"status":"healthy"}
```

---

## 📋 Perintah yang Tersedia

```bash
make help           # Tampilkan semua perintah yang tersedia

# Development
make run            # Jalankan aplikasi
make dev            # Jalankan dengan hot reload (butuh air)
make build          # Build binary

# Testing
make test           # Jalankan semua test
make test-cover     # Jalankan test dengan laporan coverage

# Database
make migrate-up     # Terapkan semua migrasi yang pending
make migrate-down   # Rollback migrasi terakhir
make migrate-create name=add_products  # Buat migrasi baru

# Docker
make docker-build   # Build Docker image
make docker-up      # Start semua container
make docker-down    # Stop semua container

# Code Quality
make lint           # Jalankan golangci-lint
make fmt            # Format kode dengan gofmt
```

---

## 📖 Dokumentasi

| Dokumen | Deskripsi |
|---------|-----------|
| [Arsitektur](docs/ARCHITECTURE.md) | Detail implementasi Clean Architecture |
| [Best Practices](docs/BEST_PRACTICES.md) | Standar coding dan pattern |
| [Spesifikasi API](api/openapi.yaml) | Dokumentasi OpenAPI 3.0 |

---

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan submit Pull Request. Untuk perubahan besar, silakan buka issue terlebih dahulu untuk mendiskusikan apa yang ingin Anda ubah.

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah MIT License - lihat file [LICENSE](LICENSE) untuk detail.

---

## 👤 Penulis

**Aidil Baihaqi**  
- GitHub: [@aidilbaihaqi](https://github.com/aidilbaihaqi)
- LinkedIn: [Hubungi saya](https://linkedin.com/in/aidilbaihaqi)

---

⭐ Jika template ini membantu, tolong berikan bintang!
