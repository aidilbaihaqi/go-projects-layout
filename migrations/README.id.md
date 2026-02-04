# migrations

🌐 **[Read in English](README.md)**

Folder ini berisi file migrasi database.

## Files

| File | Deskripsi |
|------|-----------|
| `000001_init.up.sql` | Migrasi untuk membuat schema awal |
| `000001_init.down.sql` | Rollback migrasi |

## Format Penamaan

```
{version}_{description}.{direction}.sql

Contoh:
000001_init.up.sql
000001_init.down.sql
000002_add_products_table.up.sql
000002_add_products_table.down.sql
```

## Penggunaan

### Dengan Makefile

```bash
# Run semua pending migrations
make migrate-up

# Rollback satu migration
make migrate-down

# Buat migration baru
make migrate-create name=add_products_table
```

### Dengan golang-migrate

```bash
# Install migrate
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest

# Run migrations
migrate -path migrations -database "$DATABASE_URL" up

# Rollback
migrate -path migrations -database "$DATABASE_URL" down 1

# Force version (jika stuck)
migrate -path migrations -database "$DATABASE_URL" force 1
```

### Dengan script

```bash
./scripts/migrate.sh up
./scripts/migrate.sh down
./scripts/migrate.sh create add_products
```

## Struktur Migration

### Up Migration (000001_init.up.sql)
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(254) UNIQUE NOT NULL,
    -- ...
);

CREATE INDEX idx_users_email ON users(email);
```

### Down Migration (000001_init.down.sql)
```sql
DROP INDEX IF EXISTS idx_users_email;
DROP TABLE IF EXISTS users;
```

## Best Practices

- ✅ Selalu buat up dan down migration
- ✅ Migration harus idempotent (bisa dijalankan berkali-kali)
- ✅ Test rollback sebelum deploy
- ✅ Backup database sebelum migration di production
- ❌ Jangan edit migration yang sudah di-apply
- ❌ Jangan hapus data di up migration (gunakan soft delete)
