# middleware

🌐 **[Read in English](README.md)**

Folder ini berisi HTTP middleware untuk Gin.

## Files

| File | Deskripsi |
|------|-----------|
| `auth.go` | JWT authentication middleware |
| `middleware.go` | Common middleware (CORS, RequestID, Logger, dll) |

## auth.go

### Auth()
Validasi JWT token dan extract user info:

```go
users.Use(middleware.Auth(jwtSecret))
```

Akan:
- Check Authorization header
- Validate Bearer token
- Parse JWT claims
- Set `user_id` dan `user_role` di context

### RequireRole()
Check apakah user memiliki role tertentu:

```go
admin := v1.Group("/admin")
admin.Use(middleware.Auth(jwtSecret))
admin.Use(middleware.RequireRole("admin"))
```

### OptionalAuth()
Try authenticate tapi tidak wajib:

```go
public.Use(middleware.OptionalAuth(jwtSecret))
```

## middleware.go

### CORS()
Handle Cross-Origin Resource Sharing:

```go
router.Use(middleware.CORS())
```

### RequestID()
Generate unique ID untuk setiap request:

```go
router.Use(middleware.RequestID())
// Access via c.Get("request_id")
```

### Logger()
Log request details:

```go
router.Use(middleware.Logger())
// Output: [abc-123] GET /users 200 15ms
```

### SecureHeaders()
Add security headers:

```go
router.Use(middleware.SecureHeaders())
// X-Content-Type-Options: nosniff
// X-Frame-Options: DENY
// X-XSS-Protection: 1; mode=block
```

## Penggunaan di main.go

```go
router := gin.Default()

// Global middleware
router.Use(middleware.CORS())
router.Use(middleware.RequestID())
router.Use(middleware.Logger())

// Route-specific middleware
protected := router.Group("/api")
protected.Use(middleware.Auth(cfg.JWT.AccessSecret))
```

## Menambah Middleware Baru

```go
func RateLimiter(maxRequests int) gin.HandlerFunc {
    return func(c *gin.Context) {
        // Rate limiting logic
        c.Next()
    }
}
```
