# usecase

🌐 **[Read in English](README.md)**

Folder ini berisi business logic aplikasi. Setiap usecase menangani satu operasi spesifik.

## Struktur

```
usecase/
└── user/
    ├── create.go     # Create user logic
    ├── get.go        # Get single user
    ├── list.go       # List users with pagination
    ├── update.go     # Update user
    └── delete.go     # Delete user
```

## Pattern

Setiap usecase memiliki:
1. **Struct** - menyimpan dependencies
2. **Input DTO** - data yang dibutuhkan
3. **Output DTO** - data yang dikembalikan
4. **Execute()** - method utama

```go
// usecase/user/create.go

type CreateUserUsecase struct {
    userRepo domain.UserRepository
}

type CreateUserInput struct {
    Email    string
    Password string
    Name     string
}

type CreateUserOutput struct {
    ID    uuid.UUID
    Email string
    Name  string
}

func (uc *CreateUserUsecase) Execute(input CreateUserInput) (*CreateUserOutput, error) {
    // 1. Validate input
    // 2. Check business rules
    // 3. Create entity
    // 4. Save via repository
    // 5. Return output
}
```

## Files

| File | Deskripsi |
|------|-----------|
| `create.go` | Buat user baru dengan validasi dan hash password |
| `get.go` | Ambil detail user by ID |
| `list.go` | List users dengan pagination dan filtering |
| `update.go` | Update user dengan partial update support |
| `delete.go` | Soft delete user |

## Menambah Feature Baru

Untuk fitur Product, buat folder `usecase/product/`:

```
usecase/
├── user/
│   └── ...
└── product/
    ├── create.go
    ├── get.go
    ├── list.go
    ├── update.go
    └── delete.go
```

## Best Practices

### ✅ DO
- Satu usecase = satu operasi (Single Responsibility)
- Validasi input di awal Execute()
- Gunakan domain entities
- Return Output DTO, bukan domain entity

### ❌ DON'T
- Jangan gabung multiple operations
- Jangan import HTTP packages (gin, http)
- Jangan akses database langsung (gunakan repository)
- Jangan return GORM models
