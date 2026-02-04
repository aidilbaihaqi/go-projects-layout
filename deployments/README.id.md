# deployments

🌐 **[Read in English](README.md)**

Folder ini berisi konfigurasi deployment dan orchestration.

## Files

| File | Deskripsi |
|------|-----------|
| `docker-compose.yml` | Stack development lokal |

## docker-compose.yml

Menjalankan semua services yang dibutuhkan:
- **app** - Go API server
- **postgres** - PostgreSQL database
- **redis** - Redis cache
- **adminer** - Database management UI (opsional)

## Penggunaan

```bash
# Start semua services
docker-compose -f deployments/docker-compose.yml up -d

# Lihat logs
docker-compose -f deployments/docker-compose.yml logs -f

# Stop semua services
docker-compose -f deployments/docker-compose.yml down

# Stop dan hapus volumes
docker-compose -f deployments/docker-compose.yml down -v
```

Atau gunakan Makefile:
```bash
make docker-up
make docker-down
make docker-logs
```

## Akses Services

| Service | URL | Credentials |
|---------|-----|-------------|
| API | http://localhost:8080 | - |
| Adminer | http://localhost:8081 | postgres/postgres |
| PostgreSQL | localhost:5432 | postgres/postgres |
| Redis | localhost:6379 | - |

## Struktur Lanjutan (Opsional)

```
deployments/
├── docker-compose.yml          # Local development
├── docker-compose.prod.yml     # Production
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
└── terraform/
    ├── main.tf
    └── variables.tf
```

## Best Practices

- ✅ Gunakan environment variables untuk secrets
- ✅ Health checks untuk semua services
- ✅ Named volumes untuk data persistence
- ❌ Jangan commit production secrets
