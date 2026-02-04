# cmd

🌐 **[Read in English](README.md)**

Folder ini berisi entry point aplikasi.

## Struktur

```
cmd/
└── api/
    └── main.go    # Entry point untuk API server
```

## Files

### api/main.go

Fungsi main yang menjalankan HTTP server. Bertanggung jawab untuk:

1. Load environment variables
2. Load konfigurasi
3. Inisialisasi infrastructure (database, cache)
4. Inisialisasi repositories
5. Inisialisasi usecases
6. Inisialisasi handlers
7. Setup router & middleware
8. Start HTTP server

## Dependency Injection

```go
// pattern main.go
func main() {
    // 1. Config
    cfg := config.Load()
    
    // 2. Infrastructure
    db := database.NewPostgres(cfg.Database)
    
    // 3. Repositories
    userRepo := repository.NewUserRepository(db)
    
    // 4. Usecases
    createUserUC := user.NewCreateUserUsecase(userRepo)
    
    // 5. Handlers
    userHandler := handler.NewUserHandler(createUserUC)
    
    // 6. Router
    router := gin.Default()
    routes.RegisterUserRoutes(router, userHandler)
    
    // 7. Start
    router.Run(":8080")
}
```

## Menambah Entry Point Baru

Untuk aplikasi dengan multiple binaries:

```
cmd/
├── api/
│   └── main.go      # REST API server
├── worker/
│   └── main.go      # Background worker
├── migrate/
│   └── main.go      # Migration tool
└── cli/
    └── main.go      # CLI application
```

## Best Practices

- ✅ Keep main.go minimal - hanya wiring dependencies
- ✅ Semua business logic di internal/
- ✅ Gunakan graceful shutdown
- ❌ Jangan taruh logic di main.go
