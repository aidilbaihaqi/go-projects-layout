# internal

🌐 **[Read in English](README.md)**

Folder ini berisi kode aplikasi yang bersifat private. Kode di folder `internal` tidak bisa di-import oleh proyek lain (enforced by Go compiler).

## Struktur

```
internal/
├── config/           # Configuration loader
├── domain/           # Business entities & interfaces
├── repository/       # Data access implementation
├── usecase/          # Business logic
├── delivery/         # HTTP/Transport layer
├── middleware/       # HTTP middleware
├── infrastructure/   # External services
└── shared/           # Shared utilities
```

## Layer Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      delivery/                              │
│               (HTTP Handlers, Routes)                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      usecase/                               │
│                  (Business Logic)                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      domain/                                │
│              (Entities, Interfaces)                         │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌─────────────────────────────────────────────────────────────┐
│                    repository/                              │
│              (Data Access Implementation)                   │
└─────────────────────────────────────────────────────────────┘
```

## Dependency Rule

- **Delivery** depends on **Usecase**
- **Usecase** depends on **Domain** (interfaces only)
- **Repository** implements **Domain** interfaces
- **Domain** has NO external dependencies

## Detail Folder

| Folder | Layer | Deskripsi |
|--------|-------|-----------|
| `config/` | Support | Load konfigurasi dari environment |
| `domain/` | Core | Entities, repository interfaces, errors |
| `repository/` | Data | GORM implementation, DB models |
| `usecase/` | Application | Business logic per-feature |
| `delivery/` | Presentation | HTTP handlers, routes, DTOs |
| `middleware/` | Support | Auth, CORS, logging middleware |
| `infrastructure/` | Support | Database connection, cache, email |
| `shared/` | Support | Utilities, constants, helpers |

## Best Practices

- ✅ Domain layer harus pure (no framework imports)
- ✅ Usecase hanya depend ke domain interfaces
- ✅ Repository mapping antara domain entity dan DB model
- ✅ Handler hanya handle HTTP, delegate ke usecase
- ❌ Jangan import usecase dari repository
- ❌ Jangan import delivery dari domain
