# build

🌐 **[Read in English](README.md)**

Folder ini berisi konfigurasi untuk packaging dan CI/CD.

## Struktur

```
build/
└── docker/
    └── Dockerfile    # Multi-stage Docker build
```

## Files

### docker/Dockerfile

Multi-stage Dockerfile untuk produksi:
- **Stage 1 (Builder)**: Compile binary Go
- **Stage 2 (Final)**: Image minimal berbasis Alpine

Fitur:
- Build binary tanpa CGO
- Non-root user untuk keamanan
- Health check bawaan
- Ukuran image minimal (~20MB)

## Penggunaan

```bash
# Build image
docker build -t myapp:latest -f build/docker/Dockerfile .

# Run container
docker run -p 8080:8080 myapp:latest
```

## Struktur Lanjutan (Opsional)

Untuk proyek yang lebih kompleks, bisa ditambahkan:

```
build/
├── ci/
│   ├── github-actions.yml
│   └── gitlab-ci.yml
├── docker/
│   ├── Dockerfile
│   └── Dockerfile.dev
└── package/
    ├── deb/
    └── rpm/
```

## Best Practices

- ✅ Gunakan multi-stage build untuk image kecil
- ✅ Pin version dependencies di Dockerfile
- ✅ Jangan include secrets di image
- ✅ Gunakan non-root user
