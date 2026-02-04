# models

🌐 **[Read in English](README.md)**

Folder ini berisi GORM models untuk database.

## Files

| File | Deskripsi |
|------|-----------|
| `user.go` | GORM model untuk tabel `users` |

## user.go

```go
type User struct {
    ID        uuid.UUID      `gorm:"type:uuid;primary_key"`
    Email     string         `gorm:"uniqueIndex;not null"`
    Password  string         `gorm:"not null"`
    Name      string         `gorm:"not null"`
    Role      string         `gorm:"default:user"`
    IsActive  bool           `gorm:"default:true"`
    CreatedAt time.Time      `gorm:"autoCreateTime"`
    UpdatedAt time.Time      `gorm:"autoUpdateTime"`
    DeletedAt gorm.DeletedAt `gorm:"index"`
}
```

## Perbedaan Domain Entity vs GORM Model

| Aspek | Domain Entity | GORM Model |
|-------|---------------|------------|
| Lokasi | `domain/user.go` | `repository/models/user.go` |
| Tags | Tidak ada | GORM tags |
| Methods | Business logic | Table mapping |
| Import | Pure Go | GORM |

## Mengapa Dipisah?

1. **Clean Architecture** - Domain tidak boleh depend ke framework
2. **Flexibility** - Bisa ganti ORM tanpa ubah domain
3. **Testing** - Domain mudah di-test tanpa database

## Menambah Model Baru

1. Buat file `product.go`:
```go
type Product struct {
    ID        uuid.UUID `gorm:"type:uuid;primary_key"`
    Name      string    `gorm:"not null"`
    Price     float64   `gorm:"not null"`
    Stock     int       `gorm:"default:0"`
    CreatedAt time.Time
    UpdatedAt time.Time
}

func (Product) TableName() string {
    return "products"
}
```

2. Buat migration di `migrations/`
