# infrastructure

🌐 **[Read in English](README.md)**

Folder ini berisi koneksi ke external services.

## Struktur

```
infrastructure/
└── database/
    └── postgres.go    # PostgreSQL connection
```

## Files

### database/postgres.go

Database connection dengan GORM:

```go
func NewPostgres(cfg config.DatabaseConfig) (*gorm.DB, error) {
    dsn := fmt.Sprintf(
        "host=%s port=%s user=%s password=%s dbname=%s sslmode=%s",
        cfg.Host, cfg.Port, cfg.User, cfg.Password, cfg.Name, cfg.SSLMode,
    )
    
    db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    if err != nil {
        return nil, err
    }
    
    // Connection pool settings
    sqlDB, _ := db.DB()
    sqlDB.SetMaxIdleConns(10)
    sqlDB.SetMaxOpenConns(100)
    sqlDB.SetConnMaxLifetime(time.Hour)
    
    return db, nil
}
```

## Penggunaan

```go
// main.go
db, err := database.NewPostgres(cfg.Database)
if err != nil {
    log.Fatal(err)
}

// Pass ke repositories
userRepo := repository.NewUserRepository(db)
```

## Struktur Lanjutan

Untuk aplikasi yang lebih kompleks:

```
infrastructure/
├── database/
│   ├── postgres.go      # PostgreSQL
│   └── migrations.go    # Auto migrations
├── cache/
│   └── redis.go         # Redis client
├── email/
│   └── smtp.go          # SMTP client
├── storage/
│   └── s3.go            # S3/Cloud storage
└── queue/
    └── rabbitmq.go      # Message queue
```

## Best Practices

- ✅ Connection pooling
- ✅ Health checks
- ✅ Graceful shutdown
- ✅ Retry logic
- ❌ Jangan hardcode credentials
