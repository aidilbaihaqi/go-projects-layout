# repository

🌐 **[Read in English](README.md)**

Folder ini berisi implementasi data access layer.

## Struktur

```
repository/
├── models/
│   └── user.go              # GORM model
└── user_repository.go        # Repository implementation
```

## Files

### models/user.go

GORM model yang terpisah dari domain entity:

```go
type User struct {
    ID        uuid.UUID      `gorm:"type:uuid;primary_key"`
    Email     string         `gorm:"uniqueIndex;not null"`
    Password  string         `gorm:"not null"`
    Name      string         `gorm:"not null"`
    Role      string         `gorm:"default:user"`
    IsActive  bool           `gorm:"default:true"`
    CreatedAt time.Time
    UpdatedAt time.Time
    DeletedAt gorm.DeletedAt `gorm:"index"`
}
```

### user_repository.go

Implementasi `domain.UserRepository` interface:

```go
type userRepository struct {
    db *gorm.DB
}

func NewUserRepository(db *gorm.DB) domain.UserRepository {
    return &userRepository{db: db}
}

func (r *userRepository) Create(user *domain.User) error {
    model := r.toModel(user)
    return r.db.Create(model).Error
}

func (r *userRepository) FindByID(id uuid.UUID) (*domain.User, error) {
    var model models.User
    err := r.db.Where("id = ?", id).First(&model).Error
    if err == gorm.ErrRecordNotFound {
        return nil, domain.ErrUserNotFound
    }
    return r.toDomain(&model), err
}
```

## Mapping Functions

Setiap repository harus memiliki helper untuk mapping:

```go
// Domain -> Model (untuk write operations)
func (r *userRepository) toModel(user *domain.User) *models.User

// Model -> Domain (untuk read operations)
func (r *userRepository) toDomain(model *models.User) *domain.User
```

## Error Handling

Convert database errors ke domain errors:

```go
func (r *userRepository) handleError(err error) error {
    if errors.Is(err, gorm.ErrRecordNotFound) {
        return domain.ErrUserNotFound
    }
    return err
}
```

## Menambah Repository Baru

1. Buat model di `models/product.go`
2. Buat `product_repository.go`
3. Implementasi interface dari domain

## Best Practices

- ✅ Gunakan model terpisah dari domain entity
- ✅ Mapping dengan helper functions
- ✅ Convert DB errors ke domain errors
- ✅ Use Preload() untuk relations
- ❌ Jangan expose GORM di luar repository
- ❌ Jangan business logic di repository
