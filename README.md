# Python Generator for Go (Fiber + GORM)

## Jalankan
```bash
python gen.py --input schema.example.json --out ./generated --module github.com/yourname/go-fiber-gorm-todo-starter
```

Output:
- `internal/models/<entity>.go`
- `internal/repository/<entity>_repository.go`
- `internal/service/<entity>_service.go`
- `internal/handlers/<entity>_handler.go`
- `snippets/<entity>_routes.go.txt` (potongan route untuk ditempel ke `routes.NewFiberApp`)
```

Tipe field didukung: `varchar`, `text`, `float`, `int`, `bool`, `date`, `datetime`, `uuid`, `enum`.
`idType`: `uuid` atau `uint`.
```

> Untuk `uuid`, pastikan modul Go kamu mengimpor `github.com/google/uuid` dan DB Postgres memiliki ekstensi `pgcrypto`/`gen_random_uuid()`.
