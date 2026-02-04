# api

🌐 **[Read in English](README.md)**

Folder ini berisi spesifikasi API dan dokumentasi teknis.

## Files

| File | Deskripsi |
|------|-----------|
| `openapi.yaml` | Spesifikasi OpenAPI 3.0 untuk REST API |

## Penggunaan

### OpenAPI/Swagger

File `openapi.yaml` mendefinisikan:
- Endpoint API
- Skema Request/Response
- Persyaratan Autentikasi
- Response Error

### Generate Swagger UI

```bash
# Install swaggo
go install github.com/swaggo/swag/cmd/swag@latest

# Generate dari annotations di code
swag init -g cmd/api/main.go -o api/
```

### Tools yang bisa digunakan

- [Swagger Editor](https://editor.swagger.io/) - Edit dan preview OpenAPI
- [Redoc](https://github.com/Redocly/redoc) - Generate dokumentasi
- [OpenAPI Generator](https://openapi-generator.tech/) - Generate client SDK

## Best Practices

- ✅ Selalu update spec ketika endpoint berubah
- ✅ Gunakan `$ref` untuk reusable schemas
- ✅ Dokumentasikan semua error responses
- ✅ Tambahkan examples untuk setiap endpoint
