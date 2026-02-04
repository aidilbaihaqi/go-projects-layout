# scripts

🌐 **[Read in English](README.md)**

Folder ini berisi shell scripts untuk berbagai operasi.

## Files

| File | Deskripsi |
|------|-----------|
| `setup.sh` | Setup development environment |
| `migrate.sh` | Helper script untuk database migrations |

## setup.sh

Script untuk setup awal development environment:
- Check instalasi Go
- Copy .env.example ke .env
- Download Go dependencies
- Install development tools (migrate, air, golangci-lint)

```bash
# Jalankan setup
chmod +x scripts/setup.sh
./scripts/setup.sh
```

## migrate.sh

Helper script untuk menjalankan migrations dengan mudah:

```bash
chmod +x scripts/migrate.sh

# Run all pending migrations
./scripts/migrate.sh up

# Rollback last migration
./scripts/migrate.sh down

# Rollback all migrations
./scripts/migrate.sh down-all

# Show current version
./scripts/migrate.sh version

# Create new migration
./scripts/migrate.sh create add_products_table

# Force set version
./scripts/migrate.sh force 1
```

## Scripts Tambahan (Opsional)

```
scripts/
├── setup.sh           # Initial setup
├── migrate.sh         # Migration helper
├── test.sh            # Run tests
├── build.sh           # Build for all platforms
├── deploy.sh          # Deployment script
├── backup-db.sh       # Database backup
└── seed.sh            # Seed database with test data
```

## Pengguna Windows

Untuk Windows, bisa gunakan:
- Git Bash
- WSL (Windows Subsystem for Linux)
- PowerShell equivalent scripts

Atau jalankan commands langsung via Makefile:
```bash
make migrate-up
make migrate-down
```
