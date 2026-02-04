# user

🌐 **[Read in English](README.md)**

Folder ini berisi usecases untuk fitur User.

## Files

| File | Deskripsi |
|------|-----------|
| `create.go` | Buat user baru |
| `get.go` | Ambil user by ID |
| `list.go` | List users dengan pagination |
| `update.go` | Update user |
| `delete.go` | Hapus user (soft delete) |

## create.go

**CreateUserUsecase** - Membuat user baru

Input:
- `Email` (required) - Email user
- `Password` (required) - Password plain text
- `Name` (required) - Nama user
- `Role` (optional) - Default: "user"

Output:
- `ID`, `Email`, `Name`, `Role`, `CreatedAt`

Flow:
1. Validate input
2. Check email exists
3. Hash password
4. Create user entity
5. Save via repository
6. Return output

## get.go

**GetUserUsecase** - Ambil user berdasarkan ID

Input: `ID` (uuid)  
Output: User details

## list.go

**ListUsersUsecase** - List users dengan pagination

Input:
- `Page` - Halaman (default: 1)
- `Limit` - Items per page (default: 10, max: 100)
- `Name` - Filter by name
- `Role` - Filter by role

Output:
- `Users` - Array of users
- `Total` - Total count
- `Page`, `Limit`, `TotalPages` - Pagination info

## update.go

**UpdateUserUsecase** - Update user

Input: All fields optional (partial update)
- `Name`
- `Email`
- `Password`
- `Role`
- `IsActive`

## delete.go

**DeleteUserUsecase** - Soft delete user

Input: `ID` (uuid)  
Output: None (success/error)

## Dependency

Semua usecases depend ke `domain.UserRepository` interface.

```go
type CreateUserUsecase struct {
    userRepo domain.UserRepository
}
```
