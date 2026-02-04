# domain

🌐 **[Read in English](README.md)**

Folder ini adalah **core layer** dari Clean Architecture. Berisi business entities dan interfaces.

## Files

| File | Deskripsi |
|------|-----------|
| `user.go` | User entity dengan business methods |
| `repository.go` | Repository interfaces |
| `errors.go` | Domain-specific errors |

## user.go

Entity User dengan:
- Struct fields (ID, Email, Password, Name, Role, dll)
- Business methods (`Validate()`, `IsAdmin()`, `CanAccess()`, dll)
- Tidak ada framework dependencies

```go
type User struct {
    ID       uuid.UUID
    Email    string
    Password string
    Name     string
    Role     string
    IsActive bool
}

func (u *User) Validate() error {
    if u.Email == "" {
        return ErrEmailRequired
    }
    return nil
}
```

## repository.go

Repository interfaces yang akan diimplementasi di layer repository:

```go
type UserRepository interface {
    Create(user *User) error
    FindByID(id uuid.UUID) (*User, error)
    FindByEmail(email string) (*User, error)
    FindAll(filters UserFilters) ([]*User, int64, error)
    Update(user *User) error
    Delete(id uuid.UUID) error
}
```

## errors.go

Domain-specific errors untuk business rules:

```go
var (
    ErrUserNotFound     = errors.New("user not found")
    ErrEmailRequired    = errors.New("email is required")
    ErrInvalidEmail     = errors.New("invalid email format")
    ErrEmailExists      = errors.New("email already exists")
    ErrUnauthorized     = errors.New("unauthorized")
)
```

## Rules

### ✅ DO
- Pure Go code only
- Business logic dalam entity methods
- Define interfaces di sini
- Define custom errors di sini

### ❌ DON'T
- Import GORM, Gin, atau framework lain
- Import dari layer lain (repository, usecase, delivery)
- Database-specific code
- HTTP-specific code

## Menambah Entity Baru

1. Buat file `product.go`:
```go
type Product struct {
    ID    uuid.UUID
    Name  string
    Price float64
}

func (p *Product) Validate() error { ... }
```

2. Tambah interface di `repository.go`:
```go
type ProductRepository interface {
    Create(product *Product) error
    FindByID(id uuid.UUID) (*Product, error)
}
```

3. Tambah errors di `errors.go`:
```go
var ErrProductNotFound = errors.New("product not found")
```
