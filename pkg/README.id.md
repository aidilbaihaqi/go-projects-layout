# pkg

🌐 **[Read in English](README.md)**

Folder ini berisi library code yang **dapat di-import oleh project lain**.

## Perbedaan pkg dan internal

| Folder | Dapat di-import external? | Use case |
|--------|--------------------------|----------|
| `internal/` | ❌ Tidak | Private application code |
| `pkg/` | ✅ Ya | Reusable libraries |

## Kapan Menggunakan pkg/

Gunakan `/pkg` ketika:
- ✅ Kode ingin digunakan oleh project lain
- ✅ Membangun reusable library
- ✅ Memisahkan dengan jelas internal vs public code

## Kapan TIDAK Menggunakan pkg/

Jangan gunakan `/pkg` ketika:
- ❌ Project kecil
- ❌ Semua kode internal
- ❌ Tidak ada yang akan import dari luar

## Contoh Struktur

```
pkg/
├── logger/
│   ├── logger.go        # Custom logger
│   └── logger_test.go
├── validator/
│   ├── validator.go     # Custom validators
│   └── validator_test.go
├── httpclient/
│   ├── client.go        # HTTP client wrapper
│   └── client_test.go
└── pagination/
    ├── pagination.go    # Pagination helpers
    └── pagination_test.go
```

## Import dari External Project

```go
import "github.com/yourname/yourapp/pkg/logger"
import "github.com/yourname/yourapp/pkg/validator"
```

## Best Practices

- ✅ Tulis dokumentasi komprehensif
- ✅ Sertakan unit tests
- ✅ Semantic versioning
- ✅ Backward compatibility
- ❌ Jangan import dari internal/
- ❌ Jangan depend pada application-specific code

## Note

Folder `/pkg` adalah **opsional**. Banyak project Go yang sukses tidak menggunakan folder ini. Pertimbangkan untuk menggunakan `/internal` untuk semua code jika tidak perlu sharing dengan project lain.
