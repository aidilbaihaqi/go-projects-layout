# config

🌐 **[Read in English](README.md)**

Folder ini berisi konfigurasi aplikasi.

## Files

| File | Deskripsi |
|------|-----------|
| `config.go` | Configuration loader dari environment variables |

## config.go

Struct-based configuration yang memuat:
- **App Config** - nama, environment, port, debug mode
- **Database Config** - host, port, name, credentials
- **JWT Config** - secrets, expiry times
- **Redis Config** - connection settings
- **SMTP Config** - email settings

## Penggunaan

```go
// Load configuration
cfg := config.Load()

// Access config values
port := cfg.AppPort
dbHost := cfg.Database.Host
jwtSecret := cfg.JWT.AccessSecret
```

## Environment Variables

| Variable | Default | Deskripsi |
|----------|---------|-----------|
| `APP_ENV` | development | Environment mode |
| `APP_PORT` | 8080 | Server port |
| `DB_HOST` | localhost | Database host |
| `DB_PORT` | 5432 | Database port |
| `DB_NAME` | myapp_db | Database name |
| `DB_USER` | postgres | Database user |
| `DB_PASSWORD` | postgres | Database password |
| `JWT_ACCESS_SECRET` | secret | JWT access token secret |
| `JWT_REFRESH_SECRET` | secret | JWT refresh token secret |

## Best Practices

- ✅ Gunakan typed struct untuk config
- ✅ Provide sensible defaults untuk development
- ✅ Validasi required config saat startup
- ❌ Jangan hardcode secrets
- ❌ Jangan commit .env file
